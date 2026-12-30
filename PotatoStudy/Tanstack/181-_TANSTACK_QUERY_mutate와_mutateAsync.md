> 원문: [\[velog\] \[TANSTACK QUERY\] mutate와 mutateAsync][velog에서 보기]

# 시작

![image](https://objectstorage.ap-osaka-1.oraclecloud.com/n/axgxgkaegive/b/gamza-bucket/o/post-images/181/42b70941-2e50-4978-9764-c890083d8a34_image.png)

현재 사이드 프로젝트를 개선하면서 투두 리스트에 낙관적 업데이트를 적용하고 있다

구현하다 보니 서버에 요청을 보내는 부분에서 `mutate`와 `mutateAsync` 중 무엇을 쓸지 선택해야 하는 지점이 왔다

## mutate와 mutateAsync의 차이

`useMuatate`를 호출하면 서버에 변경 요청을 보내는 두 가지 함수를 반환해 준다

겉으로 보기에는 둘 다 같은 `mutationFn`을 실행하는 것처럼 보이지만 핵심 차이는 두 가지다

**1. 반환 값이 다르다**

- `mutate`: 아무것도 반환하지 않는다(`void`). 요청 결과를 다루려면 `useMutation`의 콜백이나 호출 시점의 콜백 옵션을 사용한다
- `mutateAsync`: `Promise`를 반환한다. `await`로 결과를 직접 받아 후속 로직을 이어갈 수 있다

**2. 에러 처리 책임이 다르다**

- `mutate`: 내부에서 에러를 `catch`해서 처리하기 때문에 호출부에서 `try/catch`로 감싸지 않아도 `Unhandled Promise Rejection`이 발생하지 않는다
- `mutateAsync`: 반환된 Promise가 그대로 reject된다. 호출부에서 `try/catch`나 `.catch()`로 직접 잡지 않으면 `Unhandled Promise Rejection`이 발생한다

코드로 비교하면 차이가 분명하다

```tsx
// mutate: 반환 값이 없고 에러를 내부에서 처리한다
const handleToggle = (todo: Todo) => {
  toggleTodo({ 
    id: todo.id,
    completed: !todo.completed,
  });
};

// mutateAsync: Promise를 반환하므로 호출부에서 try/catch가 필요하다
const handleToggle = async (todo: Todo) => {
  try {
    await toggleTodoAsync({
      id: todo.id,
      completed: !todo.completed,
    });
  } catch (error) {
    // 에러 처리
  }
};
```

| 구분 | `mutate` | `mutateAsync` |
| --- | --- | --- |
| 반환값 | `void` | `Promise<T>` |
| `async/await` 사용 | 불가능 | 가능 |
| 에러 처리 책임 | Tanstack Query 내부에서 catch | 호출부에서 `try/catch`로 직접 처리 |
| `try/catch` 누락 시 | Unhandled Rejection 없음 | Unhandled Promise Rejection 발생 |
| 주요 용도 | 일반적인 단일 요청, 이벤트 핸들러 | 여러 비동기 요청 조합, Promise 반환이 필요한 흐름 |

## 에러 처리에서 가장 헷갈리기 쉬운 지점

처음에는 단순히 이렇게 생각했다

> `useMutation`에 `onError`를 이미 등록해 뒀는데 `mutateAsync`를 쓰면 거기서 에러가 처리되는 거 아닌가?

그렇지 않다

`useMutation`에 정의한 `onError` 콜백이 실행되더라도 `mutateAsync`가 반환한 Promise가 reject되는 것 자체를 막아주지 않는다

```text
[mutate]
요청 실패 -> useMutation.onError 실행 -> 내부에서 에러 catch -> 종료 (Unhandled Rejection 없음)

[mutateAsync]
요청 실패 -> useMutation.onError 실행 -> Promise reject 전파 -> 호출부 catch 없으면 Unhandled Rejection 발생
```

즉 `mutateAsync`를 쓸 때는 `useMutation`에 `onError`가 있더라도 호출하는 쪽에서 반드시 에러를 잡아줘야 한다

별다른 후속 처리가 필요 없는데도 `mutateAsync`를 쓰면 의미 없는 빈 `try/catch`만 늘어나거나 `try/catch`를 빠뜨렸을 때 런타임 에러로 이어지기 쉽다

## 투두 리스트 낙관적 업데이트에서는?

투두 리스트의 완료 체크나 삭제에 낙관적 업데이트를 적용할 때 핵심 흐름은 `useMutation` 내부에 작성한다

```tsx
export function useToggleTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, completed }: ToggleTodoParams) => 
      toggleTodoApi(id, completed),
    
    onMutate: async ({ id, completed }) => {
      await queryClient.cancleQueries({
        queryKey: ["todos"],
      });

      const previousTodos = queryClient.getQueryData<Todo[]>(["todos"]);

      queryClient.setQueryData<Todo[]>(["todos"], (old = []) =>
        old.map((todo) =>
          todo.id === id ? { ...todo, completed } : todo,
        ),
      );

      return { previousTodos };
    },

    onError: (_error, _variables, context) => {
      if (context?.previousTodos) {
        queryClient.setQueryData(["todos"], context.previousTodos);
      }
    },

    onSettled: () => {
      queryClient.invalidateQueries({
        queryKey: ["todos"],
      });
    },
  });
}
```

여기서 `onMutate`, `onError`, `onSettled` 라이프사이클 콜백은 `mutate`를 호출하든 `mutateAsync`를 호출하든 동일하게 동작한다

투두 완료 토글 같은 동작은 요청이 출발하는 순간 `onMutate`에서 이미 UI가 즉시 갱신되고, 실패 시 `onError`에서 이전 스냅샷으로 롤백되며, 끝나면 `onSettled`에서 서버와 다시 동기화된다

호출하는 컴포넌트 입장에서는 요청을 트리거하는 것 외에 응답을 기다렸다 처리할 작업이 없다

따라서 이런 경우에는 **`mutate`를 사용하는 것이 훨씬 단순하고 안전하다**

### 모달 닫기나 토스트처럼 UI 후속 동작이 필요하면?

만약 아래와 같은 경우라면 어떨까?

> 투두 추가나 수정 요청이 성공했을 때만 모달을 닫거나 입력창을 비워야 한다면 그때는 `mutateAsync`를 써야 하나?

이 경우도 꼭 `mutateAsync`를 쓸 필요는 없다

`mutate`의 두 번째 인자로 호출 시점의 콜백(`onSuccess`, `onError`, `onSettled`)을 넘길 수 있기 때문이다

```tsx
const handleAddTodo = (title: string) => {
  addTodo(
    { title },
    {
      onSuccess: () => {
        setTitle("");
        colseModal();
      },
      onError: () => {
        toast.error("할 일 추가 실패");
      },
    },
    );
};
```

이때 `useMutation`에 넣는 콜백과 `mutate`에 넣는 콜백의 역할 분리도 함께 알아두면 좋다

- **`useMutation` 콜백**: 캐시 업데이트, 롤백, `invalidateQueries`처럼 데이터 동기화와 관련된 로직을 둔다. 요청 도중 컴포넌트가 언마운트되어도 실행된다
- **`mutate` 콜백**: 모달 닫기, 페이지 이동, 토스트 표시처럼 해당 화면에 묶인 UI 로직을 둔다. 컴포넌트가 언마운트되면 실행되지 않는다

반면 `await mutateAsync()` 아래에 작성한 코드는 컴포넌트 언마운트 여부와 상관없이 Promise가 완료되면 그대로 실행된다

## 그렇다면 `mutateAsync`는 언제 필요할까?

결국 `mutateAsync`는 **Promise 자체를 다뤄야 하는 상황**에서 선택하는 도구다

**1. 여러 mutation을 병렬이나 순차로 조합해야 할 때**

예를 들어 투두 리스트에서 여러 항목을 선택해 일괄 삭제하고, 모든 요청이 끝난 뒤 실패한 건수를 집계해 안내해야 한다면 `Promise.allSettled`와 함께 `mutateAsync`를 쓰는 편이 훨씬 깔끔하다

```tsx
const handleDeleteSelected = async (ids: number[]) => {
  const results =  await Promise.allSettled(
    ids.map((id) => deleteTodoAsync(id)),
    );

  const failedCount = results.filter(
    (result) => result.status === "rejected",).length;

  if (failedCount > 0) {
    toast.error(`${failedCount}개의 항목을 삭제하지 못했습니다`);
  }
};
```

또는 첫 번째 mutation의 응답 `id`를 받아 바로 두 번째 mutation을 이어서 호출해야 할 때도 콜백 중첩 대신 `async/await`로 흐름을 읽기 쉽게 만들 수 있다

**2. 외부 훅이나 라이브러리가 Promise 반환을 요구할 때**

예를 들어 React Hook Form의 `handleSubmit`은 전달한 함수가 Promise를 반환해야 완료 시점까지 `formState.isSubmitting`을 자동으로 `true`로 유지해 준다

이런 경우에는 `mutateAsync`를 `await`로 연결하고 `try/catch`로 에러를 감싸는 방식이 자연스럽다

```tsx
const onSubmit = handleSubmit(async (values) => {
  try {
    await updateTodoAsync(values);
    closeModal();
  } catch {
    // useMutation의 onError에서 롤백과 에러 안내 처리
  }
});
```

# 정리

공부하고 정리하면서 `mutate`와 `mutateAsync`를 고르는 기준으 분명해졌다

- 특별한 이유가 없다면 **`mutate`** 로 둔다. 투두 추가, 토글, 삭제와 같은 낙관적 업데이트도 `useMutation`의 `onMutate`, `onError`, `onSettled`와 `mutate`의 조합만으로 충분하다
- 데이터 동기화 로직(롤백, 캐시 무효화)은 `useMutation` 콜백에, 화면 단위 후속 UI 처리(모달 닫기, 토스트)는 `mutate`의 두 번째 인자 콜백에 분리한다
- 여러 요청을 `Promise.all`, `Promise.allSettled`로 묶거나 순차 실행해야 할 때, 또는 `handleSubmit`처럼 Promise 반환 자체가 필요할 때만 `mutateAsync`를 사용하고 반드시 `try/catch`로 reject를 처리한다




[velog에서 보기]: https://velog.io/@tnemnorivnelee/TANSTACK-QUERY-mutate와-mutateAsync
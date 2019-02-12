## 理解 useState 与 useReducer

1、react源码中，useState是特殊的useReducer。
我们比较一下两者的调用方式
```jsx
const initialState = {count: 0};

// useReducer的方式
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return {count: state.count + 1};
    case 'decrement':
      return {count: state.count - 1};
    default:
      throw new Error();
  }
}
🔥 const [state, dispatch] = useReducer(reducer, initialState, init); // init只在useReducer而非useState时使用，用来初始化 init(initialArg)， 默认为undefined

// useState的方式
🔥 const [count, setCount] = useState(initialState.count);
// 等价于：
function basicStateReducer (state, action) {
  return typeof action === 'function' ? action(state) : action;
}
🔥 const [count, setCount] = useReducer(basicStateReducer, initialState.count);
```
两者很相似，可以认为useState只是修改store中的一个值，而useReducer支持修改整个store。（当然换个思路，也可以把整个store用来做useState的initialValue，在setState里做switch 达到useReducer的作用）

接下来看源码进一步证实：
```jsx
function basicStateReducer<S>(state: S, action: BasicStateAction<S>): S {
  // 当action（在useState例子里，action就是setCount的参数）是函数时，得到新值为action(state)，否则为action
  return typeof action === 'function' ? action(state) : action;
}

export function useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  if (__DEV__) {
    currentHookNameInDev = 'useState';
  }
  return useReducer(
    basicStateReducer,
    // useReducer has a special case to support lazy useState initializers
    (initialState: any),
  );
}
```
useReducer返回`[state, dispatch]`，其中第二个参数dispatch是个function，它接受action -> 创建一个 update对象 `{action, next: null}` -> 将该update推送到`renderPhaseUpdates.quene`队尾。

useState返回useReducer的返回，所以`setCount`也是个dispatch：
```jsx
// 结合上文的`basicStateReducer`
// dispatch(action) 即 dispatch(0)，action不是函数，直接返回action
<button onClick={() => setCount(initialCount)}>Reset</button>

// dispatch(action) 即 dispatch(prevCount => prevCount + 1)，action是个函数，于是返回action(state) 即 action(count)
<button onClick={() => setCount(prevCount => prevCount + 1)}> + </button>
```

## 理解 useState 与 useReducer

1、react源码中，useState是特殊的useReducer。
我们比较一下两者的调用方式
```jsx
const initialState = {count: 0};

// useState的方式
const [count, setCount] = useState(initialState.count);  // 将initialState中的count作为一个state
// const [state, setState] = useState(initialState);  // 将整个initialState作为一个state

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
const [state, dispatch] = useReducer(reducer, initialState, init); // init只在useReducer而非useState时使用，用来初始化 init(initialArg)， 默认为undefined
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
看useReducer的源码，可以认为是：

而useReducer返回的[workInProgressHook.memoizedState, dispatch]就可以作为useState的[count, setCount]。
2018.2.13: 本文基于react v16.8.1源码（当前最新：https://github.com/facebook/react/tree/v16.8.1/packages/react-reconciler）

React 16.8开放了Hooks，让FunctionalComponent具有ClassComponent的功能。
怎么做到的呢？分析源码

## 理解 useState 与 useReducer

一、react源码中，useState是特殊的useReducer。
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
```
而使用useState的代码，其实可改为useReducer：
```jsx
function basicStateReducer (state, action) {
  return typeof action === 'function' ? action(state) : action;
}
🔥 const [count, setCount] = useReducer(basicStateReducer, initialState.count);
```
两者很相似，可以认为useState只是修改store中的一个值（如上是count），而useReducer支持修改整个store。（当然换个思路，也可以把整个store用来做useState的initialValue，在setState里做switch 达到useReducer的作用）

接下来看源码进一步证实：
（关键源码位于`packages/react-reconciler/src/ReactFiberHooks.js`）
```jsx
// useState hook uses useReducer and it simply provides it with a pre-defined reducer handler
function basicStateReducer<S>(state: S, action: BasicStateAction<S>): S {
  // 当action（在useState例子里，action就是setCount的参数）是函数时，得到新值为action(state)，否则为action
  return typeof action === 'function' ? action(state) : action;
}

// ----（1）updateState 与 updateReducer ----
// 每次state的update，都复用updateReducer
function updateState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  return updateReducer(basicStateReducer, (initialState: any));
}

// ----（2）mountState 与 mountReducer ----
function mountReducer<S, I, A>(
  reducer: (S, A) => S,
  initialArg: I,
  init?: I => S,
): [S, Dispatch<A>] {
  const hook = mountWorkInProgressHook();
  let initialState;
  if (init !== undefined) {
    initialState = init(initialArg);
  } else {
    initialState = ((initialArg: any): S);
  }
  hook.memoizedState = hook.baseState = initialState;
  const queue = (hook.queue = {
    last: null,
    dispatch: null,
    eagerReducer: reducer,
    eagerState: (initialState: any),
  });
  const dispatch: Dispatch<A> = (queue.dispatch = (dispatchAction.bind(
    null,
    // Flow doesn't know this is non-null, but we do.
    ((currentlyRenderingFiber: any): Fiber),
    queue,
  ): any));
  return [hook.memoizedState, dispatch];
}

// 为方便diff，与mountReducer相同的部分都注释掉了，关注不同的即可。
function mountState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  // const hook = mountWorkInProgressHook();
  if (typeof initialState === 'function') {
    initialState = initialState();
  }
  // hook.memoizedState = hook.baseState = initialState;
  // const queue = (hook.queue = {
  //   last: null,
  //   dispatch: null,
       eagerReducer: basicStateReducer,
  //   eagerState: (initialState: any),
  // });
  // const dispatch: Dispatch<
       BasicStateAction<S>,
  //   > = (queue.dispatch = (dispatchAction.bind(
  //     null,
  //     // Flow doesn't know this is non-null, but we do.
  //     ((currentlyRenderingFiber: any): Fiber),
  //     queue,
  //   ): any));
  // return [hook.memoizedState, dispatch];
}

```
ReactFiberHooks整个文件，关于hooks部分只告诉我们：
1. update / mount 阶段，use state和reducer的关系：
  * mount阶段执行mountState/mountReducer，update阶段执行updateState/updateReducer
  * updateState复用了updateReducer（区别只是updateState将reducer设置为updateReducer）
  * mountState虽没直接复用mountReducer，但与之如出一辙（区别只是mountState将reducer设置为basicStateReducer）
2. useReducer返回`[state, dispatch]`，其中第二个参数dispatch是个function，它在 (1) render阶段：接受action -> 创建一个 update对象 `{action, next: null}` -> 将该update推送到`renderPhaseUpdates.quene`队尾。（2）commit阶段：挨个执行`renderPhaseUpdates.quene`队尾的update。

3. useState返回useReducer的返回，也是`[a reducer state, an action dispatcher]`，所以`setCount`也是个dispatch：
```jsx
// 结合上文的`basicStateReducer`
// dispatch(action) 即 dispatch(0)，action不是函数，直接返回action
<button onClick={() => setCount(initialCount)}>Reset</button>

// dispatch(action) 即 dispatch(prevCount => prevCount + 1)，action是个函数，于是返回action(state) 即 action(count) 即 `count + 1`
<button onClick={() => setCount(prevCount => prevCount + 1)}> + </button>
```
由此，理解 useState 与 useReducer，只需要理解mountReducer & updateReducer。

二、理解mountReducer & updateReducer



## 推荐阅读

- [React hooks: not magic, just arrays](https://medium.com/@ryardley/react-hooks-not-magic-just-arrays-cd4f1857236e)，中文翻译：[React hooks都是数组，没那么神秘](https://mp.weixin.qq.com/s/KPgGUjMjpTK3fA1Zjw5MNA)

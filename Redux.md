**1. What Is "Redux"?**

* A single store containing "global" state
* Dispatching plain object actions to the store when something happens in the app
* Pure reducer functions looking at those actions and returning immutably updated state

* Middleware to enable side effects
* Thunk functions that contain sync or async logic with side effects

**createStore** to actually create a Redux store

**combineReducers**  to combine multiple slice reducers into a single larger reducer

**applyMiddleware**  to combine multiple middleware into a store enhancer
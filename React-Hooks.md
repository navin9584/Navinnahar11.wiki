
**1. What do you understand by React hooks?**

Hooks are the newly added features in React v16.8. They are in-built functions that allow the developers to use state and life cycle methods within the components in React

**2. What are the benefits of using React hooks?**
* If you use React Hooks, you can code in React without using classes.
* You can easily test and reuse existing states in your code using hooks

**3. Will react hooks work inside the class component? What do you think?**

 No, react hooks won’t work inside the class component.

**4. What is the use of useState() in React Hooks?**

useState is one of the built-in React hooks. It allows you to track the state in a functional component in React.

**5. What is the use of useEffect in React Hooks?**

useEffect is one of the built-in React Hooks. It allows you to manage side effects in your functional components in React.

The useEffect accepts two arguments a callback function and dependencies. The callback function contains the side effects, while the dependencies are optional. If the value of the dependencies has changed between the rendering, then only useEffect() to execute the callback function.

1. No dependency passed:

useEffect(() => {
  //Runs on every render
});

2. An empty array:

useEffect(() => {
  //Runs only on the first render
}, []);

3. Props or state values:

useEffect(() => {
  //Runs on the first render
  //And any time any dependency value changes
}, [prop, state]);



**6. What is the use of useRef in React Hooks?**

useRef is one of the built-in React Hooks. It allows you to persist values between render. You can also use it to store a mutable value that does not cause a re-render when updated. You must pass the initial value inside the useRef, which returns a mutable ref object. The object has a property called "current", where the value is persisted.

**7. What is the use of the useCallback hook?**

useCallback is one of the react hooks used to prevent functions declared within the body of function components from being recreated on every render.

**8. What is the use of the useMemo hook?**

the useMemo hook is used to memoise an expensive operation that we give it. The term "memoise" refers to remembering past values that have already been computed.
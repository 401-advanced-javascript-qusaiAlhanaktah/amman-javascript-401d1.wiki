# Hooks API
**Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.**
**This page describes the APIs for the built-in Hooks in React.**

## Basic Hooks
1. useState: Returns a stateful value, and a function to update it.
2. useEffect: Accepts a function that contains imperative, possibly effectful code.
3. useContext: Accepts a context object (the value returned from React.createContext) and returns the current context value for that context.

## Additional Hooks
1. useReducer: An alternative to useState. Accepts a reducer of type (state, action) => newState, and returns the current state paired with a dispatch method.
2. useCallback: Returns a memoized callback.
3. useMemo: Returns a memoized value.
4. useRef: useRef returns a mutable ref object whose .current property is initialized to the passed argument (initialValue). 
5. useImperativeHandle: useImperativeHandle customizes the instance value that is exposed to parent components when using ref.
6. useLayoutEffect: he signature is identical to useEffect, but it fires synchronously after all DOM mutations.
7. useDebugValue: useDebugValue can be used to display a label for custom hooks in React DevTools.


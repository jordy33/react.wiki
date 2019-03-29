### Redux Hello World

Let us understand how the react-redux works through the below diagram
![](https://github.com/jordy33/react/blob/master/intro/react_redux_work.jpg?raw=true)

1. STORE − Stores all your application state as a JavaScript object. Redux introduces the concept of a global store which lives at the highest level of you application and can pass down data to all components, this is a great solution to share state across your application.

2. PROVIDER − The Provider makes the Redux store available to any nested components that have been wrapped in the connect() function.

3. CONTAINER − Get apps state & provide it as a prop to components. Containers receive app state updates and dispatch actions.

4. COMPONENT − User interacts through view component

5. ACTIONS − Causes a change in store, it may or may not change the state of your app

6. REDUCER − Only way to change app state, accept state and action, and returns updated state.
```
```

[Redux Dev Tools](https://github.com/reduxjs/redux-devtools/blob/master/docs/Walkthrough.md#manual-integration)

Chrome React Developer Tools 
[[here]](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)

Entry Point
index.js
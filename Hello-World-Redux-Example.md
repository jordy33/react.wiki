### Redux Hello World

Let us understand how the react-redux works through the below diagram
![](https://github.com/jordy33/react/blob/master/intro/react_redux_work.jpg?raw=true)

1. STORE − Redux introduces the concept of a global store which lives at the highest level of you application and can pass down data to all components, this is a great solution to share state across your application. Stores all your application state as a JavaScript object. The state of your whole application is an object within a single store, this is the single source of truth.

2. PROVIDER − The Provider makes the Redux store available to any nested components that have been wrapped in the connect() function. 

3. CONTAINER − Get apps state & provide it as a prop to components. Containers receive app state updates and dispatch actions.

4. COMPONENT − User interacts through view component

5. ACTIONS − Causes a change in store, it may or may not change the state of your app

6. REDUCER − Only way to change app state, accept state and action, and returns updated state. Changes to the state are made through pure functions called reducers. Reducers take the previous state and an action, and return the next state.

The connect() function connects a React component to a Redux store.

It provides its connected component with the pieces of the data it needs from the store, and the functions it can use to dispatch actions to the store.

### Installing Development tools

[Redux Dev Tools](https://github.com/reduxjs/redux-devtools/blob/master/docs/Walkthrough.md#manual-integration)

Chrome React Developer Tools 
[[here]](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
### Step 1 (Create App)
```
npx create-react-app helloworld
npm install npm install redux@^2.0.0
npm install react-redux
```

### 1. STORE and PROVIDER Definition Edit Entry Point:/src/index.js

```
import React from 'react'
import { render } from 'react-dom'
import { Provider } from 'react-redux'
import { createStore } from 'redux';
import reducer from '../src/reducer/index'
import App from '../src/App'
import './index.css';

const store = createStore(
   reducer,
   window.__REDUX_DEVTOOLS_EXTENSION__ && 
   window.__REDUX_DEVTOOLS_EXTENSION__()
)
render(
   <Provider store = {store}>
      <App />
   </Provider>, document.getElementById('root')
)
```
### 2. Container Definition: Create /src/container/counterContainer.js
```
import { connect } from 'react-redux'
import Counter from '../component/counter'
import { increment, decrement, reset } from '../actions';

const mapStateToProps = (state) => {
   return {
      counter: state
   };
};
const mapDispatchToProps = (dispatch) => {
   return {
      increment: () => dispatch(increment()),
      decrement: () => dispatch(decrement()),
      reset: () => dispatch(reset())
   };
};
export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```

### Create component Create: /src/component/counter.js
```
import React, { Component } from 'react';
class Counter extends Component {
   render() {
      const {counter,increment,decrement,reset} = this.props;
      return (
         <div className = "App">
            <div>{counter}</div>
            <div>
               <button onClick = {increment}>INCREMENT BY 1</button>
            </div>
            <div>
               <button onClick = {decrement}>DECREMENT BY 1</button>
            </div>
            <button onClick = {reset}>RESET</button>
         </div>
      );
   }
}
export default Counter;
```
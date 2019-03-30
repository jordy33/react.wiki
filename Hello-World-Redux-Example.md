### Redux Hello World

Let us understand how the react-redux works through the below diagram
![](https://github.com/jordy33/react/blob/master/intro/react_redux_work.jpg?raw=true)

1. STORE − Redux introduces the concept of a global store which lives at the highest level of you application and can pass down data to all components, this is a great solution to share state across your application. Stores all your application state as a JavaScript object. The state of your whole application is an object within a single store, this is the single source of truth.

2. PROVIDER − The Provider makes the Redux store available to any nested components that have been wrapped in the connect() function. 

3. CONTAINER − Containers receive app state updates and dispatch actions.

4. COMPONENT − User interacts through view component

5. ACTIONS − Causes a change in store, it may or may not change the state of your app. Action creators are responsible for creating an action

6. REDUCER − Only way to change app state, accept state and action, and returns updated state. Changes to the state are made through pure functions called reducers. Reducers take the previous state and an action, and return the next state. Reducers specify how the application’s state changes in response to actions sent to the store. Actions only describe the fact that something happened, but don’t describe how the application’s state changes.The reducer is a pure function that takes the previous state and an action, and returns the next state. 
Two important points about reducers:

-It does not mutate the state ❕
-The previous state is returned in the default case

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
import Counter from './components/counter'
import './index.css';

const store = createStore(
   reducer,
   window.__REDUX_DEVTOOLS_EXTENSION__ &&
   window.__REDUX_DEVTOOLS_EXTENSION__()
)
render(
   <Provider store = {store}>
      <Counter />
   </Provider>, document.getElementById('root')
)
```
### 2. Container, Component & Action Creators Definition & connect to store: Create /src/component/counter.js
```
import React, { Component } from 'react';
import { connect } from 'react-redux'
import './counter.css';

// Component Definition
class Counter extends Component {
   render() {
      return (
         <div className = "App">
            <div>Count: {this.props.counter}</div>
            <div>
               <button onClick = {this.props.incrementCounter}>INCREMENT BY 1</button>
            </div>
            <div>
               <button onClick = {this.props.decrementCounter}>DECREMENT BY 1</button>
            </div>
            <button onClick = {this.props.resetCounter}>RESET</button>
         </div>
      );
   }
}

// Action creators are functions that create actions
function ActionCreatorIncrement() {
   return {
      type: 'INCREMENT'
   }
}
function ActionCreatorDecrement() {
   return {
      type: 'DECREMENT'
   }
}
function ActionCreatorReset() {
   return { type: 'RESET' }
}

// Container Definition
const mapStateToProps = (state) => {
   return {
      counter: state
   };
};

const mapDispatchToProps = (dispatch) => {
   return {
      incrementCounter: () => dispatch(ActionCreatorIncrement()),
      decrementCounter: () => dispatch(ActionCreatorDecrement()),
      resetCounter: () => dispatch(ActionCreatorReset())
   };
};
// End of Container Definition

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```
### 3. Reducer: Create /src/reducer/index.js
```
const reducer = (state = 0, action) => {
   switch (action.type) {
      case 'INCREMENT': return state + 1
      case 'DECREMENT': return state - 1
      case 'RESET' : return 0
      default: return state
   }
}
export default reducer;
```
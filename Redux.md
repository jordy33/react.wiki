
### Redux

Concepts:

* Redux is not part of React
* Redux is a separate JavaScript library that you can use with or any JavaScript framework
* What Problem it solves? 

It makes the state Management much easier in react. 
When an application grows in a certain level where readability comes to an issue. Makes life much easier
Imagine a Login Form and this information want to use it across the pages. If there was one global variable that manages it, so you can exit anywhere from your application. That what Redux come to the picture

Some things are managed in the store and some are managed globally

In React every single component has it’s own state and that the only way to pass down data from parent components into child components are props. This functions extremely well, but it also gets extremely messy when for example we have two components that don’t have a direct parent-child relationship but they both depend on the same data.

Basically props are used to pass data from component to component.
The state makes the React components interactive. You can read and write state, whereas props are read-only. Once the state changes, the component renders again. In addition, state can be passed as props to child components too.

### Create app
```
npx create-react-app reduxtest
cd reduxtest
```
### Install dependencies
```
npm install typescript
npm install ts-pnp
npm install redux react-redux --save
```

redux is the library for state management
react-redux Its a Binding library for React and redux

### Start
```
npm start
```


### Edit App.js
```
import React, { Component } from 'react';
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="App">
      </div>
    );
  }
}

export default App;
```

This should give us a nice blank app

### Create a New Pure functional Component
Go to the src Directory and create a file Counter.js
```
import React from 'react';

function Counter(props){
    return(
        <div>
            <h1>I'm a counter</h1>
        </div>
    )
}

export default Counter;
```

### Edit App.js
```
import React from 'react';

function Counter(props){
    return(
        <div>
            <h1>I'm a counter</h1>
        </div>
    )
}

export default Counter;
```

### Pass data from component to component using props
Edit Counter.js
```
import React from 'react';

function Counter(props){
    return(
        <div>
            <h1>I'm a counter</h1>
            <p>Count: {props.count}</p>
            <button>increment</button>
        </div>
    )
}

export default Counter;
```
Edit App.js
```
import React, { Component } from 'react';
import './App.css';
import Counter from './Counter'

class App extends Component {
  render() {
    return (
      <div className="App">
        <Counter count="5"/>
      </div>
    );
  }
}

export default App;
```

At this point all the data is passing using React
```
I'm a counter
Count: 5

increment
```
### Basic Flow Redux

![](https://github.com/jordy33/react/blob/master/intro/02-diagram.png?raw=true)

We have a component:
1. When we click the button in the component that says Increment We are going to create an action. 
2. Then we are to dispatch the action to what we call the Store
3. Then the Store will run through the reducer. 
4. Then The reducer is going to change the state of the component 

(One way flow)

Redux doesn't have a Dispatcher or support many stores. Instead, there is just a single store with a single root reducing function. As your app grows, instead of adding stores, you split the root reducer into smaller reducers independently operating on the different parts of the state tree.

### Step 1: Setting the Store and default data

1. Go to the Counter.js and import connect from React-Redux, to help connect React and Redux
```
import {connect} from 'react-redux'
``` 
2. We need a function that will map anything from the state to props: mapStateToProps

Component->Store->State
Update the code Counter.js
```
import React from 'react';
import {connect} from 'react-redux'
function Counter(props){
    return(
        <div>
            <h1>I'm a counter</h1>
            <p>Count: {props.count}</p>
            <button>increment</button>
        </div>
    )
}

function mapStateToProps(state){
    console.log('mapStateToProps',state)
    return{
        count:state.count
    }
}
export default connect(mapStateToProps)(Counter);
```

Function connect will connect mapStateToProps with the component. It's the connector.
How os built: We Call function connect and will pass in mapStateToProps and then will immediately call what comes out of that.

connect(mapStateToProps)(Counter) --> This will create a new component (Counter) that hooks this function right here with our component and we export

Now our counter is different because is wrapped in something else.

The link between components:

mapStateToProps --> Connect --> Counter
That will produce an Error:
```
Error.. Could not find "store" in the context of "Connect(Counter)"
To Fix Pass a custom React context provider to <Provider> and the corresponding React context consumer to Connect(Counter) in connect options.
```
To Fix it. First we are going to Create Our Store
### Creating Store
1. Create folder inside src named store. 
2. Create file index.js (Here we are going to create the Redux store) This is where the reducer lives
The Reducer and the Store works all together

This will setup the default state for our Application
```
import {createStore} from 'redux'

//Find The state of our application

const initialState = {
    count:3
};
```

Then we need to create the reducer. 
The reducer it's a function.
The reducer takes to arguments: State and Action
```
const initialState = {
    count:8
};

const counterReducer = (state=initialState,action) => {
    console.log('reducer running',action);
    return state;

}

export default counterReducer;

```
We have to assign the first time that run the initial state

This will assign the first run the state of the application
Any subsequent will be passing the state (that it will be changing)


Son now we are going to create the store.
We create Store using the function Create Store that will import from Redux
We have to modify src/index.js
```
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import * as serviceWorker from './serviceWorker';
import { Provider } from 'react-redux';
import { createStore } from 'redux'
import counterReducer from './store';

const store = createStore(counterReducer);

ReactDOM.render((
  <Provider store={store}>
      <App />
  </Provider>
), document.getElementById('root'));
```
### Creating an action and Dispatching

So the reducer can run and we can change the data and therefore the component updated
1. We need to create a function mapDispatchToProps(dispatch)
2. The dispatch parameter is the dispatcher from Redux
3. We want to return in the json onIncrementClick a function

Edit Counter.js
```
import React from 'react';
import {connect} from 'react-redux'
function Counter(props){
    console.log('render',props);
    return(
        <div>
            <h1>I'm a counter</h1>
            <p>Count: {props.count}</p>
            <button onClick={props.onIncrementClick}>increment</button>
        </div>
    )
}

function mapStateToProps(state){
    console.log('mapStateToProps',state)
    return{
        count:state.count
    }
}

function mapDispatchToProps(dispatch){
    return{
        onIncrementClick: ()=> {
            console.log('clicking')
        }
    }

}

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```
We used the mapDispatchToProps to make events work in the component
Now We have to create an action to get into the flow
 
In Redux Action are objects that have a property called type. They can have another properties as well.
But they MUST have a property called type. You need type because you are going to use into the reducer to determine what kind of action actually is. So we define an action and dispatch it.
```
 const action = {type : 'INCREMENT'}
 dispatch(action);
```

The Flow is the following:

1. We are going to click the component
2. Its gonna create an action
3. Dispatch it
4. Run into the reducer
5. In the reducer you look the action type and then decide what you going to do. Is common to do switch.

```
const counterReducer = (state=initialState,action) => {
    console.log('reducer running',action);
    switch (action.type){
        case 'INCREMENT':
    }
    return state;

}
```
We want to return a brand new state object using a fancy feature of javascript called Object to sign.
We are passing a brand new object and then the state and the third object that will be the state of the object plus one.
```
const counterReducer = (state=initialState,action) => {
    console.log('reducer running',action);
    switch (action.type){
        case 'INCREMENT':
            return Object.assign({},state,{count:state.count+1});
        default:
            return state;
    }
}
```

So the flow it will be:
1. We start with a brand new object
2. Copy all the values out of the state to this brand new object
3. And then the third object will override the state with state.count plus one

### Adding Decrement: Edit reducer
Edit Store/index.js
```
const initialState = {
    count:1
};

const counterReducer = (state=initialState,action) => {
    console.log('reducer running',action);
    switch (action.type){
        case 'INCREMENT':
            return Object.assign({},state,{count:state.count+1});
        case 'DECREMENT':
            return Object.assign({},state,{count:state.count-1});
        default:
            return state;
    }
}

export default counterReducer;

```
### Edit counter.js
```
import React from 'react';
import {connect} from 'react-redux'
function Counter(props){
    console.log('render',props);
    return(
        <div>
            <h1>I'm a counter</h1>
            <p>Count: {props.count}</p>
            <button onClick={props.onIncrementClick}>increment</button>
            <button onClick={props.onDecrementClick}>decrement</button>
        </div>
    )
}

function mapStateToProps(state){
    console.log('mapStateToProps',state)
    return{
        count:state.count
    }
}

function mapDispatchToProps(dispatch){
    return{
        onIncrementClick: ()=> {
            console.log('clicking')
            const action = {type : 'INCREMENT'}
            dispatch(action);
        },
        onDecrementClick: ()=> {
            console.log('clicking')
            const action = {type : 'DECREMENT'}
            dispatch(action);
        },
    }

}

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```


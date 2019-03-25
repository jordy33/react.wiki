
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
2. Then we are to dispatch the action to what we call the store 
3. Then the Store will run through the reducer. 
4. Then The reducer is going to change the state of the component 




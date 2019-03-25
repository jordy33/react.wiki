### Redux

Concepts:

* Redux is not part of React
* Redux is a separate JavaScript library that you can use with or any JavaScript framework
* What Problem it solves? 

It makes the state Management much easier in react. 
When an application grows in a certain level where readability comes to an issue. Makes life much easier
Imagine a Login Form and this information want to use it across the pages. If there was one global variable that manages it, so you can exit anywhere from your application. That what Redux come to the picture

Some things are managed in the store and some are managed globally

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

This should give us an empty page


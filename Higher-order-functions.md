Understanding the Classic
To illustrate writing higher order functions with arrows, let’s look at a classic example: add. In ES5 that would look like this:
```
function add(x){
  return function(y){
    return y + x;
  };
}

var addTwo = add(2);
addTwo(3);          // => 5
add(10)(11);        // => 21
```
Use Case 1 — Compound Function
Transformation (From IBM)
It is a simple example of rewriting classic compound function into HOF
```
const add = x => y => y + x;

var addTwo = add(2);
addTwo(3);          // => 5
add(10)(11);        // => 21
```
Use Case 2 — Iteration Function
Short circuit Iteration Function, such as sort, forEach, filter, some
```
const isNumber = n => x => x === n
const arr = ['1','2','3']
arr.filter( isNumber("3") )
```
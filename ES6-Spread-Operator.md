### Introduction: Spread Operator

The spread operator allows an iterable to spread or expand individually inside a receiver. Iterables are anything that can be looped over such as strings, arrays, and sets. For example:
```
const codeburst = 'CODEBURST'; // Line 1
const characters = [ ...codeburst ]; // Line 2
// [ 'C', 'O', 'D', 'E', 'B', 'U', 'R', 'S', 'T' ]
```
In this case, the thing that we are expanding is the string CODEBURST. In line 2, the three dots act upon the string in the variable codeburst and spread each individual character inside the receiver. The receiver is the array. If you omit the receiver, you will get an error.

Here’s another example —
```
const items = ['This', 'is', 'a', 'sentence'];
console.log(items) // Line 1
console.log(...items) // Line 2
// [ 'This', 'is', 'a', 'sentence' ] // Output 1
// This is a sentence // Output 2
```
### Another example
Math.max takes n number of numeric parameters and returns the largest number in the group.
```
Math.max(5, 6, 8, 9, 11, 999);
// 999
```
Imagine that we don’t know beforehand how many numbers we are going to test. In the above example, there are six. We may have a hundred next time. If we hardcode the numbers like above, we lose the flexibility of checking maximum of more numbers at runtime.

Since we know from above that we can unpack an iterable inside an appropriate receiver, we may be able to solve the problem like this —
```
const numbers = [5, 6, 8, 9, 11, 999];
Math.max(...numbers)
```
Here’s an example with objects —
```
const obj = { name: 'Foo', age: 22 };
const newObj = { ...obj }
console.log(newObj)
// { name: 'Foo', age: 22 }
```
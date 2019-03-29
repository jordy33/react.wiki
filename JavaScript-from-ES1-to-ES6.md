JavaScript / ECMAScript
JavaScript was developed for Netscape. Netscape 2 was the first browser to run JavaScript.

After Netscape the Mozilla foundation continued to develop JavaScript for the Firefox browser.

The latest JavaScript version was 1.8.5. (Identical to ECMAScript 5).

ECMAScript was developed by ECMA International after the organization adopted JavaScript.

The first edition of ECMAScript was released in 1997.

This list compares the version numbers of the different products:
```
Year	JavaScript	ECMA	Browser
1996	1.0		Netscape 2
1997	 	ECMAScript 1	IE 4
1998	1.3	 	Netscape 4
1999	 	ECMAScript 2	IE 5
2000	 	ECMAScript 3	IE 5.5
2000	1.5	 	Netscape 6
2000	1.5	 	Firefox 1
2011	 	ECMAScript 5	IE 9 (Except "use strict")
2011	1.8.5		Firefox 4 (Except leading zeroes in parseInt)
2012	 		IE 10
2012	 	 	Chrome 23
2012	 	 	Safari 6
2013	 	 	Firefox 21
2013	 	 	Opera 15
2015	 	ECMAScript 2015	Partially Supported in all Browser
```
### ES6

What Are Arrow Functions?
Arrow functions – also called “fat arrow” functions, from CoffeeScript (a transcompiled language) — are a more concise syntax for writing function expressions. They utilize a new token, =>, that looks like a fat arrow. Arrow functions are anonymous and change the way this binds in functions.

Arrow functions make our code more concise, and simplify function scoping and the this keyword. They are one-line mini functions which work much like Lambdas in other languages like C# or Python. (See also lambdas in JavaScript). By using arrow functions, we avoid having to type the function keyword, return keyword (it’s implicit in arrow functions), and curly brackets.

Using Arrow Functions
There are a variety of syntaxes available in arrow functions, of which MDN has a thorough list. We’ll cover the common ones here to get you started. Let’s compare how ES5 code with function expressions can now be written in ES6 using arrow functions.

Basic Syntax with Multiple Parameters (from MDN)
```
// ES5
var multiplyES5 = function(x, y) {
  return x * y;
};

// ES6
const multiplyES6 = (x, y) => { return x * y };
```
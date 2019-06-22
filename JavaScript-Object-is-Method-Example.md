The Object.is() method determines whether two values are the same value.

# Description
Object.is() determines whether two values are the same value. Two values are the same if one of the following holds:

* both undefined
* both null
* both true or both false
* both strings of the same length with the same characters in the same order
* both the same object (means both object have same reference)
* both numbers and
* both +0
* both -0
* both NaN
* or both non-zero and both not NaN and both have the same value

# Examples
```javascript
Object.is('foo', 'foo');     // true
Object.is(window, window);   // true

Object.is('foo', 'bar');     // false
Object.is([], []);           // false

var foo = { a: 1 };
var bar = { a: 1 };
Object.is(foo, foo);         // true
Object.is(foo, bar);         // false

Object.is(null, null);       // true

// Special Cases
Object.is(0, -0);            // false
Object.is(-0, -0);           // true
Object.is(NaN, 0/0);         // true
```
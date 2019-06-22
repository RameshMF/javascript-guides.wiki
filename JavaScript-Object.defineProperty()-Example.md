The static method Object.defineProperty() defines a new property directly on an object, or modifies an existing property on an object, and returns the object.

# Example - Creating a property
```javascript
var user = {
    firstName : 'Ramesh',
    lastName : 'Fadatare',
    emailId : 'ramesh@gmail.com',
    age : 29
};

function test(){
    Object.defineProperty(user, 'fullName', {
        value: user.firstName + " " + user.lastName
      });
      console.log(user.fullName);
}

test();
```
Output:
```
Ramesh Fadatare
```
# Example - Modifying a property
```javascript
var o = {}; // Creates a new object

Object.defineProperty(o, 'a', {
  value: 37,
  writable: false
});

console.log(o.a); // logs 37
o.a = 25; // No error thrown
// (it would throw in strict mode,
// even if the value had been the same)
console.log(o.a); // logs 37. The assignment didn't work.

// strict mode
(function() {
  'use strict';
  var o = {};
  Object.defineProperty(o, 'b', {
    value: 2,
    writable: false
  });
  o.b = 3; // throws TypeError: "b" is read-only
  return o.b; // returns 2 without the line above
}());
```

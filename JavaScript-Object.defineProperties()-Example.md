The Object.defineProperties() method defines new or modifies existing properties directly on an object, returning the object.

# Example - Adding multiple properties
```javascript
var user = {
    firstName : 'Ramesh',
    lastName : 'Fadatare',
    emailId : 'ramesh@gmail.com',
    age : 29
};

Object.defineProperties(user, {
    fullName: {
      value: user.firstName + " " + user.lastName,
      writable: true
    },
    phoneNo: {
        value: 123456789
    },
    dob : {

    },
  });
  
console.log(user);
```
Output:
```
{firstName: "Ramesh", lastName: "Fadatare", emailId: "ramesh@gmail.com", age: 29, fullName: "Ramesh Fadatare", …}
age: 29
emailId: "ramesh@gmail.com"
firstName: "Ramesh"
lastName: "Fadatare"
dob: undefined
fullName: "Ramesh Fadatare"
phoneNo: 123456789
```
# Example 
```javascript
var obj = {};
Object.defineProperties(obj, {
  'property1': {
    value: true,
    writable: true
  },
  'property2': {
    value: 'Hello',
    writable: false
  }
  // etc. etc.
});
```
The Object.keys() method returns an array of a given object's own property names, in the same order as we get with a normal loop.

# Example 1
```javascript
 // using Object Literals
 var user = {
    firstName : 'Ramesh',
    lastName : 'Fadatare',
    emailId : 'ramesh@gmail.com',
    age : 29,
    getFullName : function (){
        return user.firstName + " " + user.lastName;
    }
}

function testNumberOfProperties(){
    let count = Object.keys(user).length;
    console.log("Number of properties in User object is : " + count);
}

testNumberOfProperties();
```
Output:
```
Number of properties in User object is : 5
```
# Example 2
One use of the Object.keys function is to create a copy of an object that has all the properties of it, except one:
```javascript
const car = {
  color: 'blue',
  brand: 'Ford'
}
const prop = 'color'

function createNewObject(){
    const newCar = Object.keys(car).reduce((object, key) => {
        if (key !== prop) {
          object[key] = car[key]
        }
        return object
      }, {})
      
      console.log(newCar);
}

createNewObject();
```
Output:
```
{brand: "Ford"}
```
The JavaScript delete operator removes a property from an object; if no more references to the same property are held, it is eventually released automatically.

# Example 1 - Delete a property from an object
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
    
    function testDeleteOperator(){
    
        console.log("before delete user object properties -> " + JSON.stringify(user));
    
        // delete properties
        delete user.firstName;
        delete user.age;
    
        // delete functions
        delete user.getFullName();
    
        console.log("after delete user object properties -> " + JSON.stringify(user));
    }
    
    testDeleteOperator();
```
Output:
```
before delete user object properties -> {"firstName":"Ramesh","lastName":"Fadatare","emailId":"ramesh@gmail.com","age":29}
after delete user object properties -> {"lastName":"Fadatare","emailId":"ramesh@gmail.com"}
```
# Example 2
The following snippet gives a simple example:
```javascript


var Employee = {
  age: 28,
  name: 'abc',
  designation: 'developer'
}

console.log(delete Employee.name);   // returns true
console.log(delete Employee.age);    // returns true

// When trying to delete a property that does 
// not exist, true is returned 
console.log(delete Employee.salary); // returns true
``` 
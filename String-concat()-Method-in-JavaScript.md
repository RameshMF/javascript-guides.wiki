* The concat() method concatenates the string arguments to the calling string and returns a new string.
* This method does not change the existing strings, but returns a new string containing the text of the joined strings.

# Syntax
```javascript
string.concat(string1, string2, ..., stringX)
```
Where string1, string2, ..., stringX - The strings to be joined.
# Examples
## Basic String.concat() method example
```javascript
var str1 = 'Hello';
var str2 = 'World';

console.log(str1.concat(' ', str2));
// expected output: "Hello World"

console.log(str2.concat(', ', str1));
// expected output: "World, Hello"
```
## More examples
```javascript
var hello = 'Hello, ';
console.log(hello.concat('Kevin', '. Have a nice day.'));
/* Hello, Kevin. Have a nice day. */

var greetList = ['Hello', ' ', 'Venkat', '!'];
"".concat(...greetList); // "Hello Venkat!"

"".concat({}); // [object Object]
"".concat([]); // ""
"".concat(null); // "null"
"".concat(true); // "true"
"".concat(4, 5); // "45"
```

1. The charAt() method returns the character at the specified index in a string.
2. The index of the first character is 0, the second character is 1, and so on.
3. The index of the last character in a string is string.length-1, the second last character is string.length-2, and so on.

# Syntax
```javascript
string.charAt(index)
```
Where the index is an integer representing the index of the character you want to return.

# Examples
## Retrieve first character of a string
```javascript
var str = "JavaScript";
var result = str.charAt(0);
console.log(result);
```
Output:
```
J
```
## Retrieve last character from string
```javascript
var str = "JavaScript";
var result = str.charAt(str.length-1);
console.log(result);
```
Output:
```
t
```
## Displaying characters at different locations in a string
```javascript
var anyString = 'Hello world';
console.log("The character at index 0   is '" + anyString.charAt()   + "'"); 
// No index was provided, used 0 as default

console.log("The character at index 0   is '" + anyString.charAt(0)   + "'");
console.log("The character at index 1   is '" + anyString.charAt(1)   + "'");
console.log("The character at index 2   is '" + anyString.charAt(2)   + "'");
console.log("The character at index 3   is '" + anyString.charAt(3)   + "'");
console.log("The character at index 4   is '" + anyString.charAt(4)   + "'");
console.log("The character at index 999 is '" + anyString.charAt(999) + "'");
```
Output:
```
The character at index 0   is 'H'
The character at index 0   is 'H'
The character at index 1   is 'e'
The character at index 2   is 'l'
The character at index 3   is 'l'
The character at index 4   is 'o'
The character at index 999 is ''
```

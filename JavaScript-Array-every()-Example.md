The every() method tests whether all elements in the array pass the test implemented by the provided function.

# Syntax
```javascript
arr.every(callback[, thisArg])
```
* callback - Function to test for each element.
* thisArg - Value to use as this when executing the callback.

# Examples
## Example 1:
```javascript
function isBelowThreshold(currentValue) {
  return currentValue < 40;
}

var array1 = [1, 30, 39, 29, 10, 13];

console.log(array1.every(isBelowThreshold));
```
Output:
```
true
```
## Example 2: Testing size of all array elements
```javascript
function isBigEnough(element, index, array) {
  return element >= 10;
}
[12, 5, 8, 130, 44].every(isBigEnough);   // false
[12, 54, 18, 130, 44].every(isBigEnough); // true
```
## Example 3: Using arrow functions
```javascript
[12, 5, 8, 130, 44].every(x => x >= 10); // false
[12, 54, 18, 130, 44].every(x => x >= 10); // true
```
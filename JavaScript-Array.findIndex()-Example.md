The findIndex() method returns the index of the first element in the array that satisfies the provided testing function. Otherwise, it returns -1, indicating no element passed the test.

# Syntax
```javascript
arr.findIndex(callback(element[, index[, array]])[, thisArg])
```
1. callback - A function to execute on each value in the array until the function returns true, indicating the desired element was found. It takes 3 arguments:
* element - The current element being processed in the array.
* index - Optional.The index of the current element being processed in the array.
* array - Optional. The array findIndex was called upon.
2. thisArg - Optional.Optional. Object to use as this when executing the callback.

# Examples
## Simple Array.findIndex() Example
```javascript
var array1 = [15, 22, 18, 30, 44];

function isLargeNumber(element) {
  return element > 30;
}

console.log(array1.findIndex(isLargeNumber));
```
Output:
```
4
```
## Example 2: Find the index of a prime number in an array
The following example returns the index of an element in the array that is a prime number, or -1 if there is no prime number.
```javascript
function isPrime(element, index, array) {
  var start = 2;
  while (start <= Math.sqrt(element)) {
    if (element % start < 1) {
      return false;
    } else {
      start++;
    }
  }
  return element > 1;
}

console.log([4, 6, 8, 12].findIndex(isPrime)); // -1, not found
console.log([4, 6, 7, 12].findIndex(isPrime)); // 2 (array[2] is 7)
```
## Example 3: Find index using arrow functionSection
The following example finds the index of a fruit using an arrow function:
```javascript
const fruits = ["apple", "banana", "cantaloupe", "blueberries", "grapefruit"];

const index = fruits.findIndex(fruit => fruit === "blueberries");

console.log(index); // 3
console.log(fruits[index]); // blueberries
```
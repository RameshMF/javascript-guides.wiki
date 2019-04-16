The indexOf() method returns the first index at which a given element can be found in the array, or -1 if it is not present.
# Syntax
```javascript
arr.indexOf(searchElement[, fromIndex])
```
* search - Element to locate in the array.
* fromIndex (Optional) - The index to start the search at. If the index is greater than or equal to the array's length, -1 is returned, which means the array will not be searched.

# Examples
## Simple Array indexOf() method example
```javascript
var progLangs = ['C', 'C++', 'Java', 'PHP', 'Python'];

console.log(progLangs.indexOf('C'));

// start from index 2
console.log(progLangs.indexOf('PHP', 2));

console.log(progLangs.indexOf('Python'));
```
Output:
```
0
3
4
```
## The following example uses indexOf() to locate values in an array
```javascript
var array = [2, 9, 9];
console.log(array.indexOf(2));     
console.log(array.indexOf(7));     
console.log(array.indexOf(9, 2));  
console.log(array.indexOf(2, -1)); 
console.log(array.indexOf(2, -3)); 
```
Output:
```
0
-1
2
-1
0
```
## Finding all the occurrences of an element
```javascript
var indices = [];
var array = ['a', 'b', 'a', 'c', 'a', 'd'];
var element = 'a';
var idx = array.indexOf(element);
while (idx != -1) {
  indices.push(idx);
  idx = array.indexOf(element, idx + 1);
}
console.log(indices);
```
Output:
```
[0, 2, 4]
```
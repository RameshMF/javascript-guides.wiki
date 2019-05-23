LocalStorage is a type of web storage that allows Javascript websites and apps to store and access data right in the browser with no expiration date. This means the data stored in the browser will persist even after the browser window has been closed. The localStorage property is read-only.

# Tip - Coding in Browser
Let's demonstrate how to store and view data stored in the web browser using the localStorage property. Let's code directly in a browser.

1. Enter some domain in the web browser, for example - "https://www.javaguides.net/".
2. Inspect web page and go to console.
3. Type below JavaScript code snippet and hit enter button.
```javascript
localStorage.setItem("firstName", "Ramesh");
```
4. Go to Application tab under Storage menu you can find LocalStorage and domain "https://www.javaguides.net/".
5. Click on domain "https://www.javaguides.net/" and filter for "key1".

The below gif file summarize the above steps:

diagram here
# JavaScript LocalStorage Methods
To use LocalStorage in your web applications, there are 5 methods to choose from:

1. setItem(): Add key and value to LocalStorage

1. getItem(): Retrieve a value by the key from LocalStorage

1. removeItem(): Remove an item by key from LocalStorage

1. clear(): Clear all LocalStorage

1. key(): Passed a number to retrieve nth key of a LocalStorage

## Syntax
```javascript
window.localStorage
```
Syntax for SAVING data to localStorage:
```javascript
localStorage.setItem("key", "value");
```
Syntax for READING data from localStorage:
```javascript
var lastname = localStorage.getItem("key");
```
Syntax for REMOVING data from localStorage:
```javascript
localStorage.removeItem("key");
```
Syntax for CLEAR all data:
```javascript
localStorage.clear();
```
Syntax for Key() Method:
```javascript
var KeyName = localStorage.key(index);
```
Let's demonstrate each method with example.
# localStorage.setItem() Method

This method just as the name implies allows you to store values in the LocalStorage object.

It takes two parameters, a key and a value. The key can be referenced later to fetch the value attached to it.
```javascript
localStorage.setItem("firstName", "Ramesh");
```
Where "firstName" is the key and "Ramesh" is the value. Also, note that LocalStorage can only store strings.

To store arrays or objects you would have to convert them to strings.

To do this we use the JSON.stringify() method before passing to setItem() .

```javascript
var user = {
	firstName : "Ramesh",
	lastName : "Fadatare"
}
localStorage.setItem("id", JSON.stringify(user));
```
# localStorage.getItem() Method
The getItem() method allows you to access the data stored in the browser’s localStorage object.

It accepts only one parameter which is the key and returns the value as a string.

To retrieve the user object from the key stored above:

localStorage.getItem('id');
This returns a string with value as;
```javascript
"{"firstName":"Ramesh","lastName":"Fadatare"}"
```
To use this value, you would have to convert it back to an object using JSON.parse() method.
```javascript
JSON.parse(localStorage.getItem('id'));
```
# localStorage.removeItem() Method
Let's use removeItem() method to remove item from key. Let's remove user object previuosly stored using setItem() method:
```javascript
localStorage.removeItem('id');
```
# localStorage.clear() Method
This method, when invoked clears the entire storage of all records for that domain. It does not receive any parameters.
```javascript
localStorage.clear();
```
# localStorage.key() Method
The key() method comes in handy in situations where you need to loop through keys and allows you pass a number or index to local storage to retrieve the name of the key.
```javascript
var KeyName = localStorage.key(index);
```

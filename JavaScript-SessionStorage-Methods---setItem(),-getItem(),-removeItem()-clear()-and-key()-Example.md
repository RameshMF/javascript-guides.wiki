The sessionStorage object stores data for only one session (the data is deleted when the browser tab is closed).
# Tip - Coding in Browser
Let's demonstrate how store and view data stored in the web browser using the sessionStorage property. Let's code directly in a browser.

1. Enter some domain in the web browser, for example - "https://www.javaguides.net/".
2. Inspect web page and go to console.
3. Type below JavaScript code snippet and hit enter button.
```javascript
sessionStorage.setItem("userName", "Ramesh");
```
4. Go to Application tab under Storage menu you can find SessionStorage -> "https://www.javaguides.net/".
5. Click on domain "https://www.javaguides.net/" and filter for "userName".

The below gif file summarize the above steps:

# JavaScript SessionStorage Methods
To use SessionStorage in your web applications, there are 5 methods to choose from:

1. setItem(): Add key and value to SessionStorage 

1. getItem(): Retrieve a value by the key from SessionStorage 

1. removeItem(): Remove an item by key from SessionStorage 

1. clear(): Clear all SessionStorage 

1. key(): Passed a number to retrieve nth key of a SessionStorage 
## Syntax
```javascript
window.sessionStorage
```
Syntax for SAVING data to sessionStorage:
```javascript
sessionStorage.setItem("key", "value");
```
Syntax for READING data from sessionStorage:
```javascript
var lastname = sessionStorage.getItem("key");
```
Syntax for REMOVING saved data from sessionStorage:
```javascript
sessionStorage.removeItem("key");
```
Syntax for REMOVING ALL saved data from sessionStorage:
```javascript
sessionStorage.clear();
```
Syntax for Key() Method:
```javascript
var KeyName = sessionStorage.key(index);
```
Let's demonstrate each method of SessionStorage with example.
# SessionStorage.setItem() Method

This method just as the name implies allows you to store values in the SessionStorage object.

It takes two parameters, a key and a value. The key can be referenced later to fetch the value attached to it.
```javascript
sessionStorage.setItem("firstName", "Ramesh");
```
Where "firstName" is the key and "Ramesh" is the value. Also, note that unlike LocalStorage, the SessionStorage can only store strings.

To store arrays or objects you would have to convert them to strings.

To do this we use the JSON.stringify() method before passing to setItem() .

```javascript
var user = {
	firstName : "Ramesh",
	lastName : "Fadatare"
}
sessionStorage.setItem("id", JSON.stringify(user));
```
Note that the data is deleted when the browser tab is closed.

# sessionStorage.getItem() Method
The getItem() method allows you to access the data stored in the browser’s sessionStorage object.

It accepts only one parameter which is the key and returns the value as a string.

To retrieve the user object from the key stored above:
```javascript
sessionStorage.getItem('id');
```
This returns a string with value as;
```javascript
"{"firstName":"Ramesh","lastName":"Fadatare"}"
```
To use this value, you would have to convert it back to an object using JSON.parse() method.
```javascript
JSON.parse(sessionStorage.getItem('id'));
```
# sessionStorage.removeItem() Method
Let's use removeItem() method to remove item from key. Let's remove user object previuosly stored using setItem() method:
```javascript
sessionStorage.removeItem('id');
```
# sessionStorage.clear() Method
This method, when invoked clears the entire storage of all records for that domain. It does not receive any parameters.
```javascript
sessionStorage.clear();
```
# sessionStorage.key() Method
The key() method comes in handy in situations where you need to loop through keys and allows you pass a number or index to local storage to retrieve the name of the key.
```javascript
var KeyName = sessionStorage.key(index);
```
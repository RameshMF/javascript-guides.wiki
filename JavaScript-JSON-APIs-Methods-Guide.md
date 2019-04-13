# 1. Overview
The JSON object contains methods for parsing JavaScript Object Notation (JSON) and converting values to JSON. JSON is a syntax for serializing objects, arrays, numbers, strings, booleans, and null. It is based upon JavaScript syntax but is distinct from it: some JavaScript is not JSON.

In this guide, you will learn how JavaScript Objects can be converted into JSON, and JSON can be converted back into JavaScript Objects.

# 2. JSON Methods
JSON object provides two methods to convert Javascript object to JSON and vice versa:
* JSON.parse() - Parses a JSON string and returns a JavaScript object
* JSON.stringify() - Convert a JavaScript object to a JSON string

## 2.1. JSON.parse()
The JSON.parse() method parses a string and returns a JavaScript object. An optional reviver function can be provided to perform a transformation on the resulting object before it is returned.

### Syntax
```javascript
JSON.parse(text[, reviver])
```
#### Parameter Values

* text - This is a required field. A string is written in JSON format
* reviver function - This parameter an optional. A function used to transform the result. 

### JSON.parse() Method Examples
Here is a simple example using JSON.parse() method, which returns Javascript object:
```javascript
var text = JSON.parse( '{ "firstName" : "Ramesh", "lastName" : "Fadatare",  "emailId" : "ramesh@gmail.com",  "age" : "29"  }');
console.log(text);
```
Output:
```
{firstName: "Ramesh", lastName: "Fadatare", emailId: "ramesh@gmail.com", age: "29"}
```
Note that above javascript object is printed in console.

How to use the reviver function:
```javascript
/*replace the value of "city" to upper case:*/
var text = '{ "name":"John", "age":"39", "city":"New York"}';
var obj = JSON.parse(text, function (key, value) {
  if (key == "city") {
    return value.toUpperCase();
  } else {
    return value;
  }
});
console.log(text);
```
Output:
```
{ "name":"John", "age":"39", "city":"New York"}
```

More examples:
```javascript
JSON.parse('{}');              // {}
JSON.parse('true');            // true
JSON.parse('"foo"');           // "foo"
JSON.parse('[1, 5, "false"]'); // [1, 5, "false"]
JSON.parse('null');            // null
```
## 2.2 JSON.stringify() Method
The JSON.stringify() method converts a JavaScript object or value to a JSON string, optionally replacing values if a replacer function is specified or optionally including only the specified properties if a replacer array is specified.
### Syntax
```javascript
JSON.stringify(value[, replacer[, space]])
```
#### Parameters
* value - This is parameter is required. The value to convert to a JSON string.
* replacer - This parameter is an optional. Either a function or an array used to transform the result. The replacer is called for each item.
* space - This parameter is an optional. A String or Number object that's used to insert white space into the output JSON string for readability purposes.

### JSON.stringify() Method Examples
Example 1: Let's create a Javascript object:
```javascript
  var user = {
    firstName : 'Ramesh',
    lastName : 'Fadatare',
    emailId : 'ramesh@gmail.com',
    age : 29
  }
```
Convert above Javascript object into JSON string as:
```javascript
JSON.stringify(user)
console.log(JSON.stringify(user));
```
Output:
```
{"firstName":"Ramesh","lastName":"Fadatare","emailId":"ramesh@gmail.com","age":29}
```

Example 2: Example replacer, as a function
```javascript
function replacer(key, value) {
  // Filtering out properties
  if (typeof value === 'string') {
    return undefined;
  }
  return value;
}

var foo = {foundation: 'Mozilla', model: 'box', week: 45, transport: 'car', month: 7};
JSON.stringify(foo, replacer);
```
Output:
```
"{"week":45,"month":7}"
```
Example 3: Example replacer, as an array
```javascript
If replacer is an array, the array's values indicate the names of the properties in the object that should be included in the resulting JSON string.
```javascript
var foo = {foundation: 'Mozilla', model: 'box', week: 45, transport: 'car', month: 7};
JSON.stringify(foo, ['week', 'month']);  
```
Output:
```
"{"week":45,"month":7}"
```
Example 4: The space argument example.
The space argument may be used to control spacing in the final string.

* If it is a number, successive levels in the stringification will each be indented by this many space characters (up to 10).
* If it is a string, successive levels will be indented by this string (or the first ten characters of it).

```javascript
JSON.stringify({ a: 2 }, null, ' ');
```
Output:
```
"{
 "a": 2
}"
```
Using a tab character mimics standard pretty-print appearance:
```javascript
JSON.stringify({ uno: 1, dos: 2 }, null, '\t');
```
Output:
```
"{
	"uno": 1,
	"dos": 2
}
```
# References
1. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
2. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse

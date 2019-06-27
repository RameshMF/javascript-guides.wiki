In this short tutorial, we will learn how to write a JavaScript on an HTML page with a simple example.

There two different ways we can use JavaScript code on an HTML page.

The below example demonstrates the first way. We need to create an HTML file and write this code on it. In below example, we are declaring the script tag inside the HTML file and, inside the script tag, we have the JavaScript code.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
    <script type="text/javascript">
        alert('Hello, World!');
        console.log('Hello, World!');
    </script>
</body>
</html>
```
For the second example, we need to create a JavaScript file named hello-world.js and, inside this file, we will insert the following code:
```javascript
alert('Hello, World!');
console.log('Hello, World!');
```
Then, our HTML file will look similar to this:
```html
<!DOCTYPE html>
<html>
   <head>
       <meta charset="UTF-8">
   </head>
  <body>
       <script src="hello-world.js">
      </script>
  </body>
</html>
```

The second example demonstrates how to include a JavaScript file inside an HTML file.

By executing any of these two examples, the output will be the same. However, the second example is best practice.

As a best practice, we will include any JavaScript code at the end of the body tag. This way, the HTML will be parsed by the browser and displayed before the scripts are loaded. This boosts the performance of the page.

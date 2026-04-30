# Introduction to JavaScript

## What is JavaScript
- JavaScript is the world's most popular programming language.
- JavaScript is the programming language of the Web.
- JavaScript is easy to learn.

## Why Study JavaScript?
- JavaScript is one of the 3 languages all web developers must learn:
  1. HTML to define the content of web pages  
  2. CSS to specify the layout of web pages  
  3. JavaScript to program the behavior of web pages  

---

## JavaScript Where To
- In HTML, JavaScript code is inserted between `<script>` and `</script>` tags.

## JavaScript in `<head>` or `<body>`
- You can place any number of scripts in an HTML document.
- Scripts can be placed in the `<body>`, or in the `<head>` section of an HTML page, or in both.

### JavaScript in `<head>`
- Runs before the page finishes loading.
- Can slow down the page if the script takes time to execute.
- Good for code that doesn’t depend on page content.

```html
<head>
  <script>
    console.log("Head script runs before the page loads.");
  </script>
</head>
<body>
  <h1>Hello</h1>
</body>
```

### JavaScript in `<body>`
- Runs after the page content above it is loaded.
- Does not slow down the initial display of the page.
- Good for code that needs to work with the page content.

```html
<body>
  <h1>Hello</h1>
  <script>
    console.log("Body script runs after the page content loads.");
  </script>
</body>
```

---

## External JavaScript
- Scripts can also be placed in external files.
- External scripts are practical when the same code is used in many different web pages.
- JavaScript files have the file extension `.js`.

```html
<script src="myScript.js"></script>
```

- You can place an external script reference in `<head>` or `<body>`.

---

## What is JavaScript?
- JavaScript is a programming language traditionally used for creating dynamic behavior on websites.
- It runs inside a browser (e.g., Chrome, Firefox) to add interactivity to web pages (like showing alerts or handling button clicks).

---

## What is Node.js?
- Node.js is a platform that allows you to run JavaScript outside the browser.
- It is used for creating server-side applications (like websites, APIs, and more).
- With Node.js, you can use JavaScript to build complete applications — both front-end and back-end.

---

## What is the V8 Engine?
- V8 is a JavaScript engine developed by Google.
- It powers the Chrome browser and is also used in Node.js.
- Its job is to take JavaScript code, convert it into machine code, and execute it.

### Key Point:
- V8 makes JavaScript run super-fast by optimizing its performance.

---

## How Are They Related?
1. JavaScript is the language.  
2. V8 is the engine that runs JavaScript code.  
3. Node.js uses the V8 engine to run JavaScript on the server.  

---

## How It Works Together
1. When you write JavaScript in Node.js, the code is sent to the V8 engine.  
2. The V8 engine converts the JavaScript code into machine code.  
3. The machine code is executed by the computer.  

---

## Why Do We Need Node.js?
- Browsers have built-in JavaScript engines, but they can only run JavaScript inside the browser.
- Node.js extends JavaScript by adding tools like:
  - File handling (reading and writing files)
  - Networking (creating servers)
  - Database access
  - Package management (npm)

- Node.js lets you use JavaScript on your computer or server to build powerful applications.

---

## Analogy to Understand
- JavaScript: A chef who knows how to cook.  
- V8 Engine: A high-speed kitchen that helps the chef cook faster.  
- Node.js: A restaurant where the chef can cook full meals.  

---

## Summary
1. JavaScript: Language for both client-side and server-side.  
2. V8 Engine: Converts and executes JavaScript code.  
3. Node.js: Extends JavaScript to run outside the browser.  

---

## Setup and Running JavaScript
- Use VS Code editor.
- Create a folder: `JS practices`
- Create a file named `index.html`

```html
<html>
<head>
  <script>
    console.log("Hello");
  </script>
</head>
<body>
  Sample html
</body>
</html>
```

- Run the code.
- Go to console tab (Right Click → Inspect → Console).
- You can see the message “Hello” in the console.

---

## Understanding Variables in JavaScript

### Variables
- Used to store data values that can be referenced and manipulated throughout a program.

### Declaring Variables
JavaScript provides three ways to declare variables:
- `var` → function-scoped (not recommended for modern development)
- `let` → block-scoped (preferred for variables that may change)
- `const` → block-scoped (used for constants)

---

### Example
```js
var x = 10;
let y = 20;
const z = 30;

console.log(x, y, z);
```

---

### var Example
- var is function-scoped and allows redeclaration.
- Variables declared with var can be hoisted.

```js
console.log(a);
var a = 10;
console.log(a);

var a = 20;
console.log(a);
```

---

### let Example
- let is block-scoped.
- Redeclaration is not allowed within the same scope.

```js
{
  let b = 30;
  console.log(b);
}

// console.log(b);

let b = 40;
console.log(b);
```

---

### const Example
- const is block-scoped and must be initialized during declaration.
- Its value cannot be reassigned, but object/array contents can be updated.

```js
const c = 50;
console.log(c);

// c = 60;

const arr = [1, 2];
arr.push(3);
console.log(arr);
```

---

## Difference Between var, let, and const

| Feature        | var            | let          | const        |
|---------------|----------------|--------------|--------------|
| Scope         | Function scope | Block scope  | Block scope  |
| Redeclaration | Allowed        | Not Allowed  | Not Allowed  |
| Reassignment  | Allowed        | Allowed      | Not Allowed  |

---

## Console
- The console object is used to display data for debugging purposes.

### console.log()
```js
let name = "Alice";
let age = 25;

console.log("Name:", name);
console.log("Age:", age);
console.log("Sum:", 10 + 5);
```

### console.error()
```js
let x = -1;
if (x < 0) {
  console.error("Error: x cannot be negative!");
}
```

### console.warn()
```js
let y = 10;
if (y < 20) {
  console.warn("y is less than 20");
}
```

### console.table()
```js
const users = [
  { id: 1, name: "Alice", age: 24 },
  { id: 2, name: "Bob", age: 30 }
];

console.table(users);
```

---

## Data Types in JavaScript
- JavaScript data types define the kind of data a variable can hold.
- They are mainly categorized into primitive and non-primitive types.

---

### Primitive Data Types

#### Number
```js
let num = 42;
let pi = 3.14;
let notNumber = NaN;
```

#### String
```js
let singleQuote = 'Hello';
let doubleQuote = "World";
let templateLiteral = `Hello ${singleQuote}`;
```

#### Boolean
```js
let isVerified = true;
let hasAccess = false;
```

#### Undefined
```js
let notAssigned;
console.log(notAssigned);
```

#### Null
```js
let emptyValue = null;
```

---

### Non-Primitive Data Types

#### Object
```js
let person = {
  name: "Alice",
  age: 30,
  isDeveloper: true
};
```

#### Array
```js
let fruits = ["Apple", "Banana", "Cherry"];
```

#### Function
```js
function greet() {
  return "Hello!";
}
```

#### Date
```js
let today = new Date();
```

---

## Dynamic Typing
- JavaScript is dynamically typed, meaning a variable's type can change at runtime.

```js
let data = 42;
data = "Hello World";
data = true;
```

---

## Type Checking
```js
console.log(typeof 42);
console.log(typeof "Hello");
console.log(typeof true);
console.log(typeof null);
console.log(typeof undefined);
```

---

## Functions in JavaScript
- A function is a reusable block of code designed to perform a specific task.

---

### Function Declaration
```js
function addTwoNumbers(a, b) {
  return a + b;
}

console.log(addTwoNumbers(5, 3));
```

---

### Function Expression
```js
const addTwoNumbers = function(a, b) {
  return a + b;
};

console.log(addTwoNumbers(10, 15));
```

---

### Parameters and Arguments
- Parameters are placeholders defined in the function definition.
- Arguments are the actual values passed when calling the function.

```js
function addTwoNumbers(a, b) {
  console.log("First number:", a);
  console.log("Second number:", b);
  return a + b;
}

let result = addTwoNumbers(7, 13);
console.log("Sum:", result);
```

---

### Example: User Input
```js
function addTwoNumbers(a, b) {
  return a + b;
}

let num1 = parseFloat(prompt("Enter the first number:"));
let num2 = parseFloat(prompt("Enter the second number:"));

let sum = addTwoNumbers(num1, num2);

alert("The sum is: " + sum);
```

---

## Calling JavaScript Function from HTML
- JavaScript functions can be called from HTML using event attributes such as onclick.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Welcome to JavaScript Programming!!</h2>

<script src="./sample.js"></script>

<button onclick="addTwoNumbers()">
  Add
</button>

</body>
</html>
```

### sample.js
```js
function addTwoNumbers() {
  let n1 = 1;
  let n2 = 2;
  let sum = n1 + n2;

  console.log("First Number=", n1);
  console.log("Second Number=", n2);
  console.log("Sum=", sum);
}
```

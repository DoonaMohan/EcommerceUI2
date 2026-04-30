# CONDITIONS IN JAVASCRIPT

## Variable
A variable is a named container used to store data that can be changed or reused in a program.

### Syntax
```js
let variableName = value;
```

### Types of Variables
1. var (Older Way)
- function-scoped (older, avoid if possible)

2. let
- modern, block-scoped (recommended)

3. const
- for constants (cannot be changed after assigning)

---

## Variable Declaration, Initialization, Redeclaration

```js
var age;       // declaration
age = 10;      // initialization
var age = 20;  // redeclaration
```

---

## Global vs Local Variables

### Global Variables
- Declared outside any function or block
- Accessible anywhere

### Local Variables
- Declared inside a function/block
- Accessible only within that scope

---

## Operators

### Assignment (=)
Used to assign value

### Loose Equality (==)
- Compares values after type conversion

### Strict Equality (===)
- Compares value and type

---

## String Concatenation
```js
let firstName = "John";
let lastName = "Doe";

let fullName = firstName + " " + lastName;
```

---

## Template Literals
```js
let fullName = `${firstName} ${lastName}`;
```

---

## Conditions in JavaScript

### if condition
```js
if (condition) {
  // code
}
```

### if-else
```js
if (condition) {
} else {
}
```

### if-else-if
```js
if (condition1) {
} else if (condition2) {
} else {
}
```

---

## Ternary Operator
```js
condition ? trueValue : falseValue;
```

---

## Switch Case
```js
switch(expression) {
  case value1:
    break;
  case value2:
    break;
  default:
}
```

---

## Loops

### for loop
```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

### while loop
```js
let i = 1;
while (i <= 5) {
  console.log(i);
  i++;
}
```

### do-while loop
```js
let i = 1;
do {
  console.log(i);
  i++;
} while (i <= 5);
```

### for...of loop
```js
let colors = ["red", "green", "blue"];
for (let color of colors) {
  console.log(color);
}
```

### for...in loop
```js
let obj = { name: "John", age: 20 };
for (let key in obj) {
  console.log(key, obj[key]);
}
```

---

## Refactoring Code
- Improves readability
- Reduces duplication
- Makes code maintainable

---

## Value Types (Primitive)
- Number, String, Boolean, null, undefined

Example:
```js
let a = 10;
let b = a;
b = 20;
```

---

## Reference Types (Non-Primitive)
- Object, Array, Function

Example:
```js
let x = { name: "Alice" };
let y = x;
y.name = "Bob";
```

---

## Summary
- Variables store data
- Conditions control flow
- Loops repeat tasks
- Primitive vs Reference types behave differently

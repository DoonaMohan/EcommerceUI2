# Objects in JavaScript

## What is an Object
- In JavaScript, an object is a collection of related data and/or functionality.
- Objects consist of key-value pairs where:
  - Keys are strings (or Symbols)
  - Values can be any valid JavaScript data type (including objects or functions)

## Creating Objects

```js
const student = {
  name: "Shamna",
  age: 22,
  course: "Data Science"
};
```

## How to Access Object Properties

- Dot notation
- Bracket notation

### Dot Notation

```js
console.log(student.name);
console.log(student.age);
console.log(student.course);
```

### Bracket Notation

```js
const student = {
  "first-name": "Shamna",
  age: 22,
  course: "Data Science"
};

console.log(student["first-name"]);

const property = "course";
console.log(student[property]);
```

## Object Destructuring

```js
const { name, age, course } = student;
```

## Nested Objects

```js
const student = {
  name: "Shamna",
  details: {
    course: "Data Science",
    college: "XYZ University"
  }
};

console.log(student.details.course);
```

## Methods in Object

```js
const student = {
  name: "Shamna",
  age: 22,
  course: "Data Science",

  introduce: function () {
    console.log(`Hi, I am ${this.name}`);
  }
};
```

## DOM Example

```html
<button onclick="changeBackgroundColor()">Change</button>

<script>
function changeBackgroundColor() {
  document.body.style.backgroundColor = "red";
}
</script>
```

## Arrays

```js
let fruits = ["apple", "banana", "cherry"];
```

### Array Methods

```js
fruits.push("grape");
fruits.pop();
console.log(fruits.length);
```

## Array of Objects

```js
let students = [
  { name: "Alice", age: 22 },
  { name: "Bob", age: 24 }
];

students.push({ name: "Eve", age: 21 });
```

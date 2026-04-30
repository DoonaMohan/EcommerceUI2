# 🚀 DAY 2 – Programming Fundamentals + JavaScript + API

---

# 🎯 Day 2 Learning Goals

By the end of Day 2, students should be able to:

- Understand what programming is  
- Work with variables and data types  
- Use conditions and loops  
- Write JavaScript inside HTML  
- Handle events and functions  
- Manipulate DOM  
- Work with REST APIs  
- Build simple applications  

---

# 🧠 Programming Fundamentals

## What is Programming?

Programming is giving instructions to a computer.

### Real-life Example

- If rain → take umbrella  
- If hungry → eat  

### Code Example

```js
let isRaining = true;

if (isRaining) {
  console.log("Take umbrella");
}
```

---

## Variables

Variables store data.

```js
let name = "Anjali";
let age = 21;
```

---

## Data Types

```js
let name = "Anjali";     // String
let age = 21;            // Number
let isStudent = true;    // Boolean
```

---

## Conditions

```js
let marks = 60;

if (marks >= 50) {
  console.log("Pass");
} else {
  console.log("Fail");
}
```

---

## Loops

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

---

# ⚡ Introduction to JavaScript

## What is JavaScript?

JavaScript is used to add interactivity to websites.

---

## Adding JS to HTML

```html
<script>
  console.log("Hello World");
</script>
```

---

## Variables (let, const)

```js
let age = 20;
const pi = 3.14;
```

---

## console.log()

```js
console.log("Hello Students");
```

---

## 👉 Activity

- Print your name  
- Print your age  

---

# 🍽️ Lunch Break

---

# 🧩 JavaScript Basics

## Functions

```js
function greet() {
  console.log("Welcome!");
}

greet();
```

---

## Events (onclick)

```html
<button onclick="sayHello()">Click</button>

<script>
function sayHello() {
  alert("Hello!");
}
</script>
```

---

## DOM Manipulation

```html
<p id="text">Hello</p>

<script>
document.getElementById("text").innerText = "Updated";
</script>
```

---

# 🧪 Activity – To-Do App

## HTML

```html
<input type="text" id="taskInput">
<button onclick="addTask()">Add</button>

<ul id="taskList"></ul>
```

## JavaScript

```js
function addTask() {
  let input = document.getElementById("taskInput");

  let li = document.createElement("li");
  li.innerText = input.value;

  document.getElementById("taskList").appendChild(li);

  input.value = "";
}
```

---

# 🌐 REST API

## What is API?

API allows communication between frontend and backend.

---

## GET / POST

- GET → Fetch data  
- POST → Send data  

---

## Using fetch()

```js
fetch("https://jsonplaceholder.typicode.com/posts")
  .then(res => res.json())
  .then(data => console.log(data));
```

---

# 🧪 Activity – Fetch API

```html
<ul id="products"></ul>
```

```js
fetch("https://fakestoreapi.com/products")
  .then(res => res.json())
  .then(data => {
    let list = document.getElementById("products");

    data.forEach(product => {
      let li = document.createElement("li");
      li.innerText = product.title;
      list.appendChild(li);
    });
  });
```

---

# 🏁 Mini Task

## Task: Display API Data in UI

### Requirements:

- Fetch data from API  
- Display:
  - Title  
  - Price  
  - Image  

---

# 🎯 Deliverable

👉 Product List Page

---

# ✅ End of Day 2

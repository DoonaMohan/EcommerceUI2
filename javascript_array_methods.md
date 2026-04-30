# 📦 JavaScript Array Methods (Simple Examples)

## 1. `push()` → Add item to end

👉 Adds a new element to the end of an array

``` js
let fruits = ["apple", "banana"];
fruits.push("orange");

console.log(fruits);
```

**Output:**

    ["apple", "banana", "orange"]

------------------------------------------------------------------------

## 2. `pop()` → Remove last item

👉 Removes the last element

``` js
let fruits = ["apple", "banana", "orange"];
fruits.pop();

console.log(fruits);
```

**Output:**

    ["apple", "banana"]

------------------------------------------------------------------------

## 3. `shift()` → Remove first item

👉 Removes the first element

``` js
let fruits = ["apple", "banana", "orange"];
fruits.shift();

console.log(fruits);
```

**Output:**

    ["banana", "orange"]

------------------------------------------------------------------------

## 4. `unshift()` → Add item to beginning

👉 Adds element at the start

``` js
let fruits = ["banana", "orange"];
fruits.unshift("apple");

console.log(fruits);
```

**Output:**

    ["apple", "banana", "orange"]

------------------------------------------------------------------------

## 5. `length` → Count elements

``` js
let fruits = ["apple", "banana", "orange"];
console.log(fruits.length);
```

**Output:**

    3

------------------------------------------------------------------------

## 6. `includes()` → Check if item exists

``` js
let fruits = ["apple", "banana", "orange"];
console.log(fruits.includes("banana"));
```

**Output:**

    true

------------------------------------------------------------------------

## 7. `indexOf()` → Find position

``` js
let fruits = ["apple", "banana", "orange"];
console.log(fruits.indexOf("banana"));
```

**Output:**

    1

------------------------------------------------------------------------

## 8. `slice()` → Get part of array

``` js
let fruits = ["apple", "banana", "orange"];
let result = fruits.slice(1, 3);
console.log(result);
```

**Output:**

    ["banana", "orange"]

------------------------------------------------------------------------

## 9. `splice()` → Add/Remove items

``` js
let fruits = ["apple", "banana", "orange"];
fruits.splice(1, 1);
console.log(fruits);
```

**Output:**

    ["apple", "orange"]

------------------------------------------------------------------------

## 10. `forEach()` → Loop through array

``` js
let fruits = ["apple", "banana", "orange"];
fruits.forEach(function(item) {
  console.log(item);
});
```

------------------------------------------------------------------------

## 11. `map()` → Transform array

``` js
let numbers = [1, 2, 3];
let result = numbers.map(function(num) {
  return num * 2;
});
console.log(result);
```

**Output:**

    [2, 4, 6]

------------------------------------------------------------------------

## 12. `filter()` → Filter data

``` js
let numbers = [1, 2, 3, 4];
let result = numbers.filter(function(num) {
  return num > 2;
});
console.log(result);
```

**Output:**

    [3, 4]

------------------------------------------------------------------------

## 13. `find()` → Get first match

``` js
let numbers = [1, 2, 3, 4];
let result = numbers.find(function(num) {
  return num > 2;
});
console.log(result);
```

**Output:**

    3

------------------------------------------------------------------------

# 🚀 Simple Summary

  Method      Use
  ----------- -------------------
  push()      Add to end
  pop()       Remove last
  shift()     Remove first
  unshift()   Add to start
  slice()     Copy part
  splice()    Add/remove/change
  map()       Modify all items
  filter()    Select some items
  find()      First match
  forEach()   Loop

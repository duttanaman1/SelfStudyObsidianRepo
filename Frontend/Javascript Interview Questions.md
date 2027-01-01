# Javascript Questions

## 1. What is Debouncing in JavaScript?
Debouncing is a smart way to handle events that fire repeatedly within a short time, such as typing in a search box or resizing a window. Instead of executing a function every single time the event is triggered, debouncing ensures the function runs only after the event stops firing for a specified time.

- prevents performance bottlenecks

```javascript
//without debounce
import React, { useState } from "react";

export default function SearchBox() {
  const [query, setQuery] = useState("");

  const handleChange = (e) => {
    const value = e.target.value;
    setQuery(value);
    // API called on every keystroke
    console.log("API Call:", value);
  };

  return (
    <input
      type="text"
      value={query}
      onChange={handleChange} // onChange -> API call immediately
      placeholder="Search..."
    />
  );
}
```

```javascript
// with debounce
import React, { useMemo, useState, useEffect } from "react";
import debounce from "lodash/debounce";

export default function SearchBox() {
  const [query, setQuery] = useState("");
  // Debounced function
  const debouncedSearch = useMemo( // used memo because Without it, debounce function recreated on every render
    () =>
      debounce((value) => {
        console.log("API Call:", value);
      }, 500),
    []
  );

  const handleChange = (e) => {
    const value = e.target.value;
    setQuery(value);
    // Delayed API call
    debouncedSearch(value);
  };

  // Cleanup
  useEffect(() => {
    return () => {
      debouncedSearch.cancel(); // Prevent API call after component unmount
    };
  }, [debouncedSearch]);

  return (
    <input
      type="text"
      value={query}
      onChange={handleChange} // onChange -> wait 500ms -> if no new typing -> API call
      placeholder="Search..."
    />
  );
}

```

- **Delay-based execution:** Runs the function after user activity has stopped
- **Improves performance:** Prevents excessive computations or network calls during rapid events
- **Flexible configurations:** Supports leading (immediate) and trailing (delayed) execution, and even a maximum wait time

While **debouncing** waits until user activity stops, **throttling** ensures the function runs at fixed intervals, regardless of how often the event occurs. Each technique suits specific use cases, such as search boxes (debouncing) versus scroll events (throttling).

## 2. Understanding `Promise.all()`
`Promise.all()` is a powerful method in JavaScript that allows you to handle multiple asynchronous tasks simultaneously. It takes an array of promises and returns a single promise that resolves when all the promises resolve, or rejects if any one of them fails.

```javascript
fetch() calls
   ↓
Promise.all(fetches)
   ↓
[Response, Response, Response]
   ↓
response.json()
   ↓
[Promise, Promise, Promise]
   ↓
Promise.all(jsonPromises)
   ↓
[Actual JSON Data]
```

```javascript
const promise1 = fetch('https://api.example.com/data/1');
const promise2 = fetch('https://api.example.com/data/2');
const promise3 = fetch('https://api.example.com/data/3')

Promise.all([promise1, promise2, promise3])
  .then(async (responses) => { // responses = [response1, response2, response3]
    const data = await Promise.all(
      responses.map((r) => r.json())
    );
    console.log(data);
  });
  
  // `Promise.all(fetches)` resolves when all `Response` objects are received, but response body parsing via `response.json()` is a separate asynchronous operation.
```

## 4. Understanding Event Emitters
An EventEmitter is a utility that enables objects to listen for and emit events. It implements the [[Observer Pattern|observer pattern]], allowing you to subscribe to actions or changes and handle them when triggered.
```javascript
const eventEmitter = new EventEmitter();

// Subscribe to an event
eventEmitter.on('customEvent', (data) => {
  console.log('Event emitted with data:', data);
});

// Emit the event
eventEmitter.emit('customEvent', { message: 'Hello, world!' });
```
EventEmitter allows flexible communication between components, making it useful in scenarios like state management, logging, or real-time updates.

## 5. What is `Array.prototype.reduce()`?

`Array.prototype.reduce()` is a versatile method for iterating through an array and reducing it to a single value. It processes each element with a callback function, carrying over an accumulator to build the final result. Common use cases include summing numbers, flattening arrays, or even building complex objects.
```javascript
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce(function (accumulator, currentValue) {
  return accumulator + currentValue;
}, 0);

console.log(sum); // Output: 15
```
## 6. Simplifying arrays – Flattening
Flattening transforms a nested array into a single-level array, making it more manageable
```javascript
const nestedArray = [1, [2, [3, [4, [5]]]]];
const flatArray = nestedArray.flat(Infinity);
// `.flat(Infinity)` ensures the entire array is flattened, no matter how deep. For less deeply nested arrays, you can specify the depth.
console.log(flatArray); // Output: [1, 2, 3, 4, 5]
```

## 7. Merging data structures
### Merging objects
#### Using the spread operator
```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { b: 3, c: 4 };

const mergedObj = { ...obj1, ...obj2 };

console.log(mergedObj); // Output: { a: 1, b: 3, c: 4 }
```
#### Using `Object.assign()`
```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { b: 3, c: 4 };

const mergedObj = Object.assign({}, obj1, obj2);

console.log(mergedObj); // Output: { a: 1, b: 3, c: 4 }
```
### Merging arrays
#### Using the spread operator
```javascript
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];

const mergedArray = [...array1, ...array2];

console.log(mergedArray); // Output: [1, 2, 3, 4, 5, 6]
```
#### Using `Array.concat()`
```javascript
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];

const mergedArray = array1.concat(array2);

console.log(mergedArray); // Output: [1, 2, 3, 4, 5, 6]
```
## 8. Selecting DOM Elements – `getElementsByClassName`
```javascript
// Fetch and loop through elements
const elements = document.getElementsByClassName('example'); // `HTMLCollection`
for (let i = 0; i < elements.length; i++) {
  console.log(elements[i].textContent);
}

const elements = document.getElementsByClassName('class1 class2');

const elements = document.querySelectorAll('.example');
```

## 9. JavaScript's optional chaining (`?.`)
```javascript
const user = { address: { city: 'New York' } };
console.log(user.address?.city); // 'New York'
```
## 11. Hoisting in JavaScript
Hoisting refers to how JavaScript moves variable and function declarations to the top of their scope during compilation. While only the declaration is hoisted (not the initialization), understanding hoisting helps in writing cleaner and bug-free code.
### Hoisting with `var`
Variables declared with `var` are hoisted and initialized as `undefined`. Accessing them before initialization results in `undefined`.
```javascript
console.log(foo); // undefined
var foo = 1;
console.log(foo); // 1
```
### Hoisting with `let`, `const`, and `class`

Variables declared with `let`, `const`, and `class` are hoisted but exist in a "temporal dead zone" until their declaration is reached, causing a `ReferenceError` if accessed early.
```javascript
console.log(y); // ReferenceError
let y = 'local';
```
Imports are hoisted, making them available throughout the module. However, their initialization happens before the module code executes.
```javascript
foo.doSomething(); // Works fine
import foo from './modules/foo';
```
## 12. What are the differences between JavaScript variables created using `let`, `var`, and `const`?

In JavaScript, `let`, `var`, and `const` are used to declare variables, but they differ in scope, initialization, redeclaration, reassignment, and behavior when accessed before declaration.
### Scope
```javascript
if (true) {
  var foo = 1;
  let bar = 2;
  const baz = 3;
}

console.log(foo); // 1
console.log(bar); // ReferenceError
console.log(baz); // ReferenceError
```
### Initialization
```javascript
var a; // Valid
let b; // Valid
const c; // SyntaxError: Missing initializer
```
### Redeclaration
```javascript
var x = 10;
var x = 20; // Allowed

let y = 10;
let y = 20; // SyntaxError: Identifier 'y' has already been declared
```
### Reassignment
```javascript
let a = 1;
a = 2; // Allowed

const b = 1;
b = 2; // TypeError: Assignment to constant variable
```
### Access before declaration
```javascript
console.log(foo); // undefined
var foo = 'foo';

console.log(bar); // ReferenceError
let bar = 'bar';
```
- Use `const` for variables that don't change to ensure immutability.
- Use `let` when reassignment is needed.
- Avoid `var` due to its hoisting and scoping issues.
## 13. Explain the difference between `==` and `===` in JavaScript?
The `==` operator checks for equality after performing type conversion, while `===` checks for strict equality without type conversion.
### Loose equality (`==`)
`==` allows type coercion, which means JavaScript converts values to the same type before comparison. This can lead to unexpected results.
```javascript
42 == '42'; // true
0 == false; // true
null == undefined; // true
```
### Strict equality (`===`)
`===` checks both value and type, avoiding the pitfalls of type coercion.
```javascript
42 === '42'; // false
0 === false; // false
null === undefined; // false
```
## 14. Understanding the Event Loop in JavaScript
The event loop is the backbone of JavaScript's asynchronous behavior, enabling single-threaded execution without blocking.
- JavaScript mechanism that handles asynchronous operations in a single-threaded environment.
- It continuously checks whether call stack is empty, then moves ready callbacks from queues to the stack.
```java
Call Stack
   ↓
All Microtasks
   ↓
One Macrotask
```

```javascript
console.log("1");

setTimeout(() => {
  console.log("2");
}, 0);

Promise.resolve().then(() => {
  console.log("3");
});

console.log("4");
```

```javascript
console.log("1")      -> stack -> execute
setTimeout(...)       -> browser API
Promise.then(...)     -> microtask queue
console.log("4")      -> execute

Call stack empty

Microtask queue first
=> console.log("3")

Then macrotask queue
=> console.log("2")
```

## 15. What is Event Delegation in JavaScript?
Event delegation is an efficient way to manage events for multiple elements by attaching a single event listener to their common parent.
Event delegation is a pattern where a single parent event listener handles events for child elements using event bubbling, improving performance and supporting dynamic DOM elements.
```HTML
<ul id="list">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```
Problem
```javascript
const items = document.querySelectorAll("li");

items.forEach((item) => {
  item.addEventListener("click", () => { //Separate listener for every li, Bad for large dynamic lists
    console.log(item.textContent);
  });
});
```
Solution
```javascript
const list = document.getElementById("list");
list.addEventListener("click", (event) => {
  // actual clicked element
  if (event.target.tagName === "LI") {
    console.log(event.target.textContent);
  }

});
```
How it works:
- Click happens on `li`
- Event bubbles upward
- Parent `ul` catches event
- `event.target` gives actual clicked child
## 16. How `this` works in JavaScript ES6
The value of `this` depends on how a function is called.
```javascript
function Timer() {
  this.seconds = 0;
  setInterval(() => {
    this.seconds++;
    console.log(this.seconds);
  }, 1000);
}

const timer = new Timer();
```
## 17. What sets `Cookies`, `sessionStorage`, and `localStorage` apart?
### Cookies

- **Function**: Stores small pieces of data sent along with HTTP requests to the server.
- **Limit**: Roughly 4KB per domain.
- **Lifetime**: Can persist or expire after a set time. Session cookies disappear when the browser closes.
- **Scope**: Accessible across pages and subdomains for a single domain.
- **Security**: Features like HttpOnly and Secure flags add extra security.
```javascript
document.cookie = 'userId=12345; expires=Fri, 31 Dec 2025 23:59:59 GMT; path=/';
```
### `localStorage`
- **Function**: Allows persistent data storage on the client side.
- **Limit**: About 5MB per origin.
- **Lifetime**: Data stays until explicitly removed.
- **Scope**: Shared across all tabs and windows for the same origin.
- **Security**: Accessible by JavaScript within the same origin.
```javascript
// Store data in localStorage
localStorage.setItem('username', 'john_doe');
console.log(localStorage.getItem('username'));

localStorage.removeItem('username');
// Clear all localStorage data
localStorage.clear();
```
### `sessionStorage`
- **Function**: Stores data for the duration of a page session.
- **Limit**: Similar to `localStorage` (around 5MB).
- **Lifetime**: Cleared when the tab or browser closes.
- **Scope**: Data is confined to the current tab or window.
- **Security**: Accessible by JavaScript on the same origin.
```javascript
// Store data in sessionStorage
sessionStorage.setItem('sessionId', 'abcdef');
// Retrieve data
console.log(sessionStorage.getItem('sessionId'));
// Remove an item
sessionStorage.removeItem('sessionId');
// Clear all sessionStorage data
sessionStorage.clear();
```

## 19. What's the difference between `null`, `undefined`?
### `undefined`
A declared variable that hasn't been assigned a value is `undefined`.
### `null`
Represents the intentional absence of any value. It's an explicit assignment.

## 21. How does `Function.prototype.bind` work?

The `bind` method is used to create a new function with a specific `this` value and, optionally, preset arguments. This ensures that the function always has the correct `this` context, regardless of how or where it's called.
```javascript
const john = {
  age: 42,
  getAge: function () {
    return this.age;
  },
};

console.log(john.getAge()); // 42

const unboundGetAge = john.getAge;
console.log(unboundGetAge()); // undefined

const boundGetAge = john.getAge.bind(john);
console.log(boundGetAge()); // 42

const mary = { age: 21 };
const boundGetAgeMary = john.getAge.bind(mary);
console.log(boundGetAgeMary()); // 21
```

## 22. Why use arrow functions in constructors?
Using arrow functions for methods in constructors automatically binds the `this` context to the constructor, avoiding the need to manually bind it. This eliminates issues caused by `this` referring to unexpected contexts.
```javascript
const Person = function (name) {
  this.name = name;
  this.sayName1 = function () {
    console.log(this.name);
  };
  this.sayName2 = () => {
    console.log(this.name); 
  };
};

const john = new Person('John');
const dave = new Person('Dave');

john.sayName1(); // John
john.sayName2(); // John

john.sayName1.call(dave); // Dave
john.sayName2.call(dave); // John
```

Arrow functions are particularly useful in React class components, ensuring methods maintain the correct context when passed to child components.

## 24. Differences between: `function Person(){}`, `const person = Person()`, and `const person = new Person()`?

### Key differences:

1. `function Person(){}`: A function declaration, typically used for constructors if written in PascalCase.
2. `const person = Person()`: Calls the function normally and assigns the result to `person`. No object creation happens unless explicitly returned.
3. `const person = new Person()`: Invokes the function as a constructor, creating a new object and setting its prototype to `Person.prototype`.
## 25. Function declarations vs. Function expressions
### Function declarations:
```javascript
foo(); // "Hello!"
function foo() {
  console.log('Hello!');
}
```
### Function expressions:
```javascript
foo(); // TypeError: foo is not a function
var foo = function () {
  console.log('Hello!');
};
```

## 27. What is a higher-order function?
1. **Accepts another function as an argument**:
```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

function greetUser(greeter, name) {
  console.log(greeter(name));
}

greetUser(greet, 'Alice'); // Hello, Alice!
```

2. **Returns another function**:
```javascript
function multiplier(factor) {
  return function (num) {
    return num * factor;
  };
}

const double = multiplier(2);
console.log(double(4)); // 8
```

## Passing Value from Parent to Child in React through Props
```javascript
import React, { useState } from "react";
import Child from "./Child";

export default function Parent() {
  const [count] = useState(10);
  return (
    <Child count={count} />
  );
}
```

```javascript
export default function Child({ count }) {
  return <h1>{count}</h1>;
}
```

## Passing Value from Child to Parent in React using Callback functions
```javascript
import React, { useState } from "react";
import Child from "./Child";

export default function Parent() {

  const [message, setMessage] = useState("");

  // callback function
  const receiveData = (data) => {
    setMessage(data);
  };

  return (
    <div>
      <h1>Parent Component</h1>
      <p>Message: {message}</p>
      <Child sendData={receiveData} />
    </div>
  );
}
```

```javascript
import React from "react";
export default function Child({ sendData }) {

  const handleClick = () => {
    sendData("Hello from Child");
  };

  return (
    <button onClick={handleClick}>
      Send to Parent
    </button>
  );
}
```

## 32. What's the difference between synchronous and asynchronous functions?
```javascript
const fs = require('fs');
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data); // Blocks until the file is fully read
console.log('Program ends');
```

```javascript
console.log('Start');

fetch('https://api.example.com/data')
  .then((response) => response.json())
  .then((data) => console.log(data)) // Non-blocking
  .catch((error) => console.error(error));

console.log('End');
```

## 36. What are the various data types in JavaScript?
JavaScript features a mix of primitive and non-primitive (reference) data types.
### Primitive data types
- **Number**: Includes integers and floating-point values.
- **String**: Text values enclosed in single, double quotes, or backticks.
- **Boolean**: Represents `true` or `false`.
- **Undefined**: A declared variable that hasn't been assigned a value.
- **Null**: Indicates an intentional lack of value.
- **Symbol**: A unique and immutable identifier often used as object property keys.
- **BigInt**: Handles large integers with arbitrary precision.

### Non-primitive data types
- **Object**: Collections of key-value pairs.
- **Array**: Ordered lists of elements.
- **Function**: First-class objects that can be assigned, passed, and returned.
- **Date**: Represents date and time values.
- **RegExp**: For pattern matching in strings.
- **Map**: A collection of key-value pairs, allowing any type of key.
- **Set**: Stores unique values, whether primitive or object references.

**Tip**: Use the `typeof` operator to determine the type of a variable.

## 37. How do you iterate over object properties and array items?
```javascript
Object.keys(obj).forEach((key) => console.log(key));
```

```javascript
Object.entries(obj).forEach(([key, value]) => console.log(`${key}: ${value}`));
```

```javascript
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}
```

```javascript
arr.forEach((element, index) => console.log(element, index));
```

```javascript
for (const element of arr) {
  console.log(element);
}
```

## 38. What are the benefits of spread syntax, and how is it different from rest syntax?
### Spread syntax (`...`)
The spread operator is used to expand elements of arrays or objects.

- **Copying arrays/objects**:
```javascript
const array = [1, 2, 3];
const newArray = [...array]; // [1, 2, 3]
```
- **Merging arrays/objects**:
```javascript
const arr1 = [1, 2];
const arr2 = [3, 4];
const mergedArray = [...arr1, ...arr2]; // [1, 2, 3, 4]
```

- **Passing function arguments**:
```javascript
const nums = [1, 2, 3];
console.log(Math.max(...nums)); // 3
```

### Rest syntax (`...`)
The rest operator collects multiple elements into an array or object.

- **Function parameters**:
```javascript
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b);
}
sum(1, 2, 3); // 6
```

- **Destructuring**:
```javascript
const [first, ...rest] = [1, 2, 3];
console.log(rest); // [2, 3]
```

## 39. What are the differences between Maps vs. Plain objects?

### `Map`
- Keys can be any type.
- Maintains the insertion order.
- Has a `size` property.
- Directly iterable.
```javascript
const map = new Map();
map.set('key', 'value');
console.log(map.size); // 1
```
### Plain objects
- Keys are strings or symbols.
- Iteration requires `Object.keys()`, `Object.values()`, or `Object.entries()`.
- No direct `size` property.
```javascript
const obj = { key: 'value' };
console.log(Object.keys(obj).length); // 1
```
## 41. What are practical use cases for arrow functions?
```javascript
// Traditional function syntax
const numbers = [1, 2, 3, 4, 5];
const doubledNumbers = numbers.map(function (number) {
  return number * 2;
});
console.log(doubledNumbers); // [2, 4, 6, 8, 10]

// Arrow function syntax
const doubledWithArrow = numbers.map((number) => number * 2);
console.log(doubledWithArrow); // [2, 4, 6, 8, 10]
```
## 42. What are callback functions in asynchronous operations?
A callback is a function passed as an argument to another function, executed after the completion of an asynchronous task.
```javascript
function fetchData(callback) {
  setTimeout(() => {
    const data = { name: 'John', age: 30 };
    callback(data);
  }, 1000);
}

fetchData((data) => {
  console.log(data); // { name: 'John', age: 30 }
});
```
## 43. What is debouncing and throttling?
Debouncing: execution of a function until a specified time has elapsed since its last invocation.
```javascript
function debounce(func, delay) {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func.apply(this, args), delay);
  };
}
```

Throttling ensures a function executes at most once within a set time interval.
```javascript
function throttle(func, limit) {
  let inThrottle;
  return (...args) => {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}
```

## 44. How does destructuring assignment work?
```javascript
// Array destructuring
const [a, b] = [1, 2];

// Object destructuring
const { name, age } = { name: 'John', age: 30 };
```

## 48. What are scopes in JavaScript?
```javascript
// Global scope
var globalVar = 'I am global';

function myFunction() {
  // Function scope
  var functionVar = 'I am in a function';

  if (true) {
    // Block scope
    let blockVar = 'I am in a block';
    console.log(blockVar); // Accessible here
  }
  // console.log(blockVar); // Error
}
```

# React
## 49. Explain prop drilling.
Prop drilling occurs when you pass data through multiple layers of components, even if some intermediate components don't need that data. This can make your code cumbersome and harder to maintain.
```javascript
// ParentComponent.js
import React from 'react';
import ChildComponentA from './ChildComponentA';

function ParentComponent() {
  const data = 'Hello from Parent';
  return <ChildComponentA data={data} />;
}

// ChildComponentA.js
import React from 'react';
import ChildComponentB from './ChildComponentB';

function ChildComponentA({ data }) {
  return <ChildComponentB data={data} />;
}

// ChildComponentB.js
import React from 'react';
import ChildComponentC from './ChildComponentC';

function ChildComponentB({ data }) {
  return <ChildComponentC data={data} />;
}

// ChildComponentC.js
import React from 'react';

function ChildComponentC({ data }) {
  return <h1>{data}</h1>;
}

export default ChildComponentC;
```
In the example above, `data` is passed from `ParentComponent` to `ChildComponentC` through `ChildComponentA` and `ChildComponentB`, which don't use it. This unnecessary passing exemplifies prop drilling. To avoid this, consider using the Context API for more efficient data sharing.

## 50. What are higher-order components (HOCs)?
HOCs are functions that take a component and return a new component, allowing for code reuse and abstraction of common functionality.
```javascript
function withLogging(WrappedComponent) {
  return function EnhancedComponent(props) {
    console.log('Rendering:', WrappedComponent.name);
    return <WrappedComponent {...props} />;
  };
}
```

## 17. Describe lazy loading in React.
Lazy loading is an optimization technique where components or modules are loaded only when they are needed, improving application performance.
```javascript
const LazyComponent = React.lazy(() => import('./LazyComponent'));

function App() {
  return (
    <React.Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </React.Suspense>
  );
}
```

## 23. What is server-side rendering (SSR)?
Server-side rendering (SSR) involves rendering components on the server before sending fully rendered HTML to clients, improving initial load times and SEO through efficient hydration processes.
##  Describe `useReducer` hook in React.
The `useReducer` hook is an alternative to `useState` for managing complex state logic by using reducers similar to Redux patterns.
```javascript
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </>
  );
}
```

##  Explain how you would implement routing in a React application using React Router?
```javascript
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';
function App() {
  return (
    <Router>
      <Switch>
        <Route path="/" exact component={Home} />
        <Route path="/about" component={About} />
        <Route path="/contact" component={Contact} />
      </Switch>
    </Router>
  );
}
```

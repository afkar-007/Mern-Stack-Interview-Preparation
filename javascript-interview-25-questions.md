# JavaScript Interview Preparation -- 25 Questions & Answers

A collection of JavaScript concepts, interview-ready answers, and
output-based examples for MERN Stack Developer preparation.

## Table of Contents

1.  [`var`, `let`, and `const`](#1-difference-between-var-let-and-const)
2.  [Hoisting with `var`](#2-what-is-hoisting-output-based-question)
3.  [`==` vs `===`](#3-difference-between--and-)
4.  [`null` vs `undefined`](#4-difference-between-null-and-undefined)
5.  [`map()`, `filter()`, and `reduce()`](#5-map-filter-and-reduce)
6.  [Synchronous vs asynchronous
    JavaScript](#6-synchronous-vs-asynchronous-javascript)
7.  [Promises](#7-what-is-a-promise)
8.  [`async` and `await`](#8-async-and-await)
9.  [Callback functions and callback
    hell](#9-callback-functions-and-callback-hell)
10. [Closures](#10-closures)
11. [`call()`, `apply()`, and `bind()`](#11-call-apply-and-bind)
12. [Shallow copy vs deep copy](#12-shallow-copy-vs-deep-copy)
13. [`forEach()` vs `map()`](#13-foreach-vs-map)
14. [`slice()` vs `splice()`](#14-slice-vs-splice)
15. [`localStorage`, `sessionStorage`, and
    cookies](#15-localstorage-sessionstorage-and-cookies)
16. [`==`, `===`, and `Object.is()`](#16--and-objectis)
17. [Event bubbling and event
    delegation](#17-event-bubbling-and-event-delegation)
18. [Debouncing vs throttling](#18-debouncing-vs-throttling)
19. [Promise
    combinators](#19-promiseall-promiseallsettled-promiserace-and-promiseany)
20. [`NaN`, `isNaN()`, and
    `Number.isNaN()`](#20-nan-isnan-and-numberisnan)
21. [Arrow functions vs regular
    functions](#21-arrow-functions-vs-regular-functions)
22. [Hoisting and the Temporal Dead
    Zone](#22-hoisting-and-the-temporal-dead-zone)
23. [`find()`, `findIndex()`, and
    `filter()`](#23-find-findindex-and-filter)
24. [`some()` vs `every()`](#24-some-vs-every)
25. [Error handling with Promises and async/await](#25-error-handling)

------------------------------------------------------------------------

## 1. Difference between `var`, `let`, and `const`

-   `var` is function-scoped (or globally scoped when declared outside a
    function). It can be redeclared and reassigned.
-   `let` is block-scoped. It can be reassigned but cannot be redeclared
    in the same scope.
-   `const` is block-scoped. It cannot be reassigned or redeclared in
    the same scope. It must be initialized when declared.
-   `var` is initialized with `undefined` during hoisting. `let` and
    `const` are also hoisted, but remain in the Temporal Dead Zone (TDZ)
    until their declaration is evaluated.

``` javascript
var a = 10;
var a = 20; // Allowed

let b = 10;
b = 20; // Allowed

const c = 10;
// c = 20; // TypeError
```

**Interview answer:** `var` is function-scoped, while `let` and `const`
are block-scoped. `var` allows redeclaration and reassignment, `let`
allows reassignment only, and `const` does not allow reassignment.

## 2. What is hoisting? (Output-based question)

Hoisting is JavaScript's behaviour of processing declarations before
executing code in their scope.

``` javascript
console.log(a);

var a = 10;

function test() {
    console.log(a);
    var a = 20;
    console.log(a);
}

test();
console.log(a);
```

**Output:**

``` text
undefined
undefined
20
10
```

**Explanation:**

-   The global `var a` is initialized as `undefined`, so the first log
    prints `undefined`.
-   Inside `test()`, the local `var a` is hoisted and shadows the global
    variable. Its first log is therefore `undefined`.
-   The local variable is then assigned `20`.
-   The global variable remains `10`.

## 3. Difference between `==` and `===`

-   `==` is loose equality. It may convert types before comparing.
-   `===` is strict equality. It compares without type coercion.

``` javascript
console.log(5 == "5");           // true
console.log(5 === "5");          // false
console.log(null == undefined);  // true
console.log(null === undefined); // false
```

**Interview answer:** `==` compares values after possible type
conversion, whereas `===` compares both value and type without type
conversion.

## 4. Difference between `null` and `undefined`

-   `undefined` usually means a variable has been declared but has not
    been assigned a value.
-   `null` is an intentional assignment that represents the absence of a
    value.

``` javascript
let a;
let b = null;

console.log(a);        // undefined
console.log(b);        // null
console.log(typeof a); // "undefined"
console.log(typeof b); // "object"
```

`typeof null` returning `"object"` is a historical JavaScript behaviour.

## 5. `map()`, `filter()`, and `reduce()`

-   `map()` transforms every element and returns a new array.
-   `filter()` returns a new array containing elements that pass a
    condition.
-   `reduce()` combines array elements into one accumulated result
    (which can be a number, object, array, or another value).

``` javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(num => num * 2);
const greaterThanTwo = numbers.filter(num => num > 2);
const total = numbers.reduce((sum, num) => sum + num, 0);

console.log(doubled);         // [2, 4, 6, 8, 10]
console.log(greaterThanTwo);  // [3, 4, 5]
console.log(total);           // 15
```

## 6. Synchronous vs asynchronous JavaScript

-   Synchronous code runs in sequence. The next statement waits for the
    current synchronous operation to finish.
-   Asynchronous operations allow JavaScript to continue running other
    code while waiting for work such as a timer or network request.
-   Promise callbacks run as microtasks. Timer callbacks such as
    `setTimeout()` run as tasks.

``` javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");

Promise.resolve().then(() => {
    console.log("D");
});

console.log("E");
```

**Output:**

``` text
A
C
E
D
B
```

The synchronous statements run first, then the Promise microtask, then
the timer task.

## 7. What is a Promise?

A Promise is a JavaScript object that represents the eventual completion
or failure of an asynchronous operation.

**Three states:**

1.  `pending` -- The operation is still in progress.
2.  `fulfilled` -- The operation completed successfully.
3.  `rejected` -- The operation failed.

**Promise methods:**

-   `.then()` handles a fulfilled result.
-   `.catch()` handles a rejection or an error in the preceding chain.
-   `.finally()` runs after the Promise settles, whether fulfilled or
    rejected.

``` javascript
const promise = new Promise((resolve, reject) => {
    resolve("Success");
});

promise
    .then(result => console.log(result))
    .catch(error => console.log(error))
    .finally(() => console.log("Completed"));
```

**Output:**

``` text
Success
Completed
```

## 8. `async` and `await`

-   `async` declares an asynchronous function. An async function always
    returns a Promise.
-   `await` pauses execution inside the async function until the awaited
    Promise settles. It does not block the entire JavaScript thread.
-   `async`/`await` provides a readable way to work with Promises.
    Errors can be handled with `try...catch`.

``` javascript
async function getData() {
    console.log("A");

    const result = await Promise.resolve("B");

    console.log(result);
    console.log("C");
}

console.log("D");
getData();
console.log("E");
```

**Output:**

``` text
D
A
E
B
C
```

The async function pauses at `await`, allowing the remaining synchronous
code to run before it resumes.

## 9. Callback functions and callback hell

A callback is a function passed as an argument to another function and
invoked by that function. A callback may run immediately or later,
depending on the code.

``` javascript
function first(callback) {
    console.log("First");
    callback();
}

function second() {
    console.log("Second");
}

first(second);
```

**Output:**

``` text
First
Second
```

**Callback hell** is deeply nested callback code that becomes difficult
to read, debug, and maintain. Promises and `async`/`await` can make
asynchronous flows easier to manage.

## 10. Closures

A closure is the combination of a function and its preserved access to
variables from its surrounding lexical scope, even after the outer
function has finished executing.

``` javascript
function counter() {
    let count = 0;

    return function () {
        count++;
        console.log(count);
    };
}

const result = counter();

result(); // 1
result(); // 2
result(); // 3
```

**Common uses:** data privacy, maintaining state, and creating function
factories.

## 11. `call()`, `apply()`, and `bind()`

All three methods can set the `this` value for a regular function.

-   `call()` invokes the function immediately and accepts arguments
    individually.
-   `apply()` invokes the function immediately and accepts arguments as
    an array (or array-like value).
-   `bind()` returns a new function with `this` and optionally some
    arguments pre-set. The returned function can be called later.

``` javascript
const person = { name: "Afkar" };

function greet(city, country) {
    console.log(this.name, city, country);
}

greet.call(person, "Chennai", "India");
greet.apply(person, ["Chennai", "India"]);

const result = greet.bind(person, "Chennai", "India");
result();
```

**Output:**

``` text
Afkar Chennai India
Afkar Chennai India
Afkar Chennai India
```

## 12. Shallow copy vs deep copy

-   A shallow copy creates a new outer object, but nested objects are
    still shared by reference.
-   A deep copy also creates independent copies of nested objects.

``` javascript
const user1 = {
    name: "Afkar",
    address: {
        city: "Chennai"
    }
};

const user2 = { ...user1 }; // Shallow copy

user2.name = "Rahul";
user2.address.city = "Bangalore";

console.log(user1.name);        // Afkar
console.log(user1.address.city); // Bangalore
```

The top-level `name` property is copied, but both objects refer to the
same nested `address` object.

For supported values, `structuredClone()` can create a deep copy:

``` javascript
const user3 = structuredClone(user1);
```

## 13. `forEach()` vs `map()`

-   `forEach()` executes a callback for each array element and returns
    `undefined`.
-   `map()` transforms each element and returns a new array.

``` javascript
const numbers = [1, 2, 3];

const a = numbers.forEach(num => num * 2);
const b = numbers.map(num => num * 2);

console.log(a); // undefined
console.log(b); // [2, 4, 6]
```

## 14. `slice()` vs `splice()`

-   `slice(start, end)` returns a selected portion of an array. The end
    index is excluded, and the original array is not modified.
-   `splice(start, deleteCount, ...items)` can remove, insert, or
    replace elements. It modifies the original array and returns the
    removed elements.

``` javascript
const numbers = [10, 20, 30, 40, 50];

const a = numbers.slice(1, 3);
const b = numbers.splice(1, 2);

console.log(a);       // [20, 30]
console.log(b);       // [20, 30]
console.log(numbers); // [10, 40, 50]
```

## 15. `localStorage`, `sessionStorage`, and cookies

  -------------------------------------------------------------------------------
  Feature           `localStorage`        `sessionStorage`      Cookies
  ----------------- --------------------- --------------------- -----------------
  Storage           Browser               Browser tab           Browser

  Lifetime          Until cleared         Until the tab's page  Configurable
                                          session ends          expiry

  Typical capacity  Several MB            Several MB            About 4 KB per
                    (browser-dependent)   (browser-dependent)   cookie

  Automatically     No                    No                    Yes, when domain,
  sent with HTTP                                                path, and cookie
  requests                                                      rules match
  -------------------------------------------------------------------------------

**Authentication note:** Avoid storing sensitive authentication tokens
in JavaScript-accessible storage when possible, because an XSS
vulnerability can expose them. An `HttpOnly`, `Secure`, appropriately
configured `SameSite` cookie is a common safer option. Cookie-based
authentication also needs suitable CSRF protection depending on the
application.

## 16. `==`, `===`, and `Object.is()`

`Object.is()` is similar to strict equality, but it treats `NaN` as
equal to itself and distinguishes positive zero from negative zero.

``` javascript
console.log(NaN === NaN);       // false
console.log(Object.is(NaN, NaN)); // true

console.log(+0 === -0);         // true
console.log(Object.is(+0, -0));  // false
```

## 17. Event bubbling and event delegation

**Event bubbling:** An event starts at its target element and propagates
upward through its ancestors.

**Event delegation:** Instead of attaching listeners to many child
elements, attach one listener to a common parent and use `event.target`
(often with `closest()`) to identify the relevant child.

``` javascript
document.querySelector("#parent").addEventListener("click", event => {
    if (event.target.closest("#child")) {
        console.log("Child clicked");
    }
});
```

If a child click is not stopped from bubbling, a listener on the child
runs before a bubbling listener on its parent.

**Benefits:** Fewer event listeners and easier handling of dynamically
added child elements.

## 18. Debouncing vs throttling

-   **Debouncing** delays a function until a period of inactivity has
    passed. If another event happens before the delay ends, the timer
    restarts.
-   **Throttling** limits a function so it runs at most once during a
    specified time interval.

**Examples:**

-   Debouncing: wait until a user stops typing before sending a search
    request.
-   Throttling: limit how often a scroll or resize handler runs while
    the user is scrolling or resizing.

## 19. `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `Promise.any()`

-   `Promise.all()` fulfills when all input Promises fulfill. It rejects
    as soon as one input rejects.
-   `Promise.allSettled()` waits for every input Promise to settle and
    returns an array of status objects.
-   `Promise.race()` settles with the first input Promise that settles,
    whether fulfilled or rejected.
-   `Promise.any()` fulfills with the first fulfilled input. It rejects
    with an `AggregateError` if all inputs reject.

``` javascript
const p1 = Promise.resolve("A");
const p2 = Promise.reject("B");
const p3 = Promise.resolve("C");

Promise.all([p1, p2, p3])
    .then(result => console.log(result))
    .catch(error => console.log(error));

Promise.allSettled([p1, p2, p3])
    .then(result => console.log(result));
```

**Key result:** `Promise.all()` enters its `catch` with `"B"`.
`Promise.allSettled()` returns three result objects: fulfilled with
`"A"`, rejected with `"B"`, and fulfilled with `"C"`.

## 20. `NaN`, `isNaN()`, and `Number.isNaN()`

-   `NaN` means "Not-a-Number" and represents an invalid numeric result.
-   The global `isNaN()` converts its argument to a number before
    checking.
-   `Number.isNaN()` returns `true` only when the value is actually the
    numeric value `NaN`; it does not coerce the argument.

``` javascript
console.log(typeof null);            // "object"
console.log(typeof undefined);       // "undefined"
console.log(typeof NaN);             // "number"

console.log(isNaN("hello"));         // true
console.log(Number.isNaN("hello"));  // false
console.log(Number.isNaN(NaN));      // true
```

`typeof null` returning `"object"` is a historical JavaScript behaviour.

## 21. Arrow functions vs regular functions

-   Arrow functions have shorter syntax and do not have their own
    `this`; they use `this` from the surrounding lexical scope.
-   Regular functions have their own `this`, determined by how they are
    called (with some special cases).
-   Arrow functions cannot be used as constructors with `new`.
-   Regular functions can be constructors when used appropriately and
    have their own `arguments` object. Arrow functions do not have their
    own `arguments`.

``` javascript
const user = {
    name: "Afkar",

    regular: function () {
        console.log(this.name);
    },

    arrow: () => {
        console.log(this.name);
    }
};

user.regular(); // Afkar
user.arrow();   // Uses the surrounding lexical `this`, not `user`
```

The exact value printed by the arrow function depends on the surrounding
execution context.

## 22. Hoisting and the Temporal Dead Zone

`var`, `let`, and `const` declarations are processed before their code
executes, but they behave differently when accessed before
initialization.

-   A `var` declaration is initialized to `undefined`.
-   `let` and `const` are in the Temporal Dead Zone from the start of
    their scope until the declaration is evaluated. Accessing them
    during this period throws a `ReferenceError`.

``` javascript
console.log(a); // undefined
console.log(b); // ReferenceError: Cannot access 'b' before initialization

var a = 10;
let b = 20;
```

Because the second log throws an error, the remaining statements in this
script do not execute.

## 23. `find()`, `findIndex()`, and `filter()`

-   `find()` returns the first element that satisfies the condition, or
    `undefined` if none matches.
-   `findIndex()` returns the index of the first matching element, or
    `-1` if none matches.
-   `filter()` returns a new array containing all matching elements.

``` javascript
const numbers = [10, 20, 30, 40, 50];

console.log(numbers.find(num => num > 25));      // 30
console.log(numbers.findIndex(num => num > 25)); // 2
console.log(numbers.filter(num => num > 25));    // [30, 40, 50]
```

## 24. `some()` vs `every()`

-   `some()` returns `true` if at least one element passes the
    condition.
-   `every()` returns `true` only if all elements pass the condition.

``` javascript
const numbers = [2, 4, 6, 8, 10];

console.log(numbers.some(num => num > 5));       // true
console.log(numbers.every(num => num > 5));      // false
console.log(numbers.some(num => num % 2 !== 0)); // false
console.log(numbers.every(num => num % 2 === 0));// true
```

## 25. Error handling

-   `try` contains code that may throw an error.
-   `catch` handles a thrown error or a rejected Promise when used with
    `await`.
-   `finally` runs after the `try`/`catch` flow, whether it succeeds or
    fails.

``` javascript
async function getData() {
    try {
        const result = await Promise.reject("Something went wrong");
        console.log(result);
    } catch (error) {
        console.log(error);
    } finally {
        console.log("Finished");
    }
}

getData();
```

**Output:**

``` text
Something went wrong
Finished
```

------------------------------------------------------------------------

## Final revision checklist

-   [ ] Explain each concept without reading the notes.
-   [ ] Predict the output of each code example.
-   [ ] Practise writing examples from memory.
-   [ ] Explain at least one real-world use case for each major concept.
-   [ ] Revisit the topics that are difficult and practise them again.

**Preparation track:** MERN Stack Developer -- JavaScript Interview
Questions.

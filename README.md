## Section A — Interview-Style Answers (As spoken in a real JS interview)


## A1 — What is the difference between var, let, and const?

"Great question. Let me break this down across 5 areas."

* Scope:
var is function-scoped — it lives inside the entire function. But let and const are block-scoped — they only exist inside the {} where they're declared.

```Js
function test() {
  if (true) {
    var x = 10;   // accessible outside if block
    let y = 20;   // only inside this block
  }
  console.log(x); // 10 
  console.log(y); // ReferenceError 
}```

* Hoisting:
All three are hoisted, but differently:
var → hoisted and set to undefined
let / const → hoisted but NOT initialized (TDZ kicks in)

```Js
console.log(a); // undefined (var)
console.log(b); // ReferenceError (let — TDZ)
var a = 5;
let b = 10;```


* Temporal Dead Zone (TDZ):
TDZ is the time between when let/const is hoisted and when it's actually declared. During this period, accessing it throws a ReferenceError. var has no TDZ.
* Interview trap: "Is let hoisted?" — Answer is YES, but due to TDZ it behaves like it's not. Many candidates say NO — that's wrong.


Re-declaration & Re-assignment:
* ```Js
var a = 1;  var a = 2;   //  allowed
let b = 1;  let b = 2;   //  SyntaxError
const c = 1; c = 2;   ```   //  TypeError

* Which to use in modern JS?
Always const by default. Use let only when the value will change. Never use var — it causes unpredictable bugs due to function scope and loose hoisting.


## A2 — What is the V8 Engine? What does single-threaded mean? 

* "V8 is Google's JavaScript engine — it's what runs JS in Chrome and Node.js."

* What V8 does:
It takes your JavaScript code and compiles it directly into machine code so the CPU can run it. Without V8, the browser wouldn't understand JS.

* JIT (Just-In-Time) Compilation:
V8 doesn't just interpret JS line by line — it compiles it to fast machine code while the program is running. This makes JS much faster than traditional interpreted languages.

* Single-Threaded means:
JS has only one call stack — it can execute only one task at a time. There is no parallel execution in JS itself.

* Code
Call Stack — only ONE task runs at a time

* Then how does async work? (setTimeout, fetch)
JS uses the browser's Web APIs to handle async tasks outside the main thread:

* Code

```JS Code → Call Stack → Web API (timer/fetch runs here)
                            ↓
                     Callback Queue
                            ↓
                       Event Loop → pushes back to Call Stack when free```


## A3 — Explain the 8 Data Types. What is type coercion?

"JavaScript has 8 data types — 7 primitives and 1 non-primitive."

* The 7 Primitives:
 *```Js
String    → "hello"
Number    → 42, 3.14
Boolean   → true / false
undefined → variable declared but not assigned
null      → intentional empty value
BigInt    → 9007199254740991n
Symbol    → Symbol("id")```

* The 1 Non-Primitive:

```Js
Object → {}, [], function(){} — all are objects```

* The typeof null === 'object' bug:
*```Js
typeof null // "object" ← THIS IS A BUG```

This bug exists since JS was created in 1995. It was never fixed to maintain backward compatibility. null is NOT an object — it's a primitive that intentionally means "no value."


* Implicit Coercion — JS silently converts types:
```Js
"5" + 1    // "51"  → number became string (+ triggers concat)
"5" - 1    // 4     → string became number (- is always numeric)
true + 1   // 2     → boolean became number```


* Explicit Coercion — you convert manually:
```Js
Number("42")    // 42
String(100)     // "100"
Boolean(0)      // false
Boolean("")     // false
Boolean("hi")   // true```

* == vs === — why == is dangerous:
*```Js 
"5" == 5    // true   (coerces before comparing — dangerous)
"5" === 5   // false  (strict — checks type AND value)
null == undefined  // true  (== is loose)
null === undefined // false (=== is strict) ```

Always use === in real projects. == hides bugs. 


## A4 — Primitive vs Non-Primitive. How stored in memory?

"This is about how JavaScript stores data — Stack vs Heap."

* Primitives → stored on the Stack:
Stack memory is small, fast, and stores fixed-size values directly.

*``` Js
let a = 10;
let b = a;  // COPY of value is made
b = 99;
console.log(a); // 10 — a is unchanged ```

When you copy a primitive, you get a completely independent copy.

*  Non-Primitives → stored on the Heap: 
Heap memory stores large/dynamic data. The variable only holds a reference (memory address) to the actual data.

*```Js

let obj1 = { name: "Ali" };
let obj2 = obj1;  // SAME reference, not a copy
obj2.name = "Sara";
console.log(obj1.name); // "Sara" ← original changed! ```

* Code example — mutation through reference:

* ```Javascript

let arr1 = [1, 2, 3];
let arr2 = arr1;      // both point to SAME array in heap
arr2.push(4);
console.log(arr1);    // [1, 2, 3, 4] ← arr1 also changed!```

Arrays ARE objects in JS — non-primitive, stored in heap, always copied by reference. This is a very common interview trap.


## A5 — Pass by Value vs Pass by Reference. Is JS truly pass by reference?

"This is one of the most misunderstood topics in JS interviews."

* Primitive → passed by value:

*```Js
function change(x) {
  x = 100; // only changes local copy
}
let num = 5;
change(num);
console.log(num); // 5 — original unchanged ```

* Object → what happens:

* ```Js
function changeName(obj) {
  obj.name = "Changed"; // mutates the original object
}
let person = { name: "Ali" };
changeName(person);
console.log(person.name); // "Changed" ```

* The key nuance — JS passes reference BY VALUE:
JS does NOT truly pass by reference. It passes a copy of the memory address. That's why:

* Reassigning obj inside function — does NOT affect original:

* ```Js
function replace(obj) {
  obj = { name: "New" }; // new address assigned locally only
}
let p = { name: "Ali" };
replace(p);
console.log(p.name); // "Ali" — unchanged ```

* Mutating obj.property — DOES affect original:
* ``` Js
function mutate(obj) {
  obj.name = "Mutated"; // follows the address → changes real object
}
let p = { name: "Ali" };
mutate(p);
console.log(p.name); // "Mutated" ```

The precise interview answer: "JS passes the reference address by value" — not truly pass-by-reference. 


## A6 — What is a Function? Declaration, Hoisting, Parameters, Return

"A function is a reusable block of code that performs a specific task."

* What problem does it solve?
Without functions, you'd repeat the same code everywhere. Functions let you write logic once and reuse it anywhere — cleaner, maintainable code.

* Correct syntax of a function declaration:

* ```Js
function functionName(parameter1, parameter2) {
  // code block
  return result;
}```

* Is a function declaration hoisted?
YES — fully hoisted. You can call it BEFORE it's defined:
*``` Js
sayHello(); //  works — hoisted!

function sayHello() {
  console.log("Hello!");
}```


Note: Function expressions are NOT hoisted the same way.

* Parameter vs Argument:
* ```Js
function greet(name) {  // 'name' is the PARAMETER
  return "Hello " + name;
}
greet("Ali");  // "Ali" is the ARGUMENT```

- Parameter = placeholder in the definition
- Argument = actual value passed when calling

* What if no return statement?

* ```Js
function noReturn() {
  let x = 5; // does something but no return
}
console.log(noReturn()); ```// undefined ← JS returns undefined automatically

* Real-world example — validate user's age:
*```Js
function validateAge(age) {
  if (age >= 18) {
    return "Access granted ";
  } else {
    return "Access denied  — must be 18+";
  }
}```

console.log(validateAge(20)); // "Access granted "
console.log(validateAge(15)); // "Access denied  — must be 18+"

Functions are also objects in JS. typeof function(){} === "function" but function instanceof Object === true. They have .name and .length properties.

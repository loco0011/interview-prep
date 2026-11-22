---
id: javascript
title: JavaScript Core
short: JavaScript
color: #c9970a
blurb: The fundamentals asked in every frontend and Node round: closures, this, prototypes, hoisting, the event loop, promises and the classic output and polyfill questions.
---

## Cheatsheet
- `var` is function-scoped and hoisted as `undefined`; `let`/`const` are block-scoped and in the **temporal dead zone** until declared.
- A **closure** is a function that remembers variables from the scope where it was created.
- `this` depends on **how a function is called**; arrow functions take `this` from the surrounding scope.
- Microtasks (**Promises**) run before macrotasks (**setTimeout**).
- `==` coerces types, `===` doesn't. `null == undefined` is true; `NaN !== NaN`.
- Objects and arrays are copied **by reference**; spread is a **shallow** copy; use `structuredClone` for deep copies.
- Debounce = wait until calls stop; throttle = at most once per interval.
- `call(this, a, b)`, `apply(this, [a, b])` run now; `bind(this)` returns a new function.

## Scope & Closures

### `var` vs `let` vs `const`; what is hoisting? {basic, hot}
| | Scope | Hoisted | Re-assign | Re-declare |
|---|---|---|---|---|
| `var` | Function | Yes, as `undefined` | Yes | Yes |
| `let` | Block | Yes, but in **TDZ** | Yes | No |
| `const` | Block | Yes, but in **TDZ** | No | No |

**Hoisting**: declarations are moved to the top of their scope during compilation. Function declarations are hoisted **with their body**; function expressions are not.

> [!warn] `const` stops re-assignment, not mutation: `const arr = []; arr.push(1)` works.

### What is a closure? Give a practical use. {basic, hot}
A closure is a function **bundled with references to its outer variables**, even after the outer function has returned.

```js
function createCounter() {
  let count = 0;                 // private
  return { inc: () => ++count, get: () => count };
}
const c = createCounter();
c.inc(); c.get(); // 1
```

Uses: data privacy, function factories, memoization, debounce/throttle, event handlers, React hooks.

### Classic: `var` in a loop with `setTimeout` {mid, hot}
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 0 1 2
```
`var` has one shared `i` for the whole function; by the time the callbacks run, `i` is 3. `let` creates a **new binding per iteration**, so each closure captures its own value.

## this, Prototypes & Classes

### How does `this` work? {mid, hot}
Decided by the **call site**:
1. `new Fn()` → the new object.
2. `fn.call(obj)` / `apply` / `bind` → `obj`.
3. `obj.fn()` → `obj`.
4. Plain `fn()` → `undefined` in strict mode (global object otherwise).
5. **Arrow functions** have no own `this`; they use the enclosing scope's `this`.

```js
const user = {
  name: 'Asha',
  regular() { return this.name; },
  arrow: () => this?.name,
};
user.regular(); // 'Asha'
user.arrow();   // undefined, `this` is from module scope
```

### `call` vs `apply` vs `bind` {basic, hot}
- `fn.call(ctx, a, b)`: call now, args one by one.
- `fn.apply(ctx, [a, b])`: call now, args as an array.
- `fn.bind(ctx, a)`: returns a **new function** with `this` fixed (and optional preset args).

### Explain prototypal inheritance. {mid}
Every object has a hidden link `[[Prototype]]` to another object. Property lookup walks this **prototype chain** until it finds the property or reaches `null`. `class` syntax is sugar over prototypes.

```js
const animal = { speak() { return `${this.name} makes a sound`; } };
const dog = Object.create(animal);
dog.name = 'Rex';
dog.speak(); // found on the prototype
```

## Async JavaScript

### Explain the browser event loop: microtasks vs macrotasks. {mid, hot}
JS runs on one call stack. When the stack is empty:
1. Run **all microtasks** (Promise callbacks, `queueMicrotask`, MutationObserver).
2. Render if needed.
3. Take **one macrotask** (setTimeout, setInterval, I/O, UI events), then back to step 1.

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
(async () => { console.log('D'); await null; console.log('E'); })();
console.log('F');
// A D F C E B
```

> [!tip] Code after `await` runs as a **microtask**. Code before the first `await` runs synchronously.

### Implement `Promise.all` (polyfill). {senior, hot}
```js
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let done = 0;
    if (promises.length === 0) return resolve([]);
    promises.forEach((p, i) => {
      Promise.resolve(p).then((value) => {
        results[i] = value;            // keep order
        if (++done === promises.length) resolve(results);
      }, reject);                      // fail fast
    });
  });
}
```

### Implement debounce and throttle. {mid, hot}
- **Debounce**: run only after calls **stop** for `delay` ms (search box, resize end).
- **Throttle**: run **at most once** per `interval` (scroll, mousemove, button spam).

```js
function debounce(fn, delay = 300) {
  let t;
  return function (...args) {
    clearTimeout(t);
    t = setTimeout(() => fn.apply(this, args), delay);
  };
}

function throttle(fn, interval = 200) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) { last = now; fn.apply(this, args); }
  };
}
```

## Objects & Data

### Shallow copy vs deep copy {mid, hot}
- **Shallow** (`{...obj}`, `Object.assign`, `arr.slice()`): copies top-level only; nested objects are **shared**.
- **Deep**: `structuredClone(obj)` (modern, handles Dates, Maps, cycles). `JSON.parse(JSON.stringify(obj))` loses Dates, functions, `undefined` and fails on cycles.

```js
const a = { user: { name: 'A' } };
const b = { ...a };
b.user.name = 'B';
a.user.name; // 'B', shared nested object
```

### `map` vs `forEach` vs `filter` vs `reduce` {basic}
- `forEach`: loop for side effects, returns `undefined`.
- `map`: returns a **new array** of the same length with transformed items.
- `filter`: returns a new array of items that pass a test.
- `reduce`: folds the array into **one value** (sum, object grouping).

```js
const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
const byStatus = orders.reduce((acc, o) => ((acc[o.status] ??= []).push(o), acc), {});
```

### `==` vs `===`, `null` vs `undefined`, `??` vs `||` {basic, hot}
- `===` compares without coercion. Use it.
- `undefined`: declared but not assigned / missing property. `null`: intentionally empty.
- `a || b` falls back on **any falsy** value (`0`, `''`, `false`). `a ?? b` falls back only on `null`/`undefined`.

```js
const qty = 0;
qty || 1; // 1, probably a bug
qty ?? 1; // 0
```

### What are `Map`, `Set`, `WeakMap`? {mid}
- `Map`: key-value with **any key type**, keeps insertion order, has `size`. Better than objects for frequent add/remove.
- `Set`: unique values. `[...new Set(arr)]` removes duplicates.
- `WeakMap`: keys must be objects and are **weakly held**, so they can be garbage collected. Good for caching data tied to DOM nodes or objects without leaks.

### Event delegation and bubbling {mid}
Events **bubble** from the target up to its ancestors. **Event delegation** attaches one listener on a parent and checks `event.target`, instead of one listener per child. It works for elements added later and uses less memory.

```js
list.addEventListener('click', (e) => {
  const item = e.target.closest('li[data-id]');
  if (item) remove(item.dataset.id);
});
```


## Practical Coding

### Separate and sort numbers and strings in a mixed array {basic, hot}
Given `[10, "pear", 2, "apple", "10"]`, return `{ numbers: [2, 10], strings: ["10", "apple", "pear"] }`. Sort finite numbers numerically and strings lexicographically by JavaScript's default code-unit order. Keep duplicates and numeric strings. Ignore values that are neither numbers nor strings. Assume all number inputs are finite.

**Brute force — filter twice and selection-sort each group.** O(n²) time, O(n) space for the result.

```js
function separateWithSelection(values) {
  const numbers = values.filter(value => typeof value === "number");
  const strings = values.filter(value => typeof value === "string");

  for (const group of [numbers, strings]) {
    for (let i = 0; i < group.length - 1; i++) {
      let min = i;
      for (let j = i + 1; j < group.length; j++) {
        if (group[j] < group[min]) min = j;
      }
      [group[i], group[min]] = [group[min], group[i]];
    }
  }
  return { numbers, strings };
}
```

**Optimized — partition in one pass and use built-in sorting.** Partitioning takes O(n) time. Sorting dominates and its exact complexity depends on the JavaScript engine.

```js
function separateAndSort(values) {
  const numbers = [];
  const strings = [];

  for (const value of values) {
    if (typeof value === "number") numbers.push(value);
    else if (typeof value === "string") strings.push(value);
  }

  numbers.sort((a, b) => a - b);
  strings.sort();
  return { numbers, strings };
}
```

**Without methods — partition by index and insertion-sort.** O(n²) worst-case time. The sort uses O(1) extra space beyond the output arrays.

```js
function separateManually(values) {
  const numbers = [];
  const strings = [];

  for (let i = 0; i < values.length; i++) {
    const value = values[i];
    if (typeof value === "number") numbers[numbers.length] = value;
    else if (typeof value === "string") strings[strings.length] = value;
  }

  function insertionSort(group) {
    for (let i = 1; i < group.length; i++) {
      const value = group[i];
      let j = i - 1;
      while (j >= 0 && group[j] > value) {
        group[j + 1] = group[j];
        j--;
      }
      group[j + 1] = value;
    }
  }

  insertionSort(numbers);
  insertionSort(strings);
  return { numbers, strings };
}
```

### Reverse a string without built-in methods or a temporary swap variable {basic, hot}
Given `"hello"`, return `"olleh"`. These versions assume ASCII. JavaScript strings are immutable, so each version builds a new string.

**Brute force — prepend one character at a time.** Performs n concatenations. Repeated copying can cost O(n²) time.

```js
function reverseByPrepending(text) {
  let result = "";
  for (let i = 0; i < text.length; i++) {
    result = text[i] + result;
  }
  return result;
}
```

**Optimized — fill an output buffer from right to left and join once.** O(n) time and O(n) auxiliary space.

```js
function reverseWithBuffer(text) {
  const characters = [];
  for (let i = text.length - 1; i >= 0; i--) {
    characters.push(text[i]);
  }
  return characters.join("");
}
```

**Without methods or a third variable — use the input and accumulator only.** Swap mirrored positions in a mutable character array via destructuring if the interviewer instead gives you an array. Here, the two bindings are `text` and `result`, and the output length is the index counter. There are n concatenations, with the same copying caveat as the brute-force version.

```js
function reverseWithTwoVariables(text) {
  let result = "";
  while (result.length < text.length) {
    result += text[text.length - 1 - result.length];
  }
  return result;
}
```

### Reverse each word in a string while preserving whitespace {basic, hot}
Given `"hi  there"`, return `"ih  ereht"`. A word is a run of non-whitespace ASCII characters. Punctuation within a word reverses along with its letters.

**Brute force — split into tokens and prepend each word's characters.** There are n character visits, but prepending may copy a growing word repeatedly.

```js
function reverseWordsByToken(text) {
  const tokens = text.split(/(\s+)/);
  return tokens.map(token => {
    if (/^\s+$/.test(token)) return token;
    let reversed = "";
    for (let i = 0; i < token.length; i++) {
      reversed = token[i] + reversed;
    }
    return reversed;
  }).join("");
}
```

**Optimized — reverse word runs in a single character buffer.** O(n) time and O(n) auxiliary space.

```js
function reverseWordsWithBuffer(text) {
  const characters = text.split("");
  let start = 0;

  for (let end = 0; end <= characters.length; end++) {
    if (end < characters.length && !/\s/.test(characters[end])) continue;
    let left = start;
    let right = end - 1;
    while (left < right) {
      [characters[left], characters[right]] = [characters[right], characters[left]];
      left++;
      right--;
    }
    start = end + 1;
  }
  return characters.join("");
}
```

**Without methods — scan word boundaries and copy each word backward.** The loop visits each character a constant number of times. Output concatenation may copy strings.

```js
function reverseWordsManually(text) {
  function isWhitespace(char) {
    return char === " " || char === "\t" || char === "\n" ||
      char === "\r" || char === "\f" || char === "\v";
  }

  let result = "";
  let start = 0;
  for (let end = 0; end <= text.length; end++) {
    if (end < text.length && !isWhitespace(text[end])) continue;

    for (let i = end - 1; i >= start; i--) {
      result += text[i];
    }
    if (end < text.length) result += text[end];
    start = end + 1;
  }
  return result;
}
```

### Compare two arrays for equality {basic, hot}
Given dense arrays of strings and finite numbers, return true when they have the same length and values in the same order. For example, `[1, "2", 1]` equals `[1, "2", 1]`, while `[1, 2]` differs from `[2, 1]`. Ask whether order matters before choosing a solution.

**Straightforward baseline — serialize and compare.** Time and space scale with the serialized size. These input restrictions make serialization safe for the requested comparison.

```js
function arraysEqualSerialized(a, b) {
  return JSON.stringify(a) === JSON.stringify(b);
}
```

**Optimized — compare length and stop at the first mismatch.** O(n) worst-case time and O(1) extra space.

```js
function arraysEqualEvery(a, b) {
  return a.length === b.length && a.every((value, i) => value === b[i]);
}
```

**Without methods — perform the early-exit comparison by index.** O(n) worst-case time and O(1) extra space.

```js
function arraysEqualManually(a, b) {
  if (a.length !== b.length) return false;
  for (let i = 0; i < a.length; i++) {
    if (a[i] !== b[i]) return false;
  }
  return true;
}
```

### Find repeated words and their counts {basic, hot}
Given `"JS php JS sql php JS"`, return `[["JS", 3], ["php", 2]]`. Words are case-sensitive, runs of non-whitespace ASCII characters. Return repeats in first-appearance order.

**Brute force — rescan the tokens for each distinct word.** O(w²) token comparisons in the worst case for w words.

```js
function repeatedWordsBrute(text) {
  const words = text.match(/\S+/g) ?? [];
  const result = [];

  for (let i = 0; i < words.length; i++) {
    const word = words[i];
    if (words.indexOf(word) !== i) continue;
    const count = words.filter(value => value === word).length;
    if (count > 1) result.push([word, count]);
  }
  return result;
}
```

**Optimized — count with a Map in first-appearance order.** Expected linear time in the input size with typical hash-map lookup, plus space for the tokens and distinct words.

```js
function repeatedWordsMap(text) {
  const counts = new Map();
  for (const word of text.match(/\S+/g) ?? []) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return [...counts].filter(([, count]) => count > 1);
}
```

**Without methods — tokenize by indexing and count in a dictionary.** Uses a null-prototype object so even words such as `__proto__` are valid keys. A separate list preserves first appearance for numeric words such as `"20"` and `"10"`.

```js
function repeatedWordsManually(text) {
  const counts = { __proto__: null };
  const order = [];
  const result = [];
  let word = "";

  for (let i = 0; i <= text.length; i++) {
    const char = text[i];
    const boundary = i === text.length || char === " " || char === "\t" ||
      char === "\n" || char === "\r" || char === "\f" || char === "\v";

    if (!boundary) {
      word += char;
    } else if (word !== "") {
      if (counts[word] === undefined) order[order.length] = word;
      counts[word] = (counts[word] ?? 0) + 1;
      word = "";
    }
  }

  for (let i = 0; i < order.length; i++) {
    const value = order[i];
    if (counts[value] > 1) result[result.length] = [value, counts[value]];
  }
  return result;
}
```

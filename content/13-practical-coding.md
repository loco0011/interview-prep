---
id: practical-coding
title: Practical Coding
short: Practical Coding
color: #087f73
blurb: The programs interviewers actually ask: JS arrays and strings, pattern printing, SQL salary and join queries, and Node.js output-order puzzles.
---

## JavaScript

### Find the repeated numbers in an array and how many times each occurs {basic, hot, id=jsrep1}
Count every number in one pass with a `Map`, then keep only the entries whose count is more than 1. A `Map` keeps first-seen order. A plain object sorts integer keys in ascending order, so it loses the original order.

> [!remember] **Pattern: hash map counting.** A tally sheet: one tick per number, then read out every number with two or more ticks.

> [!real] Duplicate order IDs, repeated failed-login IPs and "top errors" reports all rely on this counting pattern.

#### Practice task
For `[4, 1, 2, 4, 3, 1, 4]`, print each repeated number with its count, e.g. `4 occurs 3 times`.

> [!check] `4 occurs 3 times`, then `1 occurs 2 times`. 2 and 3 appear once, so they are not printed.

> [!worked]
> **Built-in way: count with a Map.** O(n) time, O(k) space for k distinct numbers.
>
> ```js
> function countRepeats(nums) {
>   const counts = new Map();
>   for (const n of nums) counts.set(n, (counts.get(n) || 0) + 1);
>
>   for (const [n, count] of counts) {
>     if (count > 1) console.log(`${n} occurs ${count} times`);
>   }
> }
>
> countRepeats([4, 1, 2, 4, 3, 1, 4]);
> ```
>
> **One-liner with reduce:** handy, but if you use an object the keys come back sorted (`{ 1: 2, 4: 3 }`), not in first-seen order.
>
> ```js
> const counts = [4, 1, 2, 4, 3, 1, 4].reduce((acc, n) => {
>   acc[n] = (acc[n] || 0) + 1;
>   return acc;
> }, {});
> // { '1': 2, '2': 1, '3': 1, '4': 3 }
> ```
>
> **Without built-ins: nested loops plus a "visited" list.** O(n²) time. Interviewers often ask for this version.
>
> ```js
> function countRepeatsManually(nums) {
>   const visited = [];
>   for (let i = 0; i < nums.length; i++) {
>     let done = false;
>     for (let k = 0; k < visited.length; k++) {
>       if (visited[k] === nums[i]) { done = true; break; }
>     }
>     if (done) continue;
>     visited[visited.length] = nums[i];
>
>     let count = 0;
>     for (let j = i; j < nums.length; j++) {
>       if (nums[j] === nums[i]) count++;
>     }
>     if (count > 1) console.log(nums[i] + " occurs " + count + " times");
>   }
> }
> ```

### Print only the repeated (duplicate) numbers, each once {basic, hot, id=jsdup1}
Track numbers you have `seen`. When a number shows up again, add it to a `duplicates` set. Use a Set so a number appearing three times is still printed once.

> [!remember] **Pattern: seen set.** A bouncer with a guest list: anyone who tries to enter twice goes on the "repeat" list, once.

#### Practice task
For `[5, 3, 5, 1, 3, 5, 9]`, print the duplicates. Then print the unique values (remove duplicates), and then the values that appear exactly once.

> [!check] Duplicates: `[5, 3]`. Remove duplicates: `[5, 3, 1, 9]`. Appear exactly once: `[1, 9]`.

> [!worked]
> **Optimized: two Sets.** O(n) time.
>
> ```js
> function printDuplicates(nums) {
>   const seen = new Set();
>   const duplicates = new Set();
>   for (const n of nums) {
>     if (seen.has(n)) duplicates.add(n);
>     else seen.add(n);
>   }
>   console.log([...duplicates]);
> }
>
> printDuplicates([5, 3, 5, 1, 3, 5, 9]); // [5, 3]
> ```
>
> **Short version with filter + indexOf.** O(n²). `indexOf(n) !== i` means "I have seen this before". The Set removes repeated output.
>
> ```js
> const nums = [5, 3, 5, 1, 3, 5, 9];
> const duplicates = [...new Set(nums.filter((n, i) => nums.indexOf(n) !== i))];
> const unique = [...new Set(nums)];                                          // remove duplicates
> const onlyOnce = nums.filter(n => nums.indexOf(n) === nums.lastIndexOf(n)); // [1, 9]
> ```
>
> **Without built-ins: nested loops.** O(n²).
>
> ```js
> function printDuplicatesManually(nums) {
>   const result = [];
>   for (let i = 0; i < nums.length; i++) {
>     let repeatedLater = false;
>     for (let j = i + 1; j < nums.length; j++) {
>       if (nums[j] === nums[i]) { repeatedLater = true; break; }
>     }
>     let alreadyAdded = false;
>     for (let k = 0; k < result.length; k++) {
>       if (result[k] === nums[i]) { alreadyAdded = true; break; }
>     }
>     if (repeatedLater && !alreadyAdded) result[result.length] = nums[i];
>   }
>   console.log(result);
> }
> ```

### Find a word in a sentence: does it exist, where, and how many times? {basic, hot, id=jsword}
`includes` and `indexOf` match **substrings**, so searching for "cat" also matches "category". For a whole word, split the sentence into words and compare them, or use a regex with `\b` word boundaries. Lowercase both sides if the match should ignore case.

> [!remember] **Pattern: substring vs whole word.** Searching for "art" inside "start" finds a match, but "start" is not the word "art". Say this trap out loud in the interview.

#### Practice task
In `"The cat sat on the mat. Then the cat slept."`, find whether "cat" exists, its first index, and how many times "the" appears as a whole word, ignoring case.

> [!check] "cat" exists, first index 4. "the" appears **3** times (The, the, the). "Then" must not count.

> [!worked]
> **Exists and position: built-ins.**
>
> ```js
> const sentence = "The cat sat on the mat. Then the cat slept.";
> sentence.includes("cat");   // true
> sentence.indexOf("cat");    // 4
> sentence.indexOf("dog");    // -1 (not found)
> ```
>
> **Count whole words: match words, then compare.** O(n). Punctuation is excluded because only letters, digits and apostrophes are matched.
>
> ```js
> function countWord(sentence, word) {
>   const words = sentence.toLowerCase().match(/[a-z0-9']+/g) || [];
>   let count = 0;
>   for (const w of words) if (w === word.toLowerCase()) count++;
>   return count;
> }
>
> countWord(sentence, "the"); // 3
> ```
>
> **Regex with word boundaries.** `g` finds every match and `i` ignores case.
>
> ```js
> const count = (sentence.match(/\bthe\b/gi) || []).length; // 3
> ```
>
> **Without built-ins: scan and compare characters.** A match counts only when the characters before and after it are not letters or digits.
>
> ```js
> function countWordManually(sentence, word) {
>   const isWordChar = c =>
>     (c >= "a" && c <= "z") || (c >= "A" && c <= "Z") || (c >= "0" && c <= "9");
>   const lower = c =>
>     c >= "A" && c <= "Z" ? String.fromCharCode(c.charCodeAt(0) + 32) : c;
>
>   let count = 0;
>   for (let i = 0; i + word.length <= sentence.length; i++) {
>     if (i > 0 && isWordChar(sentence[i - 1])) continue; // inside another word
>     let j = 0;
>     while (j < word.length && lower(sentence[i + j]) === lower(word[j])) j++;
>     const after = sentence[i + j];
>     if (j === word.length && !(after && isWordChar(after))) count++;
>   }
>   return count;
> }
> ```

### Reverse a string {basic, hot, id=15kecr}
The quick answer is `str.split("").reverse().join("")`. Interviewers then usually say "now without built-ins": loop from the last index to the first and build a new string. Strings are immutable, so you always create a new one.

> [!remember] **Pattern: walk backwards.** Read a word in a mirror: start at the last letter and write each one down.

#### Practice task
Reverse `"hello"` both ways, then check whether `"madam"` is a palindrome.

> [!check] `"olleh"`. `"madam"` reversed is `"madam"`, so it is a palindrome.

> [!worked]
> **Built-in way.** Use `[...str]` instead of `split("")` if the text may contain emoji, because `split("")` breaks them into broken halves.
>
> ```js
> const reverse = str => str.split("").reverse().join("");
> const reverseUnicode = str => [...str].reverse().join("");
>
> reverse("hello");                       // "olleh"
> const isPalindrome = s => s === reverse(s);
> isPalindrome("madam");                  // true
> ```
>
> **Without built-ins: loop backwards.** O(n).
>
> ```js
> function reverseManually(str) {
>   let result = "";
>   for (let i = str.length - 1; i >= 0; i--) {
>     result += str[i];
>   }
>   return result;
> }
> ```
>
> **Recursion (sometimes asked):** reverse the rest, then add the first character at the end.
>
> ```js
> function reverseRecursive(str) {
>   if (str === "") return "";
>   return reverseRecursive(str.slice(1)) + str[0];
> }
> ```

### Reverse each word of a string (and reverse the word order) {basic, hot, id=jvz8dk}
Split on spaces, reverse the letters of each word, and join with spaces. A second common variant keeps each word but reverses their **order**. Ask which one the interviewer wants.

> [!remember] **Pattern: split, transform, join.** A train: "reverse each word" flips every carriage, while "reverse the order" swaps the carriages around.

#### Practice task
For `"Hello World From JS"`, produce both versions.

> [!check] Each word reversed: `"olleH dlroW morF SJ"`. Word order reversed: `"JS From World Hello"`.

> [!worked]
> **Built-in way.**
>
> ```js
> const str = "Hello World From JS";
>
> const eachWordReversed = str
>   .split(" ")
>   .map(word => word.split("").reverse().join(""))
>   .join(" ");                                   // "olleH dlroW morF SJ"
>
> const wordOrderReversed = str.split(" ").reverse().join(" "); // "JS From World Hello"
> ```
>
> **Without built-ins: build each word, then flush it reversed at each space.**
>
> ```js
> function reverseEachWord(str) {
>   let result = "";
>   let word = "";
>   for (let i = 0; i <= str.length; i++) {
>     if (i === str.length || str[i] === " ") {
>       for (let j = word.length - 1; j >= 0; j--) result += word[j];
>       if (i < str.length) result += " ";
>       word = "";
>     } else {
>       word += str[i];
>     }
>   }
>   return result;
> }
> ```
>
> **Without built-ins: reverse the word order.** Walk from the end and collect each word as you hit a space.
>
> ```js
> function reverseWordOrder(str) {
>   let result = "";
>   let end = str.length;
>   for (let i = str.length - 1; i >= -1; i--) {
>     if (i === -1 || str[i] === " ") {
>       for (let j = i + 1; j < end; j++) result += str[j];
>       if (i > 0) result += " ";
>       end = i;
>     }
>   }
>   return result;
> }
> ```

### Given a mixed array, separate the numbers and strings and sort each {basic, hot, id=17nwt3}
Partition first, then sort each group. Numbers need a comparator `(a, b) => a - b` because the default `sort()` compares as text, which puts 10 before 2. Strings can use the default sort, or `localeCompare` for proper alphabetical order.

> [!remember] **Pattern: partition, then sort.** Sort laundry by first splitting whites from colours, then folding each pile. Never sort one mixed pile.

#### Practice task
Separate and sort `[5, "banana", 2, "apple", 10, "cherry", 1]`.

> [!check] Numbers `[1, 2, 5, 10]`, strings `["apple", "banana", "cherry"]`. With a plain `sort()` the numbers would come out as `[1, 10, 2, 5]`.

> [!worked]
> **Built-in way: filter and sort.**
>
> ```js
> const mixed = [5, "banana", 2, "apple", 10, "cherry", 1];
>
> const numbers = mixed.filter(v => typeof v === "number").sort((a, b) => a - b);
> const strings = mixed.filter(v => typeof v === "string").sort();
>
> console.log(numbers); // [1, 2, 5, 10]
> console.log(strings); // ["apple", "banana", "cherry"]
> ```
>
> **One pass, then sort.** Visits the array once instead of twice.
>
> ```js
> function separateAndSort(values) {
>   const numbers = [];
>   const strings = [];
>   for (const v of values) {
>     if (typeof v === "number") numbers.push(v);
>     else if (typeof v === "string") strings.push(v);
>   }
>   numbers.sort((a, b) => a - b);
>   strings.sort((a, b) => a.localeCompare(b));
>   return { numbers, strings };
> }
> ```
>
> **Without built-ins: partition by index, then bubble sort each group.** O(n²).
>
> ```js
> function separateManually(values) {
>   const numbers = [];
>   const strings = [];
>   for (let i = 0; i < values.length; i++) {
>     if (typeof values[i] === "number") numbers[numbers.length] = values[i];
>     else if (typeof values[i] === "string") strings[strings.length] = values[i];
>   }
>
>   function bubbleSort(arr) {
>     for (let i = 0; i < arr.length - 1; i++) {
>       for (let j = 0; j < arr.length - 1 - i; j++) {
>         if (arr[j] > arr[j + 1]) [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
>       }
>     }
>     return arr;
>   }
>
>   return { numbers: bubbleSort(numbers), strings: bubbleSort(strings) };
> }
> ```

### Sort an array in ascending and descending order, with and without `sort()` {basic, hot, id=jssort}
`arr.sort()` converts values to strings, so `[5, 1, 10, 3, 25].sort()` gives `[1, 10, 25, 3, 5]`. Pass `(a, b) => a - b` for ascending and `(a, b) => b - a` for descending. `sort()` **mutates** the array, so copy it first (`[...arr]` or `arr.toSorted()`) when the original must stay unchanged.

> [!remember] **Comparator rule:** return a negative number to put `a` first. `a - b` is small to big; `b - a` is big to small.

#### Practice task
Sort `[5, 1, 10, 3, 25]` ascending and descending, first with `sort()` and then with bubble sort.

> [!check] Ascending `[1, 3, 5, 10, 25]`, descending `[25, 10, 5, 3, 1]`.

> [!worked]
> **Built-in way.**
>
> ```js
> const arr = [5, 1, 10, 3, 25];
>
> [...arr].sort();                 // [1, 10, 25, 3, 5]  <- string order, the trap
> [...arr].sort((a, b) => a - b);  // [1, 3, 5, 10, 25]
> [...arr].sort((a, b) => b - a);  // [25, 10, 5, 3, 1]
>
> ["banana", "Apple", "cherry"].sort((a, b) => a.localeCompare(b)); // A to Z, ignoring case
> ```
>
> **Without built-ins: bubble sort.** Swap neighbours that are in the wrong order. After each pass the largest remaining value has "bubbled" to the end. Stop early if a pass makes no swaps.
>
> ```js
> function bubbleSort(arr, order = "asc") {
>   const a = [...arr];
>   for (let i = 0; i < a.length - 1; i++) {
>     let swapped = false;
>     for (let j = 0; j < a.length - 1 - i; j++) {
>       const outOfOrder = order === "asc" ? a[j] > a[j + 1] : a[j] < a[j + 1];
>       if (outOfOrder) {
>         const temp = a[j];
>         a[j] = a[j + 1];
>         a[j + 1] = temp;
>         swapped = true;
>       }
>     }
>     if (!swapped) break;
>   }
>   return a;
> }
>
> bubbleSort([5, 1, 10, 3, 25]);         // [1, 3, 5, 10, 25]
> bubbleSort([5, 1, 10, 3, 25], "desc"); // [25, 10, 5, 3, 1]
> ```
>
> **Selection sort (the other common answer):** find the smallest remaining value and swap it into place.
>
> ```js
> function selectionSort(arr) {
>   const a = [...arr];
>   for (let i = 0; i < a.length - 1; i++) {
>     let min = i;
>     for (let j = i + 1; j < a.length; j++) if (a[j] < a[min]) min = j;
>     [a[i], a[min]] = [a[min], a[i]];
>   }
>   return a;
> }
> ```

### Find the largest and second largest number in an array {basic, hot, id=jssec2}
Sorting works but costs O(n log n). The better answer keeps two variables, `first` and `second`, in a single pass. Skip values equal to `first` so duplicates of the maximum don't become the second largest.

> [!remember] **Pattern: track the top two.** A race with gold and silver podiums: a new fastest runner pushes the old gold down to silver.

#### Practice task
For `[10, 5, 20, 20, 8]`, find the largest and the second largest distinct value. What should happen for `[7, 7]`?

> [!check] Largest 20, second largest **10** (not 20). For `[7, 7]` there is no second largest, so return `null` (or -1, if that is the agreed contract).

> [!worked]
> **Built-in way: dedupe, sort descending, take index 1.**
>
> ```js
> const nums = [10, 5, 20, 20, 8];
> const sorted = [...new Set(nums)].sort((a, b) => b - a);
> const largest = sorted[0];         // 20
> const second = sorted[1] ?? null;  // 10
> ```
>
> **Optimized: single pass.** O(n) time, O(1) space.
>
> ```js
> function secondLargest(nums) {
>   let first = -Infinity;
>   let second = -Infinity;
>   for (const n of nums) {
>     if (n > first) {
>       second = first;
>       first = n;
>     } else if (n > second && n !== first) {
>       second = n;
>     }
>   }
>   return second === -Infinity ? null : second;
> }
>
> secondLargest([10, 5, 20, 20, 8]); // 10
> secondLargest([7, 7]);             // null
> ```

### Print the Fibonacci series, and check whether a number is prime {basic, hot, id=jsfibp}
Fibonacci: start with 0 and 1, and each next term is the sum of the previous two. Prime: a number above 1 is prime if no number from 2 up to its **square root** divides it. Checking only up to √n is the detail interviewers listen for.

> [!remember] **Fibonacci** = each step adds the last two steps. **Prime** = if n had a factor bigger than √n, its partner factor would be smaller than √n, so you'd already have found it.

#### Practice task
Print the first 8 Fibonacci terms. Check whether 29 and 21 are prime, and print all primes up to 20.

> [!check] Fibonacci: `0 1 1 2 3 5 8 13`. 29 is prime, 21 is not (3 × 7). Primes up to 20: `2 3 5 7 11 13 17 19`.

> [!worked]
> **Fibonacci with a loop.** O(n).
>
> ```js
> function fibonacci(n) {
>   const series = [];
>   let a = 0, b = 1;
>   for (let i = 0; i < n; i++) {
>     series.push(a);
>     [a, b] = [b, a + b];
>   }
>   return series;
> }
>
> console.log(fibonacci(8).join(" ")); // 0 1 1 2 3 5 8 13
> ```
>
> **Recursive nth term, often asked as a follow-up.** Plain recursion is O(2ⁿ). Memoization makes it O(n).
>
> ```js
> function fib(n, memo = {}) {
>   if (n < 2) return n;
>   if (memo[n]) return memo[n];
>   return (memo[n] = fib(n - 1, memo) + fib(n - 2, memo));
> }
> ```
>
> **Prime check up to √n.**
>
> ```js
> function isPrime(n) {
>   if (n < 2) return false;
>   for (let i = 2; i * i <= n; i++) {
>     if (n % i === 0) return false;
>   }
>   return true;
> }
>
> isPrime(29); // true
> isPrime(21); // false
>
> const primes = [];
> for (let n = 2; n <= 20; n++) if (isPrime(n)) primes.push(n);
> console.log(primes.join(" ")); // 2 3 5 7 11 13 17 19
> ```

### Check whether two arrays are equal {basic, id=1lb4r2}
`[1, 2] === [1, 2]` is `false`, because `===` compares references, not contents. Compare the lengths first, then compare item by item and stop at the first mismatch.

> [!remember] **Pattern: early exit.** Two shopping lists: if the lengths differ, stop. Otherwise check item by item and stop at the first difference.

#### Practice task
Compare `[1, "2"]` with `[1, 2]`, `[1, 1]` with `[1]`, and two empty arrays.

> [!check] false, false, true.

> [!worked]
> **Quick way: JSON.stringify.** Fine for simple values. Breaks on key order in objects, `undefined` and `NaN`.
>
> ```js
> const equal = (a, b) => JSON.stringify(a) === JSON.stringify(b);
> ```
>
> **Better: length plus every.** O(n), stops early.
>
> ```js
> const arraysEqual = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
> ```
>
> **Without built-ins.**
>
> ```js
> function arraysEqualManually(a, b) {
>   if (a.length !== b.length) return false;
>   for (let i = 0; i < a.length; i++) {
>     if (a[i] !== b[i]) return false;
>   }
>   return true;
> }
> ```

## Pattern Printing

Each example builds the full pattern as a string and prints it once. Returning a string also makes the function easy to test. Interviewers usually want **nested loops**: the outer loop handles rows and the inner loops handle spaces and stars.

### Print a right-angle star triangle and an inverted triangle {basic, hot, id=patrt1}
Row `i` (from 1 to n) has `i` stars. For the inverted triangle, run the rows from n down to 1.

> [!remember] **Row number = star count.** Row 1 has one star, row 4 has four.

#### Practice task
Print both triangles for n = 4.

> [!check] Right triangle, then inverted:
>
> ```text
> *
> **
> ***
> ****
>
> ****
> ***
> **
> *
> ```

> [!worked]
> **Nested loops.**
>
> ```js
> function rightTriangle(n) {
>   let out = "";
>   for (let i = 1; i <= n; i++) {
>     for (let j = 1; j <= i; j++) out += "*";
>     out += "\n";
>   }
>   return out;
> }
>
> function invertedTriangle(n) {
>   let out = "";
>   for (let i = n; i >= 1; i--) {
>     for (let j = 1; j <= i; j++) out += "*";
>     out += "\n";
>   }
>   return out;
> }
>
> console.log(rightTriangle(4));
> console.log(invertedTriangle(4));
> ```
>
> **Short version with repeat.**
>
> ```js
> for (let i = 1; i <= 4; i++) console.log("*".repeat(i));
> ```
>
> **Right-aligned variant:** add `n - i` spaces before the stars.
>
> ```js
> for (let i = 1; i <= 4; i++) console.log(" ".repeat(4 - i) + "*".repeat(i));
> //    *
> //   **
> //  ***
> // ****
> ```

### Print a star pyramid and a diamond {basic, hot, id=patpyr}
For a pyramid of height n, row `i` has `n - i` spaces and `2i - 1` stars. A diamond is the pyramid followed by the same rows in reverse, without repeating the middle row.

> [!remember] **Spaces shrink by 1, stars grow by 2.** Odd numbers 1, 3, 5, 7 keep the pyramid centred.

#### Practice task
Print a pyramid for n = 4, then a diamond for n = 3.

> [!check] Pyramid (n = 4), then diamond (n = 3):
>
> ```text
>    *
>   ***
>  *****
> *******
>
>   *
>  ***
> *****
>  ***
>   *
> ```

> [!worked]
> **Nested loops.**
>
> ```js
> function pyramidRow(n, i) {
>   let row = "";
>   for (let s = 1; s <= n - i; s++) row += " ";
>   for (let k = 1; k <= 2 * i - 1; k++) row += "*";
>   return row;
> }
>
> function pyramid(n) {
>   const rows = [];
>   for (let i = 1; i <= n; i++) rows.push(pyramidRow(n, i));
>   return rows.join("\n");
> }
>
> function diamond(n) {
>   const rows = [];
>   for (let i = 1; i <= n; i++) rows.push(pyramidRow(n, i));
>   for (let i = n - 1; i >= 1; i--) rows.push(pyramidRow(n, i));
>   return rows.join("\n");
> }
>
> console.log(pyramid(4));
> console.log(diamond(3));
> ```

### Print number patterns: counting triangle, repeated-number triangle and Floyd's triangle {basic, hot, id=patnum}
These are the same loops as the star triangle with different values printed. A counting triangle prints `j` (1 to i), a repeated triangle prints `i` (the row number), and Floyd's triangle prints one counter that keeps increasing across all rows.

> [!remember] Ask yourself: **what changes, the column (`j`), the row (`i`), or a running counter?**

#### Practice task
Print all three for n = 4, with numbers separated by spaces.

> [!check] Counting, repeated, and Floyd's triangle:
>
> ```text
> 1
> 1 2
> 1 2 3
> 1 2 3 4
>
> 1
> 2 2
> 3 3 3
> 4 4 4 4
>
> 1
> 2 3
> 4 5 6
> 7 8 9 10
> ```

> [!worked]
> **One function per pattern.**
>
> ```js
> function countingTriangle(n) {
>   const rows = [];
>   for (let i = 1; i <= n; i++) {
>     const row = [];
>     for (let j = 1; j <= i; j++) row.push(j);
>     rows.push(row.join(" "));
>   }
>   return rows.join("\n");
> }
>
> function repeatedTriangle(n) {
>   const rows = [];
>   for (let i = 1; i <= n; i++) {
>     const row = [];
>     for (let j = 1; j <= i; j++) row.push(i);
>     rows.push(row.join(" "));
>   }
>   return rows.join("\n");
> }
>
> function floydTriangle(n) {
>   const rows = [];
>   let counter = 1;
>   for (let i = 1; i <= n; i++) {
>     const row = [];
>     for (let j = 1; j <= i; j++) row.push(counter++);
>     rows.push(row.join(" "));
>   }
>   return rows.join("\n");
> }
> ```

## Node.js Output Order

Predict the output **before** opening the answer. Each snippet is a CommonJS file (`node file.js`). The rules:

1. Synchronous code runs first, top to bottom.
2. Then the `process.nextTick` queue.
3. Then the promise microtasks (`.then`, code after `await`).
4. Then the event loop phases: **timers** (`setTimeout`, `setInterval`), I/O callbacks, **check** (`setImmediate`).

After every single callback, Node empties the nextTick and promise queues again before moving on.

### What is the output order of sync code, nextTick, a promise, setTimeout and setImmediate? {basic, hot, id=nodeo1}

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
setImmediate(() => console.log("3"));
Promise.resolve().then(() => console.log("4"));
process.nextTick(() => console.log("5"));
console.log("6");
```

> [!remember] **Sync → nextTick → promises → timers → immediates.** Think of it as "now, right after now, soon, next loop".

#### Practice task
Write down the order, then explain why 2 and 3 may swap.

> [!check] `1 6 5 4`, then `2 3` **or** `3 2`. In the main module the order of setTimeout and setImmediate is not guaranteed: it depends on whether the timer's minimum 1 ms has passed when the event loop starts. Run it a few times and you will see both.

> [!worked]
> 1. `1` and `6` are synchronous.
> 2. `5`: the nextTick queue drains before the promise queue in CommonJS.
> 3. `4`: the promise microtask.
> 4. `2`: the timers phase runs it if the 1 ms has already passed when the loop starts.
> 5. `3`: the check phase. If the timer wasn't ready yet, `3` prints first and `2` waits for the next lap.
>
> The interview answer: **"1 6 5 4, and 2 and 3 can come in either order. Inside an I/O callback, setImmediate always wins."**
>
> > [!tip] In an **ES module** (`.mjs` or `"type": "module"`), `4` prints before `5`, because the module itself runs as a promise job and V8 finishes the promise queue first. Interviewers love this follow-up.

### Inside an I/O callback, does setTimeout or setImmediate run first? {mid, hot, id=nodeo2}

```js
const fs = require("fs");

fs.readFile(__filename, () => {
  setTimeout(() => console.log("timeout"), 0);
  setImmediate(() => console.log("immediate"));
  process.nextTick(() => console.log("nextTick"));
});
```

> [!remember] After I/O, the loop sits in the poll phase, and **check** (setImmediate) comes right after poll. Timers come only on the next lap.

#### Practice task
Predict the order. Is it guaranteed this time?

> [!check] `nextTick`, `immediate`, `timeout`, and **yes, this order is guaranteed.**

> [!worked]
> 1. The readFile callback runs in the poll phase.
> 2. `nextTick` runs as soon as that callback finishes.
> 3. The loop moves to the check phase, which prints `immediate`.
> 4. The next loop iteration reaches timers, which prints `timeout`.

### What does async/await print relative to other promises? {mid, hot, id=nodeo3}

```js
async function first() {
  console.log("a1");
  await second();
  console.log("a2");
}

async function second() {
  console.log("b");
}

console.log("start");
first();
Promise.resolve().then(() => console.log("p1"));
console.log("end");
```

> [!remember] An async function runs **synchronously until its first `await`**. Everything after the `await` is like a `.then` callback.

#### Practice task
Predict the order of all six logs.

> [!check] `start`, `a1`, `b`, `end`, `a2`, `p1`.

> [!worked]
> 1. `start` is synchronous.
> 2. `first()` runs synchronously and prints `a1`. It calls `second()`, which prints `b` and returns an already resolved promise.
> 3. `await` queues the rest of `first` (`a2`) as a microtask and returns.
> 4. `.then(p1)` is queued after it, and `end` prints synchronously.
> 5. The microtasks run in queue order: `a2`, then `p1`.

### `var` vs `let` in a loop with setTimeout: what prints? {basic, hot, id=nodeo4}

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var", i), 0);
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let", j), 0);
}
```

> [!remember] `var` is **one shared box** for the whole loop. `let` gives **each iteration its own box**.

#### Practice task
Predict the output, then fix the `var` loop without changing it to `let`.

> [!check] `var 3` three times, then `let 0`, `let 1`, `let 2`.

> [!worked]
> The timers run after the loops have finished. By then the single `var i` equals 3. Each `let j` iteration has its own binding, captured by its closure.
>
> To fix it with `var`, capture the value in an IIFE (or pass it as a setTimeout argument):
>
> ```js
> for (var i = 0; i < 3; i++) {
>   ((k) => setTimeout(() => console.log(k), 0))(i);
> }
> // or: setTimeout((k) => console.log(k), 0, i);
> ```

### How do the Promise executor, `.then` and chained promises interleave? {mid, hot, id=nodeo5}

```js
console.log("A");

const p = new Promise((resolve) => {
  console.log("B");
  resolve();
  console.log("C");
});
p.then(() => console.log("D"));

Promise.resolve()
  .then(() => console.log("1"))
  .then(() => console.log("2"));
Promise.resolve()
  .then(() => console.log("3"))
  .then(() => console.log("4"));

console.log("E");
```

> [!remember] The **executor runs synchronously**, and `resolve()` doesn't stop it. Each `.then` in a chain waits for the previous one, so separate chains **take turns**.

#### Practice task
Predict the full output.

> [!check] `A B C E D 1 3 2 4`.

> [!worked]
> 1. `A`, `B`, `C`, `E` are all synchronous. `C` prints because code after `resolve()` keeps running.
> 2. The microtask queue now holds `D`, `1`, `3`, in the order they were registered.
> 3. Running `1` queues `2`, and running `3` queues `4`, so the result is `D 1 3 2 4`.

### Microtasks inside a timer: does the second timer wait? {mid, hot, id=nodeo6}

```js
setTimeout(() => {
  console.log("t1");
  Promise.resolve().then(() => console.log("p1"));
  process.nextTick(() => console.log("tick1"));
}, 0);

setTimeout(() => console.log("t2"), 0);
```

> [!remember] Since Node 11, the microtask queues are drained **after each timer callback**, the same way browsers do it.

#### Practice task
Predict the output on Node 18+.

> [!check] `t1`, `tick1`, `p1`, `t2`.

> [!worked]
> 1. `t1` runs and queues a promise and a nextTick.
> 2. Before running the next timer, Node drains nextTick (`tick1`), then promises (`p1`).
> 3. Then `t2` runs. On Node 10 and older the output was `t1 t2 tick1 p1`.

### Is EventEmitter asynchronous? What does this print? {basic, hot, id=nodeo7}

```js
const EventEmitter = require("events");
const emitter = new EventEmitter();

emitter.on("order", (id) => console.log("listener", id));

console.log("before");
emitter.emit("order", 42);
console.log("after");
```

> [!remember] `emit` is just **a loop that calls the listeners** in registration order. Nothing is queued.

#### Practice task
Predict the output, then make the listener run after `after` without changing `emit`.

> [!check] `before`, `listener 42`, `after`.

> [!worked]
> `emit` calls every listener synchronously before it returns. To defer the work, schedule it inside the listener:
>
> ```js
> emitter.on("order", (id) => {
>   setImmediate(() => console.log("listener", id));
> });
> // before, after, listener 42
> ```

## SQL

All queries below use these tables. They are written for MySQL 8 and work in PostgreSQL unless noted.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    department_id INT NOT NULL,
    manager_id INT,
    salary INT
);

INSERT INTO employees (id, name, department_id, manager_id, salary) VALUES
    (1, 'Asha',  10, NULL, 120000),
    (2, 'Ravi',  10, 3,    120000),
    (3, 'Meera', 10, 1,     90000),
    (4, 'John',  20, 1,     90000),
    (5, 'Priya', 20, 4,     80000),
    (6, 'Karan', 20, 4,     80000),
    (7, 'Neha',  20, 4,     NULL),
    (8, 'Arjun', 30, 1,     NULL);

CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

INSERT INTO customers (id, name, email) VALUES
    (1, 'Asha',  'asha@example.com'),
    (2, 'Ravi',  'ravi@example.com'),
    (3, 'Meera', 'meera@example.com'),
    (4, 'John',  'asha@example.com'),
    (5, 'Priya', 'priya@example.com');

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    amount INT NOT NULL
);

INSERT INTO orders (id, customer_id, amount) VALUES
    (101, 1, 500), (102, 1, 300), (103, 2, 700),
    (104, 4, 200), (105, NULL, 150);
```

### Find the highest salary, and every employee who earns it {basic, hot, id=1laieb}
`MAX(salary)` gives the value. To get the people, compare against that maximum. `ORDER BY salary DESC LIMIT 1` returns only one row and silently drops anyone tied at the top. `MAX` ignores NULL salaries.

> [!remember] **Compare to the max, don't LIMIT 1.** "Who is the tallest?" There might be **twins**, and LIMIT 1 picks only one of them.

#### Practice task
Write both queries against the fixture.

> [!check] Highest salary 120000, earned by Asha (1) and Ravi (2).

> [!worked]
> **The value.**
>
> ```sql
> SELECT MAX(salary) AS highest_salary FROM employees;
> ```
>
> **Everyone at the top.**
>
> ```sql
> SELECT id, name, salary
> FROM employees
> WHERE salary = (SELECT MAX(salary) FROM employees)
> ORDER BY id;
> ```
>
> **Without MAX: nobody earns more.**
>
> ```sql
> SELECT e.id, e.name, e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND NOT EXISTS (SELECT 1 FROM employees AS h WHERE h.salary > e.salary);
> ```
>
> **Highest salary in each department:**
>
> ```sql
> SELECT department_id, MAX(salary) AS highest_salary
> FROM employees
> GROUP BY department_id;
> -- 10: 120000, 20: 90000, 30: NULL
> ```

### Find the second highest salary {basic, hot, id=1jzllf}
Use **DISTINCT** values, because the top salary is shared by two people. The classic answer is "the max of everything below the max". Also mention the LIMIT/OFFSET and DENSE_RANK versions, and return NULL when no second salary exists.

> [!remember] **Medal positions, not people.** Two golds are still one gold; the next salary down is silver.

#### Practice task
Write three versions. What should the query return if every employee earns the same?

> [!check] **90000**. If there is no second distinct salary, the result should be NULL rather than no row (the LeetCode-style contract).

> [!worked]
> **1. Subquery: the max below the max.** Works on every database and returns NULL automatically when there is no second salary.
>
> ```sql
> SELECT MAX(salary) AS second_highest
> FROM employees
> WHERE salary < (SELECT MAX(salary) FROM employees);
> ```
>
> **2. DISTINCT + LIMIT/OFFSET.** Wrap it in a scalar subquery to get NULL instead of an empty result.
>
> ```sql
> SELECT (
>     SELECT DISTINCT salary
>     FROM employees
>     WHERE salary IS NOT NULL
>     ORDER BY salary DESC
>     LIMIT 1 OFFSET 1
> ) AS second_highest;
> ```
>
> **3. DENSE_RANK.** Also gives you the employees, not just the value.
>
> ```sql
> SELECT id, name, salary
> FROM (
>     SELECT id, name, salary,
>            DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
>     FROM employees
>     WHERE salary IS NOT NULL
> ) AS ranked
> WHERE rnk = 2;
> -- Meera and John, 90000
> ```
>
> > [!tip] Use **DENSE_RANK** here. For 120000, 120000, 90000, DENSE_RANK gives 1, 1, 2 and RANK gives 1, 1, 3, so `RANK = 2` finds nothing. ROW_NUMBER gives 1, 2, 3 and would wrongly return the second 120000.

### Find the Nth highest salary {mid, hot, id=sqlnth}
Generalise the second-highest query. DENSE_RANK with `rnk = N` is the cleanest. `LIMIT 1 OFFSET N-1` on distinct salaries also works. Without window functions, count how many distinct salaries are higher: exactly N-1.

> [!remember] **The Nth highest has exactly N-1 distinct salaries above it.**

#### Practice task
Find the 3rd highest salary. Then find the 4th.

> [!check] 3rd highest is **80000** (120000, 90000, 80000). There are only three distinct known salaries, so the 4th is NULL / no row.

> [!worked]
> **1. DENSE_RANK** (N = 3).
>
> ```sql
> SELECT DISTINCT salary
> FROM (
>     SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
>     FROM employees
>     WHERE salary IS NOT NULL
> ) AS ranked
> WHERE rnk = 3;
> ```
>
> **2. LIMIT with OFFSET N-1.**
>
> ```sql
> SELECT DISTINCT salary
> FROM employees
> WHERE salary IS NOT NULL
> ORDER BY salary DESC
> LIMIT 1 OFFSET 2;
> ```
>
> **3. Correlated count: exactly N-1 higher distinct salaries.**
>
> ```sql
> SELECT DISTINCT e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND (SELECT COUNT(DISTINCT h.salary) FROM employees AS h WHERE h.salary > e.salary) = 2;
> ```
>
> **MySQL function form (LeetCode 177).** OFFSET cannot take an expression, so compute it first.
>
> ```sql
> CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
> DETERMINISTIC
> BEGIN
>   SET N = N - 1;
>   RETURN (
>     SELECT DISTINCT salary FROM employees
>     WHERE salary IS NOT NULL
>     ORDER BY salary DESC
>     LIMIT 1 OFFSET N
>   );
> END
> ```

### Find the customers who have never placed an order {basic, hot, id=sqlnoo}
LEFT JOIN orders and keep the rows where the order side is NULL, or use NOT EXISTS. Avoid `NOT IN` on a column that can contain NULL: if any `customer_id` is NULL, `NOT IN` returns **no rows at all**.

> [!remember] **LEFT JOIN … IS NULL = "the chair next to me is empty".** NOT IN with a NULL in the list is like asking "is 3 not in (1, 2, unknown)?". SQL answers "unknown", so the row is dropped.

#### Practice task
Write the query with LEFT JOIN and with NOT EXISTS. Then try `NOT IN` and explain the result.

> [!check] Meera (3) and Priya (5). `WHERE id NOT IN (SELECT customer_id FROM orders)` returns **nothing**, because order 105 has a NULL `customer_id`.

> [!worked]
> **1. LEFT JOIN … IS NULL.**
>
> ```sql
> SELECT c.id, c.name
> FROM customers AS c
> LEFT JOIN orders AS o ON o.customer_id = c.id
> WHERE o.id IS NULL;
> ```
>
> **2. NOT EXISTS.** NULL-safe, and usually the clearest to read.
>
> ```sql
> SELECT c.id, c.name
> FROM customers AS c
> WHERE NOT EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.id);
> ```
>
> **3. NOT IN: only safe if you filter out NULLs.**
>
> ```sql
> SELECT id, name
> FROM customers
> WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL);
> ```
>
> **Follow-up: total spent per customer, including customers with no orders as 0.**
>
> ```sql
> SELECT c.name, COALESCE(SUM(o.amount), 0) AS total_spent
> FROM customers AS c
> LEFT JOIN orders AS o ON o.customer_id = c.id
> GROUP BY c.id, c.name
> ORDER BY total_spent DESC;
> -- Asha 800, Ravi 700, John 200, Meera 0, Priya 0
> ```

### Find duplicate emails, then delete the duplicates and keep the lowest id {basic, hot, id=sqldup}
GROUP BY the column and keep the groups with `HAVING COUNT(*) > 1`. To delete, self-join each row to another row with the same email and a smaller id, and delete the larger one.

> [!remember] **WHERE filters rows, HAVING filters groups.** You can't write `WHERE COUNT(*) > 1`, because the count doesn't exist until the rows are grouped.

#### Practice task
List the duplicated emails with counts, then remove the extra rows.

> [!check] `asha@example.com` appears 2 times. The delete removes customer id **4** and keeps id 1.

> [!worked]
> **Find duplicates.**
>
> ```sql
> SELECT email, COUNT(*) AS times
> FROM customers
> GROUP BY email
> HAVING COUNT(*) > 1;
> ```
>
> **See the full duplicate rows.**
>
> ```sql
> SELECT *
> FROM customers
> WHERE email IN (SELECT email FROM customers GROUP BY email HAVING COUNT(*) > 1)
> ORDER BY email, id;
> ```
>
> **Delete, keeping the lowest id (MySQL).**
>
> ```sql
> DELETE c1
> FROM customers AS c1
> JOIN customers AS c2 ON c1.email = c2.email AND c1.id > c2.id;
> ```
>
> **Delete, keeping the lowest id (PostgreSQL).**
>
> ```sql
> DELETE FROM customers AS c1
> USING customers AS c2
> WHERE c1.email = c2.email AND c1.id > c2.id;
> ```
>
> > [!tip] In production, run the SELECT first, take a backup, and reassign the duplicate's orders (customer 4 has order 104) before deleting. Then add a `UNIQUE` index on `email` so duplicates can't come back.

### Find employees who earn more than their manager {mid, hot, id=sqlmgr}
Self join: the same table appears twice, once as the employee and once as the manager, joined on `e.manager_id = m.id`.

> [!remember] **Self join = two photocopies of the same sheet.** One copy is for the employee and one for the manager, matched by `manager_id`.

#### Practice task
Return the employee name, their salary, the manager name and the manager's salary.

> [!check] Only **Ravi** (120000), whose manager Meera earns 90000.

> [!worked]
> ```sql
> SELECT e.name AS employee, e.salary,
>        m.name AS manager, m.salary AS manager_salary
> FROM employees AS e
> JOIN employees AS m ON e.manager_id = m.id
> WHERE e.salary > m.salary;
> ```
>
> **Follow-up: list every employee with their manager's name, including the CEO.** Use LEFT JOIN so the person with no manager still appears.
>
> ```sql
> SELECT e.name AS employee, COALESCE(m.name, '-') AS manager
> FROM employees AS e
> LEFT JOIN employees AS m ON e.manager_id = m.id
> ORDER BY e.id;
> ```

### Count employees and average salary per department, and show departments with more than 2 people {basic, hot, id=sqlgrp}
GROUP BY department, then use HAVING for the condition on the count. `COUNT(*)` counts rows, while `COUNT(salary)` and `AVG(salary)` **skip NULLs**.

> [!remember] **COUNT(*) counts heads; COUNT(column) counts filled-in boxes.**

#### Practice task
For each department, show the head count, the number of known salaries and the average salary. Then keep only departments with more than 2 employees.

> [!check] Dept 10: 3 people, 3 salaries, avg 110000. Dept 20: 4 people, 3 salaries, avg 83333.33. Dept 30: 1 person, 0 salaries, avg NULL. With `HAVING COUNT(*) > 2`, only departments 10 and 20 remain.

> [!worked]
> ```sql
> SELECT department_id,
>        COUNT(*)              AS employees,
>        COUNT(salary)         AS known_salaries,
>        ROUND(AVG(salary), 2) AS avg_salary
> FROM employees
> GROUP BY department_id
> HAVING COUNT(*) > 2
> ORDER BY department_id;
> ```
>
> Execution order to remember: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`. That is why a SELECT alias can't be used in WHERE.

### List everyone in each department's top two pay bands, keeping ties {mid, hot, id=qvmug7}
Use `DENSE_RANK()` with `PARTITION BY department_id` so each department is ranked separately, then filter on the rank in an outer query. A window function can't be used directly in WHERE.

> [!remember] **PARTITION BY = each department runs its own race** with its own podium.

#### Practice task
Return department, name and salary for everyone in their department's top two salary bands.

> [!check] Dept 10: Asha, Ravi (120000), Meera (90000). Dept 20: John (90000), Karan, Priya (80000). Dept 30 returns nobody, because its only salary is NULL.

> [!worked]
> ```sql
> WITH ranked AS (
>     SELECT department_id, name, salary,
>            DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
>     FROM employees
>     WHERE salary IS NOT NULL
> )
> SELECT department_id, name, salary
> FROM ranked
> WHERE rnk <= 2
> ORDER BY department_id, salary DESC, name;
> ```
>
> **Without window functions:** keep a row if fewer than 2 distinct salaries in its department are higher.
>
> ```sql
> SELECT e.department_id, e.name, e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND (
>       SELECT COUNT(DISTINCT h.salary)
>       FROM employees AS h
>       WHERE h.department_id = e.department_id AND h.salary > e.salary
>   ) < 2
> ORDER BY e.department_id, e.salary DESC, e.name;
> ```

## PHP

### Check whether a string is a palindrome without reversing it {basic, hot, id=hrd33u}
Walk inward from both ends and stop at the first mismatch. This uses constant extra space. The quick answer is `$s === strrev($s)`. Normalise first (lowercase, strip spaces) if the interviewer says "ignore case and spaces".

> [!remember] **Pattern: two pointers moving inward.** Two people walk towards each other across a bridge, comparing as they go.

#### Practice task
Predict the result for "level", "Level", "a a" and an empty string with an exact comparison.

> [!check] true, false, true, true.

> [!worked]
> **Built-in.**
>
> ```php
> function isPalindrome(string $s): bool
> {
>     return $s === strrev($s);
> }
> ```
>
> **Two pointers.** O(n) time, O(1) space.
>
> ```php
> function isPalindromePointers(string $s): bool
> {
>     for ($l = 0, $r = strlen($s) - 1; $l < $r; $l++, $r--) {
>         if ($s[$l] !== $s[$r]) {
>             return false;
>         }
>     }
>     return true;
> }
> ```
>
> **Ignoring case and non-letters.**
>
> ```php
> $clean = strtolower(preg_replace('/[^a-z0-9]/i', '', 'A man, a plan, a canal: Panama'));
> var_dump($clean === strrev($clean)); // bool(true)
> ```

### Find two numbers in an array that add up to a target (Two Sum) {basic, hot, id=3fyn0m}
For each value, check whether `target - value` was already seen, then record the current value. This takes one pass, O(n). The brute-force approach checks every pair in O(n²).

> [!remember] **Pattern: hash map of "what I need".** Ask "has my partner already arrived?" before joining the room yourself.

#### Practice task
Find the indices for `[2, 7, 11, 15]` with target 9, and for `[3, 3]` with target 6.

> [!check] `[0, 1]` both times. For `[3, 8]` with target 6 the answer is null, because a single 3 can't be used twice.

> [!worked]
> **Brute force.** O(n²).
>
> ```php
> function twoSumBrute(array $nums, int $target): ?array
> {
>     $n = count($nums);
>     for ($i = 0; $i < $n; $i++) {
>         for ($j = $i + 1; $j < $n; $j++) {
>             if ($nums[$i] + $nums[$j] === $target) {
>                 return [$i, $j];
>             }
>         }
>     }
>     return null;
> }
> ```
>
> **Hash map.** O(n).
>
> ```php
> function twoSum(array $nums, int $target): ?array
> {
>     $seen = [];
>     foreach ($nums as $i => $num) {
>         $need = $target - $num;
>         if (isset($seen[$need])) {
>             return [$seen[$need], $i];
>         }
>         $seen[$num] = $i;
>     }
>     return null;
> }
> ```

### Count how many times each value occurs in a PHP array {basic, hot, id=phpcnt}
`array_count_values()` does it in one call. Filter it with `array_filter($counts, fn($c) => $c > 1)` to keep only the repeats. The manual version is a foreach with `$counts[$v] = ($counts[$v] ?? 0) + 1`.

> [!remember] PHP arrays **are** hash maps, so counting is the same tally-sheet pattern as in JS.

#### Practice task
For `[4, 1, 2, 4, 3, 1, 4]`, print only the repeated values with their counts.

> [!check] `4 => 3`, `1 => 2`.

> [!worked]
> **Built-in.**
>
> ```php
> $nums = [4, 1, 2, 4, 3, 1, 4];
> $repeats = array_filter(array_count_values($nums), fn($c) => $c > 1);
> foreach ($repeats as $value => $count) {
>     echo "$value occurs $count times\n";
> }
> ```
>
> **Manual.**
>
> ```php
> $counts = [];
> foreach ($nums as $n) {
>     $counts[$n] = ($counts[$n] ?? 0) + 1;
> }
> foreach ($counts as $value => $count) {
>     if ($count > 1) {
>         echo "$value occurs $count times\n";
>     }
> }
> ```

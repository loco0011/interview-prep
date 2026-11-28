---
id: practical-coding
title: Practical Coding
short: Practical Coding
color: #087f73
blurb: Solve JavaScript, PHP and SQL exercises, check an edge case and compare three worked approaches.
---

## JavaScript

### An importer receives SKU strings and numeric counts in one array. How do you sort them without changing types? {basic, hot, id=17nwt3}
Partition once by type. Sort finite numbers with a numeric comparator and strings by default code-unit order. Preserve duplicates and ignore other types. A SKU like "10" must stay a string.

> [!remember] **Pattern: partition, then sort.** Like sorting laundry: first split whites from colours, then fold each pile. Never sort one mixed pile.

> [!real] Inventory imports from CSV/Excel often mix numeric counts and string SKUs. Coercing "0010" to 10 merges two products.

#### Practice task
Implement the split for `[10, "2", 2, null, "10", 2]` without changing the input array.

> [!check] Expect `{ numbers: [2, 2, 10], strings: ["10", "2"] }`. Verify the original still starts with the number 10.

> [!worked]
> **Brute force — filter twice and selection-sort each group.** O(n²) time, O(n) space for the result.
>
> ```js
> function separateWithSelection(values) {
>   const numbers = values.filter(value => typeof value === "number");
>   const strings = values.filter(value => typeof value === "string");
>
>   for (const group of [numbers, strings]) {
>     for (let i = 0; i < group.length - 1; i++) {
>       let min = i;
>       for (let j = i + 1; j < group.length; j++) {
>         if (group[j] < group[min]) min = j;
>       }
>       [group[i], group[min]] = [group[min], group[i]];
>     }
>   }
>   return { numbers, strings };
> }
> ```
>
> **Optimized — partition in one pass and use built-in sorting.** Partitioning takes O(n) time. Sorting dominates and its exact complexity depends on the JavaScript engine.
>
> ```js
> function separateAndSort(values) {
>   const numbers = [];
>   const strings = [];
>
>   for (const value of values) {
>     if (typeof value === "number") numbers.push(value);
>     else if (typeof value === "string") strings.push(value);
>   }
>
>   numbers.sort((a, b) => a - b);
>   strings.sort();
>   return { numbers, strings };
> }
> ```
>
> **Without methods — partition by index and insertion-sort.** O(n²) worst-case time. The sort uses O(1) extra space beyond the output arrays.
>
> ```js
> function separateManually(values) {
>   const numbers = [];
>   const strings = [];
>
>   for (let i = 0; i < values.length; i++) {
>     const value = values[i];
>     if (typeof value === "number") numbers[numbers.length] = value;
>     else if (typeof value === "string") strings[strings.length] = value;
>   }
>
>   function insertionSort(group) {
>     for (let i = 1; i < group.length; i++) {
>       const value = group[i];
>       let j = i - 1;
>       while (j >= 0 && group[j] > value) {
>         group[j + 1] = group[j];
>         j--;
>       }
>       group[j + 1] = value;
>     }
>   }
>
>   insertionSort(numbers);
>   insertionSort(strings);
>   return { numbers, strings };
> }
> ```

### A label printer needs an ASCII code reversed without built-in methods. How would you implement it? {basic, hot, id=15kecr}
JavaScript strings are immutable. Read the source from the last index to the first and build a new string. Clarify the ASCII contract because indexing arbitrary Unicode text uses UTF-16 code units.

> [!remember] **Pattern: two pointers / walk backwards.** Read a word in a mirror: start at the last letter and write each one down.

> [!real] Label printers, barcode check digits and legacy file formats often need manual string handling without library helpers.

#### Practice task
Reverse "AB-01" without split, reverse, join or a temporary swap variable. Also test empty input.

> [!check] The outputs are "10-BA" and the empty string. The dash moves like any other character.

> [!worked]
> **Brute force — prepend one character at a time.** Performs n concatenations. Repeated copying can cost O(n²) time.
>
> ```js
> function reverseByPrepending(text) {
>   let result = "";
>   for (let i = 0; i < text.length; i++) {
>     result = text[i] + result;
>   }
>   return result;
> }
> ```
>
> **Optimized — fill an output buffer from right to left and join once.** O(n) time and O(n) auxiliary space.
>
> ```js
> function reverseWithBuffer(text) {
>   const characters = [];
>   for (let i = text.length - 1; i >= 0; i--) {
>     characters.push(text[i]);
>   }
>   return characters.join("");
> }
> ```
>
> **Without methods or a third variable — use the input and accumulator only.** Swap mirrored positions in a mutable character array via destructuring if the interviewer instead gives you an array. Here, the two bindings are `text` and `result`, and the output length is the index counter. There are n concatenations, with the same copying caveat as the brute-force version.
>
> ```js
> function reverseWithTwoVariables(text) {
>   let result = "";
>   while (result.length < text.length) {
>     result += text[text.length - 1 - result.length];
>   }
>   return result;
> }
> ```

### A text preview reverses each word but must preserve tabs and repeated spaces. How do you scan it? {basic, hot, id=jvz8dk}
Treat each run of non-whitespace ASCII characters as a word. Reverse characters within that run and copy every separator exactly. Punctuation belongs to the run under this contract.

> [!remember] **Pattern: scan runs.** A train of carriages (words) and couplings (spaces): flip each carriage, never move the couplings.

> [!real] Text transforms in editors and log formatters must keep whitespace exactly, or diffs and alignment break.

#### Practice task
Write the transformation for `"ab  cd!\tx"` and check both separator positions.

> [!check] Expect `"ba  !dc\tx"` with two spaces and one tab preserved.

> [!worked]
> **Brute force — split into tokens and prepend each word's characters.** There are n character visits, but prepending may copy a growing word repeatedly.
>
> ```js
> function reverseWordsByToken(text) {
>   const tokens = text.split(/(\s+)/);
>   return tokens.map(token => {
>     if (/^\s+$/.test(token)) return token;
>     let reversed = "";
>     for (let i = 0; i < token.length; i++) {
>       reversed = token[i] + reversed;
>     }
>     return reversed;
>   }).join("");
> }
> ```
>
> **Optimized — reverse word runs in a single character buffer.** O(n) time and O(n) auxiliary space.
>
> ```js
> function reverseWordsWithBuffer(text) {
>   const characters = text.split("");
>   let start = 0;
>
>   for (let end = 0; end <= characters.length; end++) {
>     if (end < characters.length && !/\s/.test(characters[end])) continue;
>     let left = start;
>     let right = end - 1;
>     while (left < right) {
>       [characters[left], characters[right]] = [characters[right], characters[left]];
>       left++;
>       right--;
>     }
>     start = end + 1;
>   }
>   return characters.join("");
> }
> ```
>
> **Without methods — scan word boundaries and copy each word backward.** The loop visits each character a constant number of times. Output concatenation may copy strings.
>
> ```js
> function reverseWordsManually(text) {
>   function isWhitespace(char) {
>     return char === " " || char === "\t" || char === "\n" ||
>       char === "\r" || char === "\f" || char === "\v";
>   }
>
>   let result = "";
>   let start = 0;
>   for (let end = 0; end <= text.length; end++) {
>     if (end < text.length && !isWhitespace(text[end])) continue;
>
>     for (let i = end - 1; i >= start; i--) {
>       result += text[i];
>     }
>     if (end < text.length) result += text[end];
>     start = end + 1;
>   }
>   return result;
> }
> ```

### A sync job skips unchanged ordered lists. How would you compare two snapshots cheaply? {basic, hot, id=1lb4r2}
For dense arrays of strings and finite numbers, compare lengths first, then compare corresponding values strictly. Exit on the first mismatch. This takes linear worst-case time and constant extra space.

> [!remember] **Pattern: early exit.** Comparing two shopping lists: if the lengths differ, stop. Otherwise check item by item and stop at the first difference.

> [!real] Sync jobs skip unchanged data to save API calls. Shallow equality checks also drive React re-renders.

#### Practice task
Test `[1, "2"]` against `[1, 2]`, then `[1, 1]` against `[1]`, then two empty arrays.

> [!check] The results are false, false and true. These cases test type, length and the empty boundary.

> [!worked]
> **Straightforward baseline — serialize and compare.** Time and space scale with the serialized size. These input restrictions make serialization safe for the requested comparison.
>
> ```js
> function arraysEqualSerialized(a, b) {
>   return JSON.stringify(a) === JSON.stringify(b);
> }
> ```
>
> **Optimized — compare length and stop at the first mismatch.** O(n) worst-case time and O(1) extra space.
>
> ```js
> function arraysEqualEvery(a, b) {
>   return a.length === b.length && a.every((value, i) => value === b[i]);
> }
> ```
>
> **Without methods — perform the early-exit comparison by index.** O(n) worst-case time and O(1) extra space.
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

### A log report needs repeated words in first-seen order. Which data structure would you use? {basic, hot, id=1y820p}
Count case-sensitive whitespace-delimited words with a Map. Its insertion order lets you emit repeated entries in first-appearance order after the scan. Use an empty token sequence for blank input.

> [!remember] **Pattern: hash map counting.** A tally sheet: one tick per word. A `Map` also remembers who arrived first.

> [!real] Log analysis, top-error reports and word-frequency features all use map counting in one pass.

#### Practice task
Count `"20 10 JS js 10 20 20"` and return only repeats, with counts.

> [!check] Expect `[["20", 3], ["10", 2]]`. Numeric-looking words keep their original order and case distinguishes JS from js.

> [!worked]
> **Brute force — rescan the tokens for each distinct word.** O(w²) token comparisons in the worst case for w words.
>
> ```js
> function repeatedWordsBrute(text) {
>   const words = text.match(/\S+/g) ?? [];
>   const result = [];
>
>   for (let i = 0; i < words.length; i++) {
>     const word = words[i];
>     if (words.indexOf(word) !== i) continue;
>     const count = words.filter(value => value === word).length;
>     if (count > 1) result.push([word, count]);
>   }
>   return result;
> }
> ```
>
> **Optimized — count with a Map in first-appearance order.** Expected linear time in the input size with typical hash-map lookup, plus space for the tokens and distinct words.
>
> ```js
> function repeatedWordsMap(text) {
>   const counts = new Map();
>   for (const word of text.match(/\S+/g) ?? []) {
>     counts.set(word, (counts.get(word) ?? 0) + 1);
>   }
>   return [...counts].filter(([, count]) => count > 1);
> }
> ```
>
> **Without methods — tokenize by indexing and count in a dictionary.** Uses a null-prototype object so even words such as `__proto__` are valid keys. A separate list preserves first appearance for numeric words such as `"20"` and `"10"`.
>
> ```js
> function repeatedWordsManually(text) {
>   const counts = { __proto__: null };
>   const order = [];
>   const result = [];
>   let word = "";
>
>   for (let i = 0; i <= text.length; i++) {
>     const char = text[i];
>     const boundary = i === text.length || char === " " || char === "\t" ||
>       char === "\n" || char === "\r" || char === "\f" || char === "\v";
>
>     if (!boundary) {
>       word += char;
>     } else if (word !== "") {
>       if (counts[word] === undefined) order[order.length] = word;
>       counts[word] = (counts[word] ?? 0) + 1;
>       word = "";
>     }
>   }
>
>   for (let i = 0; i < order.length; i++) {
>     const value = order[i];
>     if (counts[value] > 1) result[result.length] = [value, counts[value]];
>   }
>   return result;
> }
> ```

## PHP

### A CLI chart prints a right-aligned triangle. How would you make its whitespace testable? {basic, hot, id=1nhtd2}
Return a string so tests can compare the complete output. For height n, row r contains n minus r spaces followed by r stars, counting rows from one. Join the rows with newlines and omit a trailing newline.

> [!remember] **Pattern: return, don't print.** A function that **returns** a string is a photo you can compare. Printing is shouting into the room: hard to test.

> [!real] CLI tools and report generators are tested by comparing exact output strings (snapshot tests).

#### Practice task
Implement heights 0 and 3. Compare exact strings including leading spaces.

> [!check] Expect an empty string and `"  *\n **\n***"`. Each nonempty row has width three in the second result.

> [!worked]
> For three rows the exact output is
>
> ```text
>   *
>  **
> ***
> ```
>
> **Brute force — scan every cell.** Decide whether each cell is a space or a star from its column. O(n²) time and output space.
>
> ```php
> function triangleByCell(int $height): string
> {
>     $pattern = '';
>     for ($row = 1; $row <= $height; $row++) {
>         if ($row > 1) {
>             $pattern .= "\n";
>         }
>         for ($column = 1; $column <= $height; $column++) {
>             $pattern .= $column <= $height - $row ? ' ' : '*';
>         }
>     }
>     return $pattern;
> }
> ```
>
> **Optimized — generate each run in bulk.** `str_repeat` reduces PHP-level loop work. The output still requires Θ(n²) time and space.
>
> ```php
> function triangleWithRepeat(int $height): string
> {
>     $rows = [];
>     for ($row = 1; $row <= $height; $row++) {
>         $rows[] = str_repeat(' ', $height - $row) . str_repeat('*', $row);
>     }
>     return implode("\n", $rows);
> }
> ```
>
> **Without built-ins — reuse the growing star run.** Build only the spaces from scratch for each row. Time and output space remain Θ(n²).
>
> ```php
> function triangleManually(int $height): string
> {
>     $pattern = '';
>     $stars = '';
>     for ($row = 1; $row <= $height; $row++) {
>         if ($row > 1) {
>             $pattern .= "\n";
>         }
>         $stars .= '*';
>         for ($space = 0; $space < $height - $row; $space++) {
>             $pattern .= ' ';
>         }
>         $pattern .= $stars;
>     }
>     return $pattern;
> }
> ```

### A reference-code validator checks ASCII palindromes exactly. How can it avoid allocating a reversed string? {basic, hot, id=hrd33u}
Walk inward from both ends and stop at the first mismatched byte. Under exact ASCII comparison, case and spaces count. Empty and single-character strings pass without comparing any pair.

> [!remember] **Pattern: two pointers moving inward.** Two people walk towards each other from both ends of a bridge, comparing as they go. Stop at the first mismatch.

> [!real] Validators for reference codes, and the classic palindrome interview check, use O(1) extra space.

#### Practice task
Implement the validator in PHP and predict its output for "level", "Level", "a a" and an empty string.

> [!check] Expect true, false, true and true. The algorithm uses constant extra space.

> [!worked]
> **Brute force — build the reversal and compare.** O(n) time and O(n) extra space.
>
> ```php
> function palindromeWithReverse(string $text): bool
> {
>     return $text === strrev($text);
> }
> ```
>
> **Optimized — compare mirrored characters and exit early.** O(n) worst-case time and O(1) extra space.
>
> ```php
> function palindromeWithPointers(string $text): bool
> {
>     $left = 0;
>     $right = strlen($text) - 1;
>     while ($left < $right) {
>         if ($text[$left] !== $text[$right]) {
>             return false;
>         }
>         $left++;
>         $right--;
>     }
>     return true;
> }
> ```
>
> **Without built-ins — find the length through offset checks.** Then compare the mirrored bytes. O(n) time and O(1) extra space.
>
> ```php
> function palindromeManually(string $text): bool
> {
>     $length = 0;
>     while (isset($text[$length])) {
>         $length++;
>     }
>
>     for ($left = 0, $right = $length - 1; $left < $right; $left++, $right--) {
>         if ($text[$left] !== $text[$right]) {
>             return false;
>         }
>     }
>     return true;
> }
> ```

### A reconciliation tool needs two distinct entries totaling a target. How would you find their original positions? {basic, hot, id=3fyn0m}
Scan a dense list of integers, looking up target minus current value among earlier entries. Record the current index only after the lookup. Return matching indices in ascending order, or null. Assume arithmetic fits the integer type.

> [!remember] **Pattern: hash map of "what I need".** Like finding a dance partner: for each person, ask "has my matching partner already arrived?" before joining the room yourself.

> [!real] Reconciliation (matching payments to invoices), Two Sum and complement lookups all turn O(n²) into O(n).

#### Practice task
Find a pair for `[3, 3, 8]` with target 6. Repeat for `[3, 8]` with the same target.

> [!check] The first returns [0, 1]. The second returns null because the single 3 cannot serve as both entries.

> [!worked]
> **Brute force — test every pair.** O(n²) time and O(1) extra space.
>
> ```php
> function twoSumByPair(array $values, int $target): ?array
> {
>     $length = count($values);
>     for ($i = 0; $i < $length; $i++) {
>         for ($j = $i + 1; $j < $length; $j++) {
>             if ($values[$i] + $values[$j] === $target) {
>                 return [$i, $j];
>             }
>         }
>     }
>     return null;
> }
> ```
>
> **Optimized — remember the index of each value seen.** Check for the complement before inserting the current value. Expected O(n) time and O(n) extra space.
>
> ```php
> function twoSumWithLookup(array $values, int $target): ?array
> {
>     $seen = [];
>     foreach ($values as $index => $value) {
>         $complement = $target - $value;
>         if (isset($seen[$complement])) {
>             return [$seen[$complement], $index];
>         }
>         $seen[$value] = $index;
>     }
>     return null;
> }
> ```
>
> **Without built-in functions — insertion-sort indices and scan with two pointers.** This preserves the original indices. O(n²) worst-case time and O(n) extra space. PHP's `isset` is a language construct.
>
> ```php
> function twoSumBySortedIndices(array $values, int $target): ?array
> {
>     $indices = [];
>     $length = 0;
>     while (isset($values[$length])) {
>         $j = $length - 1;
>         while ($j >= 0 && $values[$indices[$j]] > $values[$length]) {
>             $indices[$j + 1] = $indices[$j];
>             $j--;
>         }
>         $indices[$j + 1] = $length;
>         $length++;
>     }
>
>     $left = 0;
>     $right = $length - 1;
>     while ($left < $right) {
>         $a = $indices[$left];
>         $b = $indices[$right];
>         $sum = $values[$a] + $values[$b];
>         if ($sum === $target) {
>             return $a < $b ? [$a, $b] : [$b, $a];
>         }
>         if ($sum < $target) {
>             $left++;
>         } else {
>             $right--;
>         }
>     }
>     return null;
> }
> ```

## SQL

Use this employee fixture for the questions below. The ranking queries use MySQL 8 and PostgreSQL-compatible syntax.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    department_id INT NOT NULL,
    salary INT
);

INSERT INTO employees (id, department_id, salary) VALUES
    (1, 10, 120000), (2, 10, 120000), (3, 10, 90000),
    (4, 20, 90000), (5, 20, 80000), (6, 20, 80000),
    (7, 20, NULL), (8, 30, NULL);
```

### Payroll wants every employee tied at the maximum salary. Which query avoids dropping a tie? {basic, hot, id=1laieb}
Find the maximum known salary and select every employee with that salary. MAX ignores nulls, and when all salaries are unknown the equality matches no rows. Add deterministic ordering for the report.

> [!remember] **Pattern: compare to the max, don't LIMIT 1.** "Who is the tallest?" There might be **twins**. LIMIT 1 picks one at random.

> [!real] Payroll, leaderboards and "top seller" reports must return every tied row.

#### Practice task
Use employees (id, salary) with values (1, 120000), (2, 120000) and (3, NULL). Write the query and list the IDs.

> [!check] Return 1 and 2. A query using only descending order and LIMIT 1 would discard a valid tie.

> [!worked]
> **Brute force — compare each employee with all employees who earn more.** The join may generate a large intermediate result when many employees have different salaries.
>
> ```sql
> SELECT e.id, e.salary
> FROM employees AS e
> LEFT JOIN employees AS higher ON higher.salary > e.salary
> WHERE e.salary IS NOT NULL AND higher.id IS NULL
> ORDER BY e.id;
> ```
>
> **Optimized — find the maximum once, then match employees.** An index on `salary` can help locate the maximum and its matching rows.
>
> ```sql
> SELECT id, salary
> FROM employees
> WHERE salary = (SELECT MAX(salary) FROM employees)
> ORDER BY id;
> ```
>
> **Without aggregate or window functions — use NOT EXISTS.** The database can stop looking once it finds a higher salary.
>
> ```sql
> SELECT e.id, e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND NOT EXISTS (
>       SELECT 1
>       FROM employees AS higher
>       WHERE higher.salary > e.salary
>   )
> ORDER BY e.id;
> ```

### Two executives share the top salary. How do you find the next two distinct pay bands? {mid, hot, id=1jzllf}
Work with distinct non-null salary values before selecting positions, or assign dense ranks and deduplicate the output. Return only ranks that exist. Clarify that the output is one row per band.

> [!remember] **Pattern: distinct values or DENSE_RANK.** Medal positions, not people: two golds are still one "gold band".

> [!real] Pay-band reports and "second highest salary" are the most common SQL interview questions.

#### Practice task
Rank the salaries 120000, 120000, 90000, 80000 and NULL. Then remove both lower salaries and repeat.

> [!check] Initially rank 2 is 90000 and rank 3 is 80000. With only one distinct known salary, neither requested rank returns a row.

> [!worked]
> **Brute force — count the distinct salaries above each candidate.** A salary with exactly one higher distinct salary has rank 2. Use `= 2` for rank 3. Repeated correlated counts can be expensive.
>
> ```sql
> SELECT DISTINCT e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND (
>       SELECT COUNT(DISTINCT higher.salary)
>       FROM employees AS higher
>       WHERE higher.salary > e.salary
>   ) = 1;
> ```
>
> **Optimized — deduplicate once and rank the salary values.** `DENSE_RANK()` assigns consecutive ranks. This query returns both requested ranks.
>
> ```sql
> WITH distinct_salaries AS (
>     SELECT DISTINCT salary
>     FROM employees
>     WHERE salary IS NOT NULL
> ), ranked AS (
>     SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
>     FROM distinct_salaries
> )
> SELECT salary_rank, salary
> FROM ranked
> WHERE salary_rank IN (2, 3)
> ORDER BY salary_rank;
> ```
>
> **Without window functions — sort distinct salaries and skip the higher ones.** Use `OFFSET 1` for second highest and `OFFSET 2` for third highest.
>
> ```sql
> SELECT DISTINCT salary
> FROM employees
> WHERE salary IS NOT NULL
> ORDER BY salary DESC
> LIMIT 1 OFFSET 2;
> ```
>
> > [!tip] On the original employee rows, order the window by salary alone to preserve ties. For 120000, 120000, 90000, the ranks are 1, 1, 2 with DENSE_RANK and 1, 1, 3 with RANK. ROW_NUMBER gives a unique number to each employee. Use employee ID in the final ORDER BY for deterministic display without breaking salary ties.

### HR asks for everyone in each department's top two pay bands. How do you keep ties? {mid, hot, id=qvmug7}
Filter out unknown salaries and dense-rank by salary within each department. Filter on rank in an outer query. Keep employee ID out of the window ordering so tied salaries share a rank.

> [!remember] **Pattern: window function per group.** Each department runs its **own race**. `PARTITION BY` gives each its own podium.

> [!real] Top-N per category: best sellers per store, latest order per customer, top earners per department.

#### Practice task
Department A pays 90, 90, 70 and 60. Department B has only a null salary. Identify the qualifying rows.

> [!check] A returns both 90 earners and the 70 earner. B returns no one.

> [!worked]
> **Brute force — count distinct higher salaries for each employee in their own department.** An index on `(department_id, salary)` can help the correlated range lookup.
>
> ```sql
> SELECT e.department_id, e.id, e.salary
> FROM employees AS e
> WHERE e.salary IS NOT NULL
>   AND (
>       SELECT COUNT(DISTINCT higher.salary)
>       FROM employees AS higher
>       WHERE higher.department_id = e.department_id
>         AND higher.salary > e.salary
>   ) < 2
> ORDER BY e.department_id, e.salary DESC, e.id;
> ```
>
> **Optimized — rank each department in one window query.** `PARTITION BY` restarts the rank for every department.
>
> ```sql
> WITH ranked AS (
>     SELECT department_id, id, salary,
>            DENSE_RANK() OVER (
>                PARTITION BY department_id ORDER BY salary DESC
>            ) AS salary_rank
>     FROM employees
>     WHERE salary IS NOT NULL
> )
> SELECT department_id, id, salary
> FROM ranked
> WHERE salary_rank <= 2
> ORDER BY department_id, salary DESC, id;
> ```
>
> **Without window functions — compute the top two values per department.** Find each department's maximum, then its largest value below that maximum. Join those values back to the employee rows to preserve ties.
>
> ```sql
> WITH first_salary AS (
>     SELECT department_id, MAX(salary) AS salary
>     FROM employees
>     WHERE salary IS NOT NULL
>     GROUP BY department_id
> ), second_salary AS (
>     SELECT e.department_id, MAX(e.salary) AS salary
>     FROM employees AS e
>     JOIN first_salary AS highest
>       ON highest.department_id = e.department_id AND e.salary < highest.salary
>     GROUP BY e.department_id
> ), top_salaries AS (
>     SELECT department_id, salary FROM first_salary
>     UNION ALL
>     SELECT department_id, salary FROM second_salary
> )
> SELECT e.department_id, e.id, e.salary
> FROM employees AS e
> JOIN top_salaries AS top_salary
>   ON top_salary.department_id = e.department_id AND top_salary.salary = e.salary
> ORDER BY e.department_id, e.salary DESC, e.id;
> ```

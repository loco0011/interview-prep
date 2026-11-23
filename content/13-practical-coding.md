---
id: practical-coding
title: Practical Coding
short: Practical Coding
color: #087f73
blurb: Hands-on JavaScript, PHP, and SQL interview questions with three worked approaches each.
---

## JavaScript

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

## PHP

### Print a right-aligned star triangle {basic, hot}
Given a nonnegative height, return the pattern as a string with no trailing newline. For height 3:

```text
  *
 **
***
```

**Brute force — scan every cell.** Decide whether each cell is a space or a star from its column. O(n²) time and output space.

```php
function triangleByCell(int $height): string
{
    $pattern = '';
    for ($row = 1; $row <= $height; $row++) {
        if ($row > 1) {
            $pattern .= "\n";
        }
        for ($column = 1; $column <= $height; $column++) {
            $pattern .= $column <= $height - $row ? ' ' : '*';
        }
    }
    return $pattern;
}
```

**Optimized — generate each run in bulk.** `str_repeat` reduces PHP-level loop work. The output still requires Θ(n²) time and space.

```php
function triangleWithRepeat(int $height): string
{
    $rows = [];
    for ($row = 1; $row <= $height; $row++) {
        $rows[] = str_repeat(' ', $height - $row) . str_repeat('*', $row);
    }
    return implode("\n", $rows);
}
```

**Without built-ins — reuse the growing star run.** Build only the spaces from scratch for each row. Time and output space remain Θ(n²).

```php
function triangleManually(int $height): string
{
    $pattern = '';
    $stars = '';
    for ($row = 1; $row <= $height; $row++) {
        if ($row > 1) {
            $pattern .= "\n";
        }
        $stars .= '*';
        for ($space = 0; $space < $height - $row; $space++) {
            $pattern .= ' ';
        }
        $pattern .= $stars;
    }
    return $pattern;
}
```

### Check whether a string is a palindrome {basic, hot}
Compare ASCII characters exactly, including spaces and case. `"level"` returns true, `"Level"` returns false, and the empty string returns true.

**Brute force — build the reversal and compare.** O(n) time and O(n) extra space.

```php
function palindromeWithReverse(string $text): bool
{
    return $text === strrev($text);
}
```

**Optimized — compare mirrored characters and exit early.** O(n) worst-case time and O(1) extra space.

```php
function palindromeWithPointers(string $text): bool
{
    $left = 0;
    $right = strlen($text) - 1;
    while ($left < $right) {
        if ($text[$left] !== $text[$right]) {
            return false;
        }
        $left++;
        $right--;
    }
    return true;
}
```

**Without built-ins — find the length through offset checks.** Then compare the mirrored bytes. O(n) time and O(1) extra space.

```php
function palindromeManually(string $text): bool
{
    $length = 0;
    while (isset($text[$length])) {
        $length++;
    }

    for ($left = 0, $right = $length - 1; $left < $right; $left++, $right--) {
        if ($text[$left] !== $text[$right]) {
            return false;
        }
    }
    return true;
}
```

### Find two numbers that add up to a target {basic, hot}
Given a dense zero-indexed list of integers and a target, return any pair of distinct zero-based indices in ascending order, or `null`. For `[3, 3, 8]` and target `6`, return `[0, 1]`. Assume sums and differences fit in a PHP integer.

**Brute force — test every pair.** O(n²) time and O(1) extra space.

```php
function twoSumByPair(array $values, int $target): ?array
{
    $length = count($values);
    for ($i = 0; $i < $length; $i++) {
        for ($j = $i + 1; $j < $length; $j++) {
            if ($values[$i] + $values[$j] === $target) {
                return [$i, $j];
            }
        }
    }
    return null;
}
```

**Optimized — remember the index of each value seen.** Check for the complement before inserting the current value. Expected O(n) time and O(n) extra space.

```php
function twoSumWithLookup(array $values, int $target): ?array
{
    $seen = [];
    foreach ($values as $index => $value) {
        $complement = $target - $value;
        if (isset($seen[$complement])) {
            return [$seen[$complement], $index];
        }
        $seen[$value] = $index;
    }
    return null;
}
```

**Without built-in functions — insertion-sort indices and scan with two pointers.** This preserves the original indices. O(n²) worst-case time and O(n) extra space. PHP's `isset` is a language construct.

```php
function twoSumBySortedIndices(array $values, int $target): ?array
{
    $indices = [];
    $length = 0;
    while (isset($values[$length])) {
        $j = $length - 1;
        while ($j >= 0 && $values[$indices[$j]] > $values[$length]) {
            $indices[$j + 1] = $indices[$j];
            $j--;
        }
        $indices[$j + 1] = $length;
        $length++;
    }

    $left = 0;
    $right = $length - 1;
    while ($left < $right) {
        $a = $indices[$left];
        $b = $indices[$right];
        $sum = $values[$a] + $values[$b];
        if ($sum === $target) {
            return $a < $b ? [$a, $b] : [$b, $a];
        }
        if ($sum < $target) {
            $left++;
        } else {
            $right--;
        }
    }
    return null;
}
```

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

### Find the highest-paid employees, including ties {basic, hot}
Return IDs 1 and 2 from the fixture. Ignore unknown salaries. Return zero rows if every salary is NULL.

**Brute force — compare each employee with all employees who earn more.** The join may generate a large intermediate result when many employees have different salaries.

```sql
SELECT e.id, e.salary
FROM employees AS e
LEFT JOIN employees AS higher ON higher.salary > e.salary
WHERE e.salary IS NOT NULL AND higher.id IS NULL
ORDER BY e.id;
```

**Optimized — find the maximum once, then match employees.** An index on `salary` can help locate the maximum and its matching rows.

```sql
SELECT id, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees)
ORDER BY id;
```

**Without aggregate or window functions — use NOT EXISTS.** The database can stop looking once it finds a higher salary.

```sql
SELECT e.id, e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM employees AS higher
      WHERE higher.salary > e.salary
  )
ORDER BY e.id;
```

### Find the second- and third-highest distinct salaries {mid, hot}
The fixture's first three distinct salaries are 120000, 90000 and 80000. Rank 2 should return 90000 and rank 3 should return 80000. Each salary should appear once. If a rank is unavailable, return zero rows for that rank.

**Brute force — count the distinct salaries above each candidate.** A salary with exactly one higher distinct salary has rank 2. Use `= 2` for rank 3. Repeated correlated counts can be expensive.

```sql
SELECT DISTINCT e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND (
      SELECT COUNT(DISTINCT higher.salary)
      FROM employees AS higher
      WHERE higher.salary > e.salary
  ) = 1;
```

**Optimized — deduplicate once and rank the salary values.** `DENSE_RANK()` assigns consecutive ranks. This query returns both requested ranks.

```sql
WITH distinct_salaries AS (
    SELECT DISTINCT salary
    FROM employees
    WHERE salary IS NOT NULL
), ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM distinct_salaries
)
SELECT salary_rank, salary
FROM ranked
WHERE salary_rank IN (2, 3)
ORDER BY salary_rank;
```

**Without window functions — sort distinct salaries and skip the higher ones.** Use `OFFSET 1` for second highest and `OFFSET 2` for third highest.

```sql
SELECT DISTINCT salary
FROM employees
WHERE salary IS NOT NULL
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

> [!tip] On the original employee rows, order the window by salary alone to preserve ties. For 120000, 120000, 90000, the ranks are 1, 1, 2 with DENSE_RANK and 1, 1, 3 with RANK. ROW_NUMBER gives a unique number to each employee. Use employee ID in the final ORDER BY for deterministic display without breaking salary ties.

### Find everyone in the top two salary bands per department {mid, hot}
Include every tie and ignore NULL salaries. With the fixture, department 10 returns IDs 1, 2, and 3, and department 20 returns IDs 4, 5, and 6. Department 30 has no known salary and returns no rows.

**Brute force — count distinct higher salaries for each employee in their own department.** An index on `(department_id, salary)` can help the correlated range lookup.

```sql
SELECT e.department_id, e.id, e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND (
      SELECT COUNT(DISTINCT higher.salary)
      FROM employees AS higher
      WHERE higher.department_id = e.department_id
        AND higher.salary > e.salary
  ) < 2
ORDER BY e.department_id, e.salary DESC, e.id;
```

**Optimized — rank each department in one window query.** `PARTITION BY` restarts the rank for every department.

```sql
WITH ranked AS (
    SELECT department_id, id, salary,
           DENSE_RANK() OVER (
               PARTITION BY department_id ORDER BY salary DESC
           ) AS salary_rank
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT department_id, id, salary
FROM ranked
WHERE salary_rank <= 2
ORDER BY department_id, salary DESC, id;
```

**Without window functions — compute the top two values per department.** Find each department's maximum, then its largest value below that maximum. Join those values back to the employee rows to preserve ties.

```sql
WITH first_salary AS (
    SELECT department_id, MAX(salary) AS salary
    FROM employees
    WHERE salary IS NOT NULL
    GROUP BY department_id
), second_salary AS (
    SELECT e.department_id, MAX(e.salary) AS salary
    FROM employees AS e
    JOIN first_salary AS highest
      ON highest.department_id = e.department_id AND e.salary < highest.salary
    GROUP BY e.department_id
), top_salaries AS (
    SELECT department_id, salary FROM first_salary
    UNION ALL
    SELECT department_id, salary FROM second_salary
)
SELECT e.department_id, e.id, e.salary
FROM employees AS e
JOIN top_salaries AS top_salary
  ON top_salary.department_id = e.department_id AND top_salary.salary = e.salary
ORDER BY e.department_id, e.salary DESC, e.id;
```

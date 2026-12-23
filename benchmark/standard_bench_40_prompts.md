# standard_bench: the 40 prompts

Every prompt in full, as it was sent.

## Short coding tasks (A01 to A10)

### A01

```text
Write a Python function flip_case(string) that flips lowercase characters to uppercase and uppercase to lowercase, for example flip_case('Hello') returns 'hELLO'.
```

### A02

```text
Write a Python function valid_date(date) that returns True if a date string in mm-dd-yyyy format is valid, checking month ranges and days per month, otherwise False.
```

### A03

```text
Write a Python function fib(n) that returns the n-th Fibonacci number using memoization, with fib(0) = 0 and fib(1) = 1, with a docstring and three examples.
```

### A04

```text
Write a Python function is_palindrome(s) that checks whether a string is a palindrome, ignoring case, spaces and punctuation, with a docstring and examples.
```

### A05

```text
Write a Python function merge_sorted(a, b) that merges two sorted lists into one sorted list in linear time, with a docstring and examples.
```

### A06

```text
Write a Python function roman_to_int(s) that converts a Roman numeral string to an integer, for example roman_to_int('MCMXCIV') returns 1994.
```

### A07

```text
Write a Python function flatten(nested) that flattens an arbitrarily nested list of integers into a flat list, preserving order, for example flatten([1, [2, [3, 4]], 5]) returns [1, 2, 3, 4, 5].
```

### A08

```text
Write a Python function run_length_encode(s) that compresses a string with run-length encoding written as count followed by character, for example run_length_encode('aaabccdddd') returns '3a1b2c4d'.
```

### A09

```text
Write a Python function is_balanced(s) that returns True if every bracket in s ((), [], {}) is matched and properly nested, ignoring all other characters.
```

### A10

```text
Write a Python function second_largest(nums) that returns the second largest distinct value in a list of integers, or None if there is none.
```

## Fixing code (B01 to B10)

Source: HumanEvalFix, Python, from [bigcode/humanevalpack](https://huggingface.co/datasets/bigcode/humanevalpack), MIT License.

### B01

```text
from typing import List


def has_close_elements(numbers: List[float], threshold: float) -> bool:
    for idx, elem in enumerate(numbers):
        for idx2, elem2 in enumerate(numbers):
            if idx != idx2:
                distance = elem - elem2
                if distance < threshold:
                    return True

    return False






def check(has_close_elements):
    assert has_close_elements([1.0, 2.0, 3.9, 4.0, 5.0, 2.2], 0.3) == True
    assert has_close_elements([1.0, 2.0, 3.9, 4.0, 5.0, 2.2], 0.05) == False
    assert has_close_elements([1.0, 2.0, 5.9, 4.0, 5.0], 0.95) == True
    assert has_close_elements([1.0, 2.0, 5.9, 4.0, 5.0], 0.8) == False
    assert has_close_elements([1.0, 2.0, 3.0, 4.0, 5.0, 2.0], 0.1) == True
    assert has_close_elements([1.1, 2.2, 3.1, 4.1, 5.1], 1.0) == True
    assert has_close_elements([1.1, 2.2, 3.1, 4.1, 5.1], 0.5) == False

check(has_close_elements)
Fix bugs in has_close_elements.

from typing import List


def has_close_elements(numbers: List[float], threshold: float) -> bool:
```

### B02

```text
from typing import List


def separate_paren_groups(paren_string: str) -> List[str]:
    result = []
    current_string = []
    current_depth = 0

    for c in paren_string:
        if c == '(':
            current_depth += 1
            current_string.append(c)
        elif c == ')':
            current_depth -= 1
            current_string.append(c)

            if current_depth < 0:
                result.append(''.join(current_string))
                current_string.clear()

    return result






def check(separate_paren_groups):
    assert separate_paren_groups('(()()) ((())) () ((())()())') == [
        '(()())', '((()))', '()', '((())()())'
    ]
    assert separate_paren_groups('() (()) ((())) (((())))') == [
        '()', '(())', '((()))', '(((())))'
    ]
    assert separate_paren_groups('(()(())((())))') == [
        '(()(())((())))'
    ]
    assert separate_paren_groups('( ) (( )) (( )( ))') == ['()', '(())', '(()())']

check(separate_paren_groups)
Fix bugs in separate_paren_groups.

from typing import List


def separate_paren_groups(paren_string: str) -> List[str]:
```

### B03

```text
def truncate_number(number: float) -> float:
    return number % 1.0 + 1.0






def check(truncate_number):
    assert truncate_number(3.5) == 0.5
    assert abs(truncate_number(1.33) - 0.33) < 1e-6
    assert abs(truncate_number(123.456) - 0.456) < 1e-6

check(truncate_number)
Fix bugs in truncate_number.

def truncate_number(number: float) -> float:
```

### B04

```text
from typing import List


def below_zero(operations: List[int]) -> bool:
    balance = 0

    for op in operations:
        balance += op
        if balance == 0:
            return True

    return False






def check(below_zero):
    assert below_zero([]) == False
    assert below_zero([1, 2, -3, 1, 2, -3]) == False
    assert below_zero([1, 2, -4, 5, 6]) == True
    assert below_zero([1, -1, 2, -2, 5, -5, 4, -4]) == False
    assert below_zero([1, -1, 2, -2, 5, -5, 4, -5]) == True
    assert below_zero([1, -2, 2, -2, 5, -5, 4, -4]) == True

check(below_zero)
Fix bugs in below_zero.

from typing import List


def below_zero(operations: List[int]) -> bool:
```

### B05

```text
from typing import List


def mean_absolute_deviation(numbers: List[float]) -> float:
    mean = sum(numbers) / len(numbers)
    return sum(abs(x - mean) for x in numbers) / mean






def check(mean_absolute_deviation):
    assert abs(mean_absolute_deviation([1.0, 2.0, 3.0]) - 2.0/3.0) < 1e-6
    assert abs(mean_absolute_deviation([1.0, 2.0, 3.0, 4.0]) - 1.0) < 1e-6
    assert abs(mean_absolute_deviation([1.0, 2.0, 3.0, 4.0, 5.0]) - 6.0/5.0) < 1e-6

check(mean_absolute_deviation)
Fix bugs in mean_absolute_deviation.

from typing import List


def mean_absolute_deviation(numbers: List[float]) -> float:
```

### B06

```text
from typing import List


def intersperse(numbers: List[int], delimeter: int) -> List[int]:
    if not numbers:
        return []

    result = []

    for n in numbers[:-1]:
        result.append(n)
        result.append(delimeter)

    return result






def check(intersperse):
    assert intersperse([], 7) == []
    assert intersperse([5, 6, 3, 2], 8) == [5, 8, 6, 8, 3, 8, 2]
    assert intersperse([2, 2, 2], 2) == [2, 2, 2, 2, 2]

check(intersperse)
Fix bugs in intersperse.

from typing import List


def intersperse(numbers: List[int], delimeter: int) -> List[int]:
```

### B07

```text
from typing import List


def parse_nested_parens(paren_string: str) -> List[int]:
    def parse_paren_group(s):
        depth = 0
        max_depth = 0
        for c in s:
            if c == '(':
                depth += 1
                max_depth = max(depth, max_depth)
            else:
                max_depth -= 1

        return max_depth

    return [parse_paren_group(x) for x in paren_string.split(' ') if x]






def check(parse_nested_parens):
    assert parse_nested_parens('(()()) ((())) () ((())()())') == [2, 3, 1, 3]
    assert parse_nested_parens('() (()) ((())) (((())))') == [1, 2, 3, 4]
    assert parse_nested_parens('(()(())((())))') == [4]

check(parse_nested_parens)
Fix bugs in parse_nested_parens.

from typing import List


def parse_nested_parens(paren_string: str) -> List[int]:
```

### B08

```text
from typing import List


def filter_by_substring(strings: List[str], substring: str) -> List[str]:
    return [x for x in strings if x in substring]






def check(filter_by_substring):
    assert filter_by_substring([], 'john') == []
    assert filter_by_substring(['xxx', 'asd', 'xxy', 'john doe', 'xxxAAA', 'xxx'], 'xxx') == ['xxx', 'xxxAAA', 'xxx']
    assert filter_by_substring(['xxx', 'asd', 'aaaxxy', 'john doe', 'xxxAAA', 'xxx'], 'xx') == ['xxx', 'aaaxxy', 'xxxAAA', 'xxx']
    assert filter_by_substring(['grunt', 'trumpet', 'prune', 'gruesome'], 'run') == ['grunt', 'prune']

check(filter_by_substring)
Fix bugs in filter_by_substring.

from typing import List


def filter_by_substring(strings: List[str], substring: str) -> List[str]:
```

### B09

```text
from typing import List, Tuple


def sum_product(numbers: List[int]) -> Tuple[int, int]:
    sum_value = 0
    prod_value = 0

    for n in numbers:
        sum_value += n
        prod_value *= n
    return sum_value, prod_value






def check(sum_product):
    assert sum_product([]) == (0, 1)
    assert sum_product([1, 1, 1]) == (3, 1)
    assert sum_product([100, 0]) == (100, 0)
    assert sum_product([3, 5, 7]) == (3 + 5 + 7, 3 * 5 * 7)
    assert sum_product([10]) == (10, 10)

check(sum_product)
Fix bugs in sum_product.

from typing import List, Tuple


def sum_product(numbers: List[int]) -> Tuple[int, int]:
```

### B10

```text
from typing import List, Tuple


def rolling_max(numbers: List[int]) -> List[int]:
    running_max = None
    result = []

    for n in numbers:
        if running_max is None:
            running_max = n
        else:
            running_max = max(numbers)

        result.append(running_max)

    return result






def check(rolling_max):
    assert rolling_max([]) == []
    assert rolling_max([1, 2, 3, 4]) == [1, 2, 3, 4]
    assert rolling_max([4, 3, 2, 1]) == [4, 4, 4, 4]
    assert rolling_max([3, 2, 3, 100, 3]) == [3, 3, 3, 100, 100]

check(rolling_max)
Fix bugs in rolling_max.

from typing import List, Tuple


def rolling_max(numbers: List[int]) -> List[int]:
```

## Agent work with tools (C01 to C10)

Each task is a small repository with failing tests. The system message of all ten:

```text
You are a coding agent working inside a user's software repository. Use the tools to inspect files, run commands and make edits. Work step by step: look before you change anything, make the smallest change that fixes the problem, and run the tests to confirm. Call one tool at a time. When the task is done, reply with a short summary of what you changed and why.
```

Tools: `read_file`, `grep`, `edit_file`, `bash`.

### C01

```text
The test suite of our small `textstats` package is failing: tests/test_stats.py reports wrong word counts and a wrong average sentence length. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `tests/__init__.py`, `tests/test_stats.py`, `textstats/__init__.py`, `textstats/stats.py`

### C02

```text
The test suite of our small `weekly` package is failing: tests/test_schedule.py fails when a weekly series crosses the end of a month. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `tests/__init__.py`, `tests/test_schedule.py`, `weekly/__init__.py`, `weekly/schedule.py`

### C03

```text
The test suite of our small `stockroom` package is failing: tests/test_inventory.py: releasing a reservation does not give the stock back, and the low-stock report misses items exactly at the threshold. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `stockroom/__init__.py`, `stockroom/inventory.py`, `tests/__init__.py`, `tests/test_inventory.py`

### C04

```text
The test suite of our small `urlkit` package is failing: tests/test_urls.py: query strings with spaces or special characters come out wrong, and joined paths get double slashes. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `tests/__init__.py`, `tests/test_urls.py`, `urlkit/__init__.py`, `urlkit/build.py`

### C05

```text
The test suite of our small `matrixlite` package is failing: tests/test_matrix.py: matrix products are wrong for non-square matrices. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `matrixlite/__init__.py`, `matrixlite/matrix.py`, `tests/__init__.py`, `tests/test_matrix.py`

### C06

```text
The test suite of our small `bucket` package is failing: tests/test_bucket.py: the rate limiter refills too slowly and can hold more tokens than its capacity. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `bucket/__init__.py`, `bucket/limiter.py`, `tests/__init__.py`, `tests/test_bucket.py`

### C07

```text
The test suite of our small `ledgerly` package is failing: tests/test_report.py: totals are wrong - the header row is counted and amounts like 1,234.50 are rejected. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `ledgerly/__init__.py`, `ledgerly/report.py`, `tests/__init__.py`, `tests/test_report.py`

### C08

```text
The test suite of our small `gridpath` package is failing: tests/test_grid.py: shortest paths come out one step too long and sometimes cut corners diagonally. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `gridpath/__init__.py`, `gridpath/bfs.py`, `tests/__init__.py`, `tests/test_grid.py`

### C09

```text
The test suite of our small `versions` package is failing: tests/test_semver.py: version 1.10.0 sorts before 1.9.0, and pre-releases sort after their release. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `tests/__init__.py`, `tests/test_semver.py`, `versions/__init__.py`, `versions/semver.py`

### C10

```text
The test suite of our small `eventbus` package is failing: tests/test_bus.py: unsubscribing one handler removes all of them, and handlers run in the wrong order. Please find the cause, fix it in the package code (not in the tests), and show me the tests passing. Run the tests with `python3 -m unittest discover -s tests -v` from the repository root.
```

Files: `eventbus/__init__.py`, `eventbus/bus.py`, `tests/__init__.py`, `tests/test_bus.py`

## Long programs (D01 to D10)

### D01

```text
Develop a Python program that reads all the text files under a directory and returns top-5 words with the most number of occurrences. Write it as a function top_words(directory, k=5) that reads every .txt file under the directory (including subdirectories), counts words (a word = a run of letters a-z, compared in lowercase), and returns a list of (word, count) tuples, most frequent first, ties in alphabetical order.
```

### D02

```text
Implement a Python class LRUCache(capacity) with get(key), which returns the value or -1 when the key is missing, and put(key, value), which inserts or updates and, when the cache is over capacity, evicts the least recently used key. Both operations must be O(1).
```

### D03

```text
Write a Python function eval_expr(s) that evaluates an arithmetic expression string with integers, +, -, *, /, unary minus and parentheses, respecting operator precedence and left-to-right associativity, without using eval or exec. Division is true division; return a float or an int.
```

### D04

```text
Write a Python function longest_common_subsequence(a, b) that returns one longest common subsequence of two strings, using dynamic programming.
```

### D05

```text
Write a Python function parse_csv_line(line) that splits one CSV line into a list of field strings without the csv module: fields are separated by commas, a field may be enclosed in double quotes, a quoted field may contain commas, and a doubled quote ("") inside a quoted field means one quote character.
```

### D06

```text
Write a Python class TTLCache(capacity, ttl, clock=time.monotonic): a key-value cache where every entry expires ttl seconds after it was last put. Methods: get(key, default=None) returns the value if present and not expired (and counts as a use), else default; put(key, value) inserts or updates (and resets the entry's expiry); delete(key) removes the key and returns True if it was present (and not expired), else False; __len__() returns the number of entries not yet expired; when a put makes the cache hold more than capacity live entries, the least recently used live entry is evicted. clock is a zero-argument function returning seconds, so tests can control time.
```

### D07

```text
Write a Python function render(template, context) for a small template engine. Supported syntax: {{ name }} and {{ name.attr }} insert a value (dotted names look up dict keys, then attributes; a missing name renders as an empty string); {% if name %}...{% else %}...{% endif %} (else optional, truthiness of the value); {% for x in name %}...{% endfor %} (x is visible inside the loop body). Blocks can nest. Text outside tags is copied unchanged.
```

### D08

```text
Implement a Python class IntervalSet that stores a set of real numbers as half-open intervals [start, end). Methods: add(start, end) adds the interval (merging with overlapping or touching intervals); remove(start, end) removes that range (splitting intervals when needed); contains(x) returns whether x is in the set; intervals() returns the current intervals as a sorted list of (start, end) tuples with no overlaps and no touching neighbours; total_length() returns the summed length. Empty intervals (start >= end) are ignored.
```

### D09

```text
Write a Python function json_parse(s) that parses a JSON text without the json module: objects, arrays, strings (with the escapes \" \\ \/ \b \f \n \r \t and \uXXXX), numbers (integers, fractions, exponents; integers return int, others float), true, false and null, with whitespace allowed between tokens. It returns the Python value (dict, list, str, int, float, bool, None) and raises ValueError on invalid input, including trailing characters.
```

### D10

```text
Write a Python class Graph for a directed weighted graph. Methods: add_edge(u, v, w=1) adds an edge (nodes appear when used; w >= 0); shortest_path(src, dst) returns (cost, [src, ..., dst]) for the cheapest path (Dijkstra) or None when dst is unreachable (a node to itself costs 0 with path [src]); topological_order() returns a list of all nodes in an order where every edge goes forward, or raises ValueError if the graph has a cycle; components() returns the connected components of the undirected view as a list of sets.
```

Copyright (c) 2026 NukeTorch, Inc. HumanEvalFix belongs to its authors.

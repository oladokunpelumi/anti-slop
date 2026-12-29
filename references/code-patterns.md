# Code Patterns — `CODE` only

Apply only to scripts, functions, snippets, code comments. Read the code and the surrounding comments together.

---

## 1. Obvious Over-Commenting 🟡 Moderate

Comments that restate exactly what the code says.

**Flag examples:**
```python
# Increment i by 1
i += 1

# Return the result
return result

# Create a new list
items = []

# Loop through the items
for item in items:
    print(item)
```

**Rule:** Comments should explain *why*, not *what*. If the code is readable, the comment is redundant.

**Fix:** Delete the comment, or rewrite it to explain the reason — "iterate in reverse to safely delete during traversal."

---

## 2. Enterprise Abstraction for Simple Tasks 🔴 Critical

A factory class, abstract base, or interface hierarchy for a problem that needed a function. AI defaults to enterprise patterns regardless of scale.

**Detection:** Count layers of abstraction. If a task that could be 10 lines has a class hierarchy, a config object, and a factory method — flag.

**Example flag:**
```python
class StringReverserFactory:
    def create_reverser(self) -> StringReverser:
        return DefaultStringReverser()

class StringReverser(ABC):
    @abstractmethod
    def reverse(self, s: str) -> str: ...

class DefaultStringReverser(StringReverser):
    def reverse(self, s: str) -> str:
        return s[::-1]
```

**Fix:**
```python
def reverse(s: str) -> str:
    return s[::-1]
```

---

## 3. Placeholder Variable Names 🟡 Moderate

`myVariable`, `someValue`, `temp`, `data`, `result`, `item` used as non-trivial identifiers in code presented as production-ready.

**Not slop:** Minimal examples demonstrating syntax, where placeholder names are clearer than fake-domain-specific names.

**Detection:** If the code is presented as a solution or reference implementation and uses generic identifiers, flag.

**Fix:** Name variables for what they hold — `user_id`, `parsed_response`, `failed_attempts`.

---

## 4. Empty Exception Handling 🟡 Moderate

Catching exceptions with no meaningful handling logic.

**Flag examples:**
```python
try:
    do_something()
except Exception as e:
    print("An error occurred")  # no recovery, no re-raise, no logging
```

```javascript
try {
    doSomething();
} catch (e) {
    console.log(e); // and nothing else
}
```

**Rule:** An exception handler that only logs and exits is worse than no handler — it hides the stack trace and creates false confidence.

**Fix:** Either handle the exception meaningfully (recover, retry, fall back) or let it propagate.

---

## 5. The Unused Import Cluster 🟡 Moderate

Importing libraries that are never used in the code, or importing four modules when one is needed.

**Detection:** Any import without a corresponding call below it.

**Fix:** Delete unused imports. Keep what's actually called.

---

## 6. The Comment Essay 🟡 Moderate

A 6–8 line block comment explaining what a 3-line function does.

If the function needs that much explanation, refactor it. If it doesn't, don't write the essay.

**Threshold:** Any comment block longer than the function it describes.

**Fix:** Either rewrite the function to be self-explaining, or replace the comment with a one-liner that captures intent.

---

## 7. Boilerplate Filler Functions 🟢 Minor

Functions that exist only to call one other function with no transformation.

```python
def process_data(data):
    return handle_data(data)
```

**Fix:** Inline the call. Delete the wrapper.

**Exception:** Wrappers that exist for testability, dependency injection, or stable API surfaces are not slop.

---

## 8. Defensive Validation for Internal Functions 🟡 Moderate

Type checks, null checks, and assertion stacks at the top of every internal function — even when the caller is the same module and types are guaranteed.

**Flag example:**
```python
def add(a: int, b: int) -> int:
    if a is None:
        raise ValueError("a cannot be None")
    if b is None:
        raise ValueError("b cannot be None")
    if not isinstance(a, int):
        raise TypeError("a must be int")
    if not isinstance(b, int):
        raise TypeError("b must be int")
    return a + b
```

**Not slop:** Validation at trust boundaries — public APIs, user input, external data.

**Fix:** Trust your own module. Validate at the boundary, not internally.

---

## 9. Apologetic Comment Headers 🟢 Minor

```python
# This function is responsible for handling the processing
# of the data that comes from the user input
def process(data):
    ...
```

The comment restates the function name in prose.

**Fix:** Either delete the comment or replace with intent: `# Strips and normalizes whitespace before storing.`

---

## 10. Premature Generalization 🟡 Moderate

Code written for hypothetical future cases that don't exist. Five parameters where one is needed. Configuration objects for a one-call function. Plugin systems for a single use case.

**Detection:** Read the call sites. If the code is more general than its actual usage, flag.

**Fix:** Code for the cases that exist. Generalize when the second case shows up.

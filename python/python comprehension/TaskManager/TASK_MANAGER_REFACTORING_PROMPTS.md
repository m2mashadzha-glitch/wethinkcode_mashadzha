# Python Task Manager: Refactoring and Test-First Prompt Library

This file collects prompts that are useful when improving code readability, refactoring responsibly, and keeping tests in place before code changes.

---

## 1. Refactoring Prompts

### Prompt 1: Code Readability Improvement

```python
I want to make this Python code more readable and maintainable. Please help me by:
1. Identifying parts that are difficult to understand
2. Suggesting better variable and function names
3. Recommending ways to break down complex sections
4. Pointing out any inconsistent style or formatting issues

```python
[paste code here]
```

Language/Framework: Python
Team coding standards: snake_case functions and variables, clear names, short functions, and simple logic flow
```

### Example use in this project

This is useful for:

- `TaskManager.update_task_status()`
- `TaskStorage.load()` and `save()`
- `Task` methods like `mark_as_done()` and `is_overdue()`
- any long CLI branch logic in `cli.py`

### What good refactoring feedback should do

- highlight difficult logic paths
- suggest clearer names like `get_tasks_by_status` instead of vague names
- identify duplicated code in storage or stats logic
- point out where helper methods could simplify nested conditions

---

### Prompt 2: Function Refactoring

```python
I have a Python function that I think is doing too much. Please help me refactor it by:
1. Identifying the different responsibilities this function has
2. Suggesting how to break it into smaller, focused functions
3. Improving the organization and flow of the code
4. Pointing out any other issues you notice

```python
[paste function here]
```

What this function should do: [Brief description of intended purpose]
```

### Example in this project

This is useful for refactoring long methods such as:

- `TaskManager.get_statistics()`
- `TaskStorage.load()`
- CLI command handling blocks in `cli.py`

### Refactoring principles to keep in mind

- one function should have one primary responsibility
- extract validation into helper functions
- isolate persistence concerns from business logic
- keep the public API recognizable and stable

---

### Prompt 3: Code Duplication Detection

```python
I suspect there might be repeated patterns in this Python code that could be consolidated. Please help me by:
1. Identifying similar code segments that appear multiple times
2. Suggesting ways to eliminate the duplication (helper functions, loops, utilities)
3. Showing me what the refactored code could look like
4. Explaining the benefits of the suggested changes

```python
[paste code with potential duplication]
```
```

### Example duplicated patterns in this project

Common duplication opportunities include:

- repeated status and priority validation logic
- repeated conversion from string to `TaskStatus` or `TaskPriority`
- repeated task-update patterns across storage methods
- repeated date parsing checks across CLI and manager logic

---

## 2. Breaking Down Complex Functions

### Prompt 1: Function Responsibility Analysis

```python
I have a complex Python function that I'd like to refactor by breaking it down into smaller functions:

```python
[paste complex function here]
```

Please:
1. Identify the distinct responsibilities/concerns in this function
2. Suggest a decomposition strategy with smaller functions
3. Show which parts of the original code would move to each new function
4. Provide a refactored version with the main function delegating to the smaller functions
```

### Useful for this project

Potential targets:

- `get_statistics()`
- task creation flow in `TaskManager.create_task()`
- CLI command dispatch logic in `main()`

---

### Prompt 2: Single-Responsibility Extraction

```python
I'd like to extract a single responsibility from this complex Python function:

```python
[paste complex function here]
```

Specifically, I want to extract the logic that handles:
[validation / date parsing / persistence / filtering / statistics]

Please:
1. Identify all code related to this responsibility
2. Create a new function that encapsulates just this responsibility
3. Show how to modify the original function to call the new function
4. Suggest an appropriate name and parameters for the extracted function
```

---

### Prompt 3: Conditional Logic Simplification

```python
This Python function contains complex conditional logic that I want to simplify:

```python
[paste function with complex conditionals]
```

Please:
1. Identify the different logical paths through the conditionals
2. Extract each conditional branch into a separate named function
3. Suggest a pattern or structure that could replace the conditionals
4. Provide a refactored version with simplified logic in the main function
```

---

## 3. Improving Code Readability

### Prompt 1: Variable and Function Naming Enhancement

```python
Please improve the readability of this Python code by enhancing variable and function names:

```python
[paste code with poor naming here]
```

Guidelines:
1. Replace single-letter or cryptic variable names with descriptive ones
2. Ensure function names clearly describe their purpose and behavior
3. Use consistent naming conventions
4. Preserve the code's functionality exactly
5. Explain your naming choices and any patterns you've applied
```

### Prompt 2: Comment and Documentation Addition

```python
I need to improve this code's readability by adding appropriate comments and documentation:

```python
[paste poorly documented code here]
```

Please:
1. Add a clear function/method description comment that explains purpose, inputs, and outputs
2. Add comments for complex or non-obvious code sections
3. Document any assumptions, edge cases, or limitations
4. Explain any algorithms or business rules implemented
5. Don't add obvious comments that just repeat what the code clearly says
6. Use the standard comment style for Python
```

### Prompt 3: Code Structure Improvement

```python
Please improve the readability of this Python code by enhancing its structure and formatting:

```python
[paste poorly structured code here]
```

Specifically:
1. Apply consistent indentation and spacing
2. Break up long expressions into more readable parts with appropriate variable names
3. Extract complex conditions into well-named boolean variables
4. Reduce nesting levels where possible
5. Add line breaks to separate logical sections
6. Replace magic numbers with named constants
7. Ensure the functionality remains exactly the same
```

---

## 4. Important Test-First Reminder

Before refactoring, remember the guidance from the testing use case:

- write or review tests first
- cover the core behaviors that matter
- confirm edge cases before changing logic
- do not refactor without tests that validate the current behavior

This is especially important in the Task Manager project because many operations are state-based and data-persistent.

### Useful test-first prompt

```python
I want to refactor this Python code safely. Before changing behavior, please help me:
1. Identify what behaviors the current code must preserve
2. Suggest the most important tests to write first
3. Ask me about edge cases I should cover before refactoring
4. Help me prioritize which tests matter most
5. Review my plan to make sure I am not changing behavior accidentally
```

---

## 5. Refactoring Pitfalls to Watch For

### Pitfall: trying to fix everything at once
**Solution:** Focus on one type of improvement at a time: readability, then decomposition, then duplication.

### Pitfall: making changes without understanding them
**Solution:** Ask the AI to explain why each change helps and what behavior is preserved.

### Pitfall: overlooking test requirements
**Solution:** Keep tests in place before and during refactoring.

### Pitfall: accepting all AI suggestions
**Solution:** Evaluate each suggestion critically and apply only what fits the project’s intent.

---

## 6. Python-specific suggestions for this project

When refactoring the Task Manager code, good improvements often include:

- converting repeated validation logic into helper methods
- managing status conversion in one place
- centralizing task-date parsing
- reducing nested `if` branches in `main()`
- making storage behaviors easier to test and reason about

The project is small enough that refactoring can be done in small steps without excessive risk, as long as tests and behavior remain the focus.

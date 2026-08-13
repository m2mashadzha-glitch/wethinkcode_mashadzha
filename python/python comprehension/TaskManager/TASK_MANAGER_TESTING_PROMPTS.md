# Python Task Manager: Testing Prompt Library

This file collects practical prompt templates for learning and improving test writing in Python, using the Task Manager project as the context.

---

## 1. Behavior Analysis Questions

```python
I'm learning how to test this Python function, and I want to understand what behaviors I should test:

```python
[paste function code]
```

Rather than generating tests for me, please:
1. Ask me questions about what I think this function does
2. After I answer, help identify any behaviors I missed
3. Ask me what edge cases I think should be tested
4. Help me identify additional edge cases I didn't think of
5. Ask me which test I should write first and why
```

### Example use in the Task Manager project

This works well for functions such as:

- `create_task()` in `task_manager.py`
- `update_task_status()`
- `add_tag_to_task()`
- `is_overdue()` in `models.py`
- `get_statistics()`

### Good follow-up questions to ask yourself

- What does the function expect as input?
- What is the happy path?
- What happens when input is invalid?
- Are there any state transitions that matter?
- What should the function do when the task does not exist?

---

## 2. Test Planning Guidance

```python
I'm learning to write tests for this Python code:

```python
[paste code]
```

Instead of writing tests for me, please:
1. Help me create a testing plan by asking me questions
2. For each behavior I identify, ask me how I would test it
3. If I miss something important, give me hints rather than answers
4. For each edge case we identify, ask me what I expect to happen
5. Help me create a checklist of tests I should write, organized by priority
```

### Example planning checklist for Task Manager

Priority 1:
- creating a valid task
- updating task status to `done`
- rejecting invalid priority or date inputs
- deleting a missing task

Priority 2:
- filtering tasks by status
- filtering tasks by priority
- overdue detection
- tag addition and removal

Priority 3:
- statistics calculations for empty and populated collections
- persistence behavior after save/load
- date parsing edge cases

---

## 3. Improving a Single Test

### Prompt 1: Single Test Enhancement

```python
I wrote this test for the following Python function:

Function:
```python
[paste function code]
```

My test:
```python
[paste your test]
```

Instead of rewriting it for me, please:
1. Ask me questions about what my test is trying to verify
2. Help me identify if my test is checking behavior or implementation details
3. Suggest how I could make the test's purpose clearer
4. Ask me what edge cases my test might be missing
5. Guide me in improving my assertions to be more precise
```

### Example in the Task Manager project

You could apply this to:

```python
def test_create_task_2():
    storage_mock = Mock()
    storage_mock.add_task.return_value = "task_id_1"
    task_manager = TaskManager()
    task_manager.storage = storage_mock

    task_id = task_manager.create_task(
        title="Test Task",
        description="Test Description",
        priority_value=1
    )

    assert task_id == "task_id_1"
```

A better test may ask:

- Does the test verify the returned ID only, or the task object itself?
- Did we verify priority conversion and due date handling?
- Did we check that no invalid state is created?

---

### Prompt 2: Learning From Test Examples

```python
I'm trying to understand how to better test this Python function:

```python
[paste function code]
```

I've written this basic test:
```python
[paste your test]
```

Please:
1. Explain the principles of a good test for this type of function
2. Show me ONE example of a better test with comments explaining why it's better
3. Ask me questions about how I would improve my test based on this example
4. Challenge me to identify what edge cases I should add
5. Guide me in writing more precise assertions
```

### Example principles for good Python tests

- Test one behavior at a time
- Assert the external behavior, not internal implementation details
- Keep names descriptive
- Check edge cases explicitly
- Prefer clear, readable assertions
- Use the smallest realistic setup

---

## 4. Learning Test-Driven Development

### Prompt 1: Guided TDD Practice

```python
I want to learn Test-Driven Development for this feature:

[Describe the feature you want to implement]

Instead of writing code and tests for me, please:
1. Ask me what I think the first test should be and why
2. Give me feedback on my proposed test
3. After I write the test, ask me what minimal code would make it pass
4. Once I've implemented the code, guide me on what test to add next
5. Help me understand when it's time to refactor vs. add new functionality
```

### Example TDD flow for Task Manager

Feature: overdue tasks list

1. Write a failing test for a task due in the past and not done
2. Confirm the expected result is included in `get_overdue_tasks()`
3. Add the minimal logic to support overdue detection
4. Add another test for tasks with due dates in the future
5. Refactor only if the logic becomes unclear or duplicated

---

### Prompt 2: TDD Code Review Guidance

```python
I've been practicing TDD and wrote these tests and implementation:

Tests:
```python
[paste your tests]
```

Implementation:
```python
[paste your code]
```

Please:
1. Ask me to explain my TDD process and what order I wrote things in
2. Help me identify if I truly followed TDD principles
3. Ask questions about tests I might have skipped
4. Guide me on opportunities for refactoring
5. Help me recognize if my implementation does more than needed for the tests
```

### Example TDD reflection questions

- Did I write the smallest failing test first?
- Did I avoid implementing more than the test required?
- Did I add tests for edge cases before or after writing the happy path?
- Did I refactor only after the behavior was validated?

---

## 5. Suggested Review Questions for Task Manager Tests

When using these prompts on this project, ask yourself:

- What is the expected behavior of this function?
- What inputs are valid vs invalid?
- What should happen when the task is missing?
- Which values are converted from strings to enums?
- What edge cases exist around dates, tags, and priorities?
- Which test should be written first to validate the core behavior?

---

## 6. Best Practices for Learning Through Testing Prompts

- Do not ask the AI to give you all tests immediately.
- Start by describing what you believe the function does.
- Identify edge cases before asking for hints.
- Write the first test based on the most important behavior.
- Review whether the test checks behavior rather than implementation details.
- Reflect on what each test proves and what it misses.

These prompts help build the habit of thinking like a tester, not just a code generator.

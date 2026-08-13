# Python Task Manager: Debugging Prompt Library

This file collects practical debugging prompts tailored to Python and to the Task Manager project. These prompts are useful when you need to understand failures, diagnose root causes, improve performance, or verify solutions before changing code.

---

## 1. Error Message Translation

```python
I need help understanding this error message from my Python application.

Here's the complete error message and stack trace:

[paste full error message and stack trace or log file]

My application context:
- This happened when I was trying to [action that triggered the error]
- The application is a Python CLI task manager
- I'm using Python [version] on [OS]

Could you:
1. Explain what this error means in simple, non-technical terms
2. Identify the most relevant lines in the stack trace (which ones actually point to my code)
3. List 2-3 of the most likely causes based on this type of error
4. Suggest what specific information I should look for in my code
5. Provide a step-by-step debugging approach I could follow

I'm particularly unfamiliar with [specific technology or concept] mentioned in the error, so extra explanation there would help.
```

### Example usage in this project

This is useful when a CLI command fails, for example:

- invalid date format during task creation
- `TaskStatus` conversion errors
- `KeyError` or missing task ID during update
- JSON serialization or loading issues in `storage.py`

### What to include for better results

- full traceback
- exact CLI command that triggered the error
- the file and function where the failure occurs
- the current task data in `tasks.json` if relevant

---

## 2. Root Cause Analysis

```python
I need help diagnosing the root cause of an error in my Python project.

Here's the error and stack trace:

[paste complete error and stack trace or log file]

Here are the relevant code snippets from files mentioned in the stack trace:

File: cli.py
[code snippet from file]

File: task_manager.py
[code snippet from file]

File: storage.py
[code snippet from file]

Additional context:
- This error occurs when [specific scenario or user action]
- It happens [consistently/intermittently]
- I've already tried [mention any debugging steps already taken]
- These files interact by [brief explanation of how the CLI calls the manager and storage layer]

Could you please:
1. Identify the likely root cause (not just the symptoms)
2. Explain the chain of events leading to this error
3. Suggest 2-3 specific code changes that might fix the issue
4. Recommend tests I could write to verify the fix
5. Explain any patterns or anti-patterns you notice that might cause similar problems elsewhere
6. Suggest debugging tools or techniques specific to this type of error

I'm most confused about [specific aspect of the error or code], so detailed explanation there would be helpful.
```

### Example root-cause focus for Task Manager

Examples:

- `create_task()` receives invalid date format and returns `None`
- `update_task_status()` crashes when `new_status_value` is not a valid enum value
- storage reload fails when `tasks.json` contains invalid JSON or mismatched fields
- task deletion or lookup by ID fails due to bad dictionary keys

### Good debugging path

1. Confirm the exact failing command
2. Trace from CLI to `TaskManager` to `TaskStorage`
3. Check enum conversion and validation logic
4. Check whether the data file state is valid
5. Add a focused test before fixing

---

## 3. Dependency and Version Tracing

```python
I'm debugging an error that appears to be related to dependencies in my Python project.

Here's the error message:

[paste error message and relevant parts of the stack trace]

My project's environment:
- Operating System: [OS name and version]
- Python Version: [python and version]
- Project type: Python CLI application
- Package manager: pip / venv / conda

Key dependencies from my environment:
[requirements.txt or package list snippet]

Recent changes:
- Recently [updated/installed/removed] these packages: [list of recent dependency changes]
- Last working version was: [previous working state if known]
- The error started after [specific change or update if known]

Could you:
1. Identify if this is a known issue with any of these dependencies
2. Detect any version conflicts or compatibility issues
3. Explain what's happening at the dependency level
4. Suggest specific version combinations that would resolve the issue
5. Recommend a strategy for updating dependencies without breaking changes
6. Provide commands I should run to fix or diagnose further

I've searched for solutions and found [mention any resources or solutions already discovered], but they didn't resolve my issue because [reason previous solutions didn't work].
```

### Example in this project

This project is intentionally built with the Python standard library, so dependency issues are usually minimal. The prompt is still useful for:

- adding a new library later
- environmental drift across machines
- interpreter versus venv mismatch
- package installation problems during local setup

---

## 4. Performance Bottlenecks

### Prompt 1: Slow Code Analysis

```python
I have a piece of Python code that's running slowly. I'd like to understand why and how to improve it.

Here's the slow-performing code:

[paste your code here]

Context about the issue:
- What this code is supposed to do: [brief explanation of purpose]
- Typical input size/data: [describe the data size, like "processing 1,000 tasks"]
- Current performance: [describe how slow it is, like "takes about 20 seconds to run"]
- Environment: [Python version, hardware, and runtime context]

Could you please:
1. Explain in simple terms why this code might be slow
2. Identify the specific operations or patterns that are likely causing the slowdown
3. Suggest 2-3 specific improvements I could make
4. Explain the performance concepts I should learn to avoid similar issues in the future
5. If there are any tools or techniques I could use to measure the actual bottlenecks, please suggest them

I'm particularly interested in learning the underlying performance concepts, not just getting a quick fix.
```

### Prompt 2: Memory Usage Optimization

```python
My Python application is using too much memory and sometimes crashes with out-of-memory errors. I'd like to understand why and how to fix it.

Here's the code that I suspect is causing memory issues:

[paste your code here]

Additional context:
- Application type: Python CLI or data processing script
- When the issue occurs: [example: after processing many tasks or multiple files]
- Error message (if any): [paste any error messages]
- Memory limit in my environment: [e.g., 8GB RAM]
- Python version: [version]

Could you please:
1. Explain in simple terms what might be causing the high memory usage
2. Identify specific memory-intensive operations or potential memory leaks
3. Suggest 2-3 practical ways to reduce memory consumption
4. Recommend any tools I could use to profile memory usage
5. Explain the memory management concepts I should understand for Python

I want to both fix this issue and learn how to write more memory-efficient code in the future.
```

### Prompt 3: Slow Database Query Analysis

```python
I have a database query that's running very slowly. I'd like to understand why and how to optimize it.

Here's the slow query:

[paste your query here]

Database context:
- Database type: [SQLite, PostgreSQL, MySQL, etc.]
- Table sizes: [approximate number of rows in relevant tables]
- Table structure: [key columns and data types]
- Existing indexes (if known): [any indexes you're aware of]
- When the slowness occurs: [all the time or only with certain parameters]
- Approximate execution time: [how long the query takes to run]

Could you please:
1. Explain in simple terms why this query might be slow
2. Identify specific parts of the query that are likely causing performance issues
3. Suggest improvements to make the query faster (query rewrites and indexes)
4. Explain the database concepts I should learn to write better queries
5. Suggest how I could measure the query performance before and after changes

I'm a junior developer, so explanations about the underlying database concepts would be very helpful.
```

---

## 5. Verification and Critical Thinking

### Prompt 1: Collaborative Solution Verification

```python
I'd like to verify a solution you've suggested before implementing it. Let me share both the solution and my current understanding of how to test it.

The solution you provided:
[paste AI's suggested code or explanation]

My understanding of this solution:
- What I think it does: [Your explanation of how the solution works]
- How I think it fixes the original problem: [Your understanding of why it addresses the issue]

My ideas for testing this solution:
- Test cases I'm considering: [List 2-3 test cases you've thought of]
- Edge cases I'm concerned about: [Any edge cases you can think of]
- Parts I'm unsure how to test: [Mention any aspects you're not sure how to verify]

Could you please:
1. Confirm if my understanding is accurate or correct any misconceptions
2. Evaluate my proposed test cases and suggest improvements
3. Recommend additional edge cases I might have missed
4. Provide a simple verification plan that would help ensure this solution works properly
5. Highlight any assumptions in the solution that might not be obvious to me

My environment/constraints:
[Describe relevant details about your system, versions, etc.]

I want to learn how to properly verify solutions, not just implement them blindly.
```

### Prompt 2: Learning Through Alternative Approaches

```python
You suggested this approach to solve my problem:
[paste AI's suggested solution]

I'd like to explore alternative approaches to deepen my understanding. Here are my thoughts:

My understanding of the current solution:
- How it works: [Your explanation of the suggested approach]
- Pros: [What you think are advantages of this solution]
- Cons: [Any disadvantages or concerns you see]

Alternative ideas I'm considering:
- Idea 1: [Your own alternative approach if you have one]
- Idea 2: [Another approach if you have one, or just write "I don't have other ideas yet"]

Could you please:
1. Let me know if my understanding of the original solution is accurate
2. Provide 2-3 different approaches to solve the same problem
3. Compare all approaches (including mine if applicable) in terms of:
   - Performance considerations
   - Code readability and maintainability
   - Scalability for future extensions
   - Typical situations where each approach shines
4. Explain the principles or patterns behind each approach so I can learn when to apply them in the future

I'm not just looking for the "best" solution, but to understand the trade-offs and reasoning behind different approaches.
```

### Prompt 3: Developing a Critical Eye

```python
I want to develop my critical thinking skills by analyzing a solution together. Let's examine this solution you provided:

[paste AI's suggested solution]

My initial assessment:
- Strengths I see: [What you think is good about the solution]
- Concerns I have: [Any aspects you're unsure about]
- Questions that came to mind: [1-2 specific questions you have]

Could we collaborate on a critical review where:
1. You confirm or correct my initial assessment
2. We identify potential weaknesses in this solution that I might have missed
3. We consider what assumptions this code makes about:
   - The environment it runs in
   - The input data
   - Error handling expectations
   - Performance requirements
4. We discuss how maintainable this solution would be if:
   - Requirements change slightly in the future
   - The codebase scales significantly
   - Another developer needs to modify it without context
5. You suggest improvements that would address the biggest concerns

I'm trying to develop the skill of critically evaluating solutions before implementing them. Explaining your thought process would help me learn this skill better.
```

---

## 6. Best Practices for Using These Prompts

- Always include the full error message, stack trace, and the exact code path involved.
- Share the relevant code and file context rather than only the error text.
- Be specific about the scenario and what you have already tried.
- Ask for explanation first, then ask for fixes.
- Use the AI to deepen understanding rather than to blindly accept a solution.
- Verify any code change with a focused test or reproduction.

---

## 7. Practical Reminder for the Task Manager Project

When debugging this project, the most useful prompt patterns are:

- error message translation for CLI and logic failures
- root cause analysis across `cli.py`, `task_manager.py`, and `storage.py`
- verification prompts before implementing fixes
- performance prompts when task or storage logic scales up

This keeps debugging focused on the actual cause instead of guessing.

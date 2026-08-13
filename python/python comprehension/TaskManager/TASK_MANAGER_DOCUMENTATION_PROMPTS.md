# Python Task Manager: Documentation and AI Prompt Practice

## 1. Code Documentation Generation

### Prompt 1: Comprehensive Function Documentation

```python
Please create comprehensive code comments for this Python function using Google-style docstrings.

```python
from datetime import datetime


def calculate_task_score(task):
    """Calculate a priority score for a task based on multiple factors."""
    priority_weights = {
        TaskPriority.LOW: 1,
        TaskPriority.MEDIUM: 2,
        TaskPriority.HIGH: 4,
        TaskPriority.URGENT: 6
    }

    score = priority_weights.get(task.priority, 0) * 10

    if task.due_date:
        days_until_due = (task.due_date - datetime.now()).days
        if days_until_due < 0:
            score += 35
        elif days_until_due == 0:
            score += 20
        elif days_until_due <= 2:
            score += 15
        elif days_until_due <= 7:
            score += 10

    if task.status == TaskStatus.DONE:
        score -= 50
    elif task.status == TaskStatus.REVIEW:
        score -= 15

    if any(tag in ["blocker", "critical", "urgent"] for tag in task.tags):
        score += 8

    days_since_update = (datetime.now() - task.updated_at).days
    if days_since_update < 1:
        score += 5

    return score
```

The documentation should include:
1. A clear description of what the function does
2. All parameters with types and descriptions
3. Return value with type and description
4. Any exceptions or errors that might be thrown
5. Example usage
6. Important notes or edge cases developers should be aware of
```

### Example generated docstring

```python
from datetime import datetime


def calculate_task_score(task):
    """Calculate the urgency score for a task.

    The score combines several signals to rank tasks by importance. It is
    designed to help a task dashboard or task prioritization view decide which
    tasks should appear first.

    Args:
        task (Task): The task whose priority score is being calculated.

    Returns:
        int: A weighted score where higher values indicate higher urgency.

    Raises:
        AttributeError: If the provided object does not have the expected task
            attributes such as priority, due_date, status, tags, or updated_at.

    Example:
        >>> task = Task("Finish report", priority=TaskPriority.HIGH)
        >>> task.due_date = datetime.now()
        >>> score = calculate_task_score(task)
        >>> isinstance(score, int)
        True

    Notes:
        - Completed tasks are heavily penalized to keep them from appearing at the
          top of an active priority list.
        - Overdue tasks receive a strong boost because they need attention.
        - Tasks with blocker or urgent tags gain extra weight.
        - The function uses the current time when evaluating due dates and recency.
    """
    priority_weights = {
        TaskPriority.LOW: 1,
        TaskPriority.MEDIUM: 2,
        TaskPriority.HIGH: 4,
        TaskPriority.URGENT: 6
    }

    score = priority_weights.get(task.priority, 0) * 10

    if task.due_date:
        days_until_due = (task.due_date - datetime.now()).days
        if days_until_due < 0:
            score += 35
        elif days_until_due == 0:
            score += 20
        elif days_until_due <= 2:
            score += 15
        elif days_until_due <= 7:
            score += 10

    if task.status == TaskStatus.DONE:
        score -= 50
    elif task.status == TaskStatus.REVIEW:
        score -= 15

    if any(tag in ["blocker", "critical", "urgent"] for tag in task.tags):
        score += 8

    days_since_update = (datetime.now() - task.updated_at).days
    if days_since_update < 1:
        score += 5

    return score
```

---

### Prompt 2: Intent and Logic Explanation

```python
I need help documenting the intent and logic behind this Python code. Please:

```python
from task_manager import TaskManager
from models import TaskPriority, TaskStatus

def update_task_status(task_id, new_status_value):
    task_manager = TaskManager()
    new_status = TaskStatus(new_status_value)

    if new_status == TaskStatus.DONE:
        task = task_manager.storage.get_task(task_id)
        if task:
            task.mark_as_done()
            task_manager.storage.save()
            return True
    else:
        return task_manager.storage.update_task(task_id, status=new_status)
```

1. Explain what this code is trying to accomplish at a high level
2. Break down the logic step-by-step
3. Identify assumptions or edge cases in the implementation
4. Suggest inline comments for complex parts
5. Note any potential improvements while preserving the original behavior
```

### Explanation of intent and logic

This code updates the state of a task. At a high level, it ensures that a task can move between workflow states such as `todo`, `in_progress`, `review`, and `done`.

Step by step:

1. A `TaskManager` instance is created.
2. The raw status string is converted into a `TaskStatus` enum.
3. If the requested status is `DONE`, the code locates the task and calls `mark_as_done()`.
4. `mark_as_done()` sets `status` to `DONE`, records `completed_at`, and refreshes `updated_at`.
5. The task is saved immediately.
6. If the status is not `DONE`, the code uses `storage.update_task()` to modify the status.

Assumptions and edge cases:

- The task ID must exist in storage.
- Only valid `TaskStatus` values are accepted.
- A task marked as done gets completion timestamps.
- Non-complete status updates do not automatically track completion time.

Suggested inline comments:

```python
# Convert user input into a validated enum so task states are consistent.
new_status = TaskStatus(new_status_value)

# Done tasks are treated specially because they receive completion metadata.
if new_status == TaskStatus.DONE:
    task = task_manager.storage.get_task(task_id)
    if task:
        task.mark_as_done()
        task_manager.storage.save()
        return True
```

---

### Prompt 3: Documentation Style Conversion

```python
Please convert this Python documentation to Google-style docstrings while preserving all original meaning.

Original documentation:
"""A method that adds a new task to the project."""

Target style: Google style
Language: Python

Please ensure all information from the original is preserved while following the conventions of the target style.
```

### Example Google-style docstring

```python
def create_task(self, title, description="", priority_value=2,
               due_date_str=None, tags=None):
    """Create and persist a new task.

    Args:
        title (str): The display title of the task.
        description (str, optional): A longer description of the task.
        priority_value (int, optional): The task priority as an integer from 1 to 4.
        due_date_str (str, optional): A date string in YYYY-MM-DD format.
        tags (list[str] | None, optional): Optional list of tag strings to attach to the task.

    Returns:
        str | None: The generated task ID if the task was created successfully,
        otherwise None if the date format is invalid.

    Raises:
        ValueError: Raised indirectly when the priority value cannot be converted
            into a valid TaskPriority enum value.

    Notes:
        The task is created with the default status of TODO unless updated later.
    """
```

---

## 2. API Documentation

### Prompt 1: Endpoint Documentation Generation

```python
Please create comprehensive documentation for this Python CLI endpoint pattern.

Endpoint: CLI command: create task

Implementation code:
```python
if args.command == "create":
    tags = [tag.strip() for tag in args.tags.split(",")] if args.tags else []
    task_id = task_manager.create_task(
        args.title,
        args.description,
        args.priority,
        args.due,
        tags
    )
    if task_id:
        print(f"Created task with ID: {task_id}")
```

Please include:
1. A clear description of the endpoint's purpose
2. Request parameters and their types
3. Response format with status messages
4. Authentication requirements
5. Potential error responses
6. At least 2 example requests with their responses
7. Any special considerations
```

### Example endpoint documentation

```markdown
## Create Task CLI Command

Creates a new task in the task manager system.

### Command

```bash
python cli.py create "Task Title" --description "Task description" --priority 2 --due "2024-01-31" --tags "tag1,tag2"
```

### Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| title | string | Yes | Task title |
| description | string | No | Task description |
| priority | int | No | Priority from 1-4 |
| due | string | No | Due date in YYYY-MM-DD format |
| tags | string | No | Comma-separated list of tags |

### Response

- Success: prints `Created task with ID: <task_id>`
- Failure: prints nothing beyond the validation error if invalid date input is passed

### Errors

- Invalid date format: prints `Invalid date format. Use YYYY-MM-DD`
- Missing required title: CLI argument parsing prevents execution

### Example Requests

```bash
python cli.py create "Buy groceries" --priority 2
```

Output:

```text
Created task with ID: <generated-task-id>
```

```bash
python cli.py create "Prepare sprint demo" --priority 3 --due "2024-12-12" --tags "work,urgent"
```

Output:

```text
Created task with ID: <generated-task-id>
```
```

---

### Prompt 2: API Reference Conversion

```python
Please convert this Python CLI API information into a structured Markdown reference.

API details:
- create task command
- list tasks command
- update status command
- update priority command
- delete task command

I need the documentation to include:
1. Command definitions with names and arguments
2. Request parameters and examples
3. Response examples
4. Error handling information
5. Notes for CLI usage

Format the output as a complete Markdown reference document.
```

### Prompt 3: API Usage Guide Creation

```python
Please create a developer guide for using the Python Task Manager CLI.

The guide should explain how to:
1. Get started with the project
2. Create, list, update, and delete tasks
3. Handle errors and invalid input
4. Follow best practices when using the CLI

Target audience: beginner Python developers
Tone: friendly and technical
```

---

## 3. User Guides and README Files

### Prompt 1: Project README Generation

```python
Please create a comprehensive README.md file for this Python project based on the following information:

Project name: Task Manager
Description: A lightweight Python application for managing tasks from the command line
Key features:
- Create tasks
- Update task status and priority
- Add and remove tags
- Filter and list tasks
- View task statistics

Technologies used:
- Python 3
- Standard library only

Installation requirements:
- Python 3.11 or newer

The README should include:
1. Clear project title and description
2. Installation instructions
3. Basic usage examples
4. Features overview
5. Troubleshooting section
6. Contributing guidelines
7. License information

Code structure overview:
- cli.py: command-line interface
- models.py: domain model, enums, and task logic
- task_manager.py: service logic
- storage.py: JSON file persistence
- tests/: unit tests
```

### Example README section

```markdown
# Task Manager

A lightweight Python command-line application for creating and managing tasks.

## Features
- Create tasks with titles, descriptions, priorities, and due dates
- Update status, priority, and due date
- Add or remove tags
- View task summaries and statistics
- Store tasks in a JSON file using the standard library

## Installation

```bash
python --version
python cli.py --help
```

## Usage

```bash
python cli.py create "Write report" --priority 3 --due "2024-12-01"
python cli.py list
python cli.py status <task_id> done
```

## Troubleshooting

- If the date is invalid, use `YYYY-MM-DD` format
- If the task is not found, verify the task ID before updating or deleting
```

### Prompt 2: Step-by-Step Guide Creation

```python
Please create a step-by-step guide for how to create and update tasks in the Python Task Manager.

The guide should:
1. Start with prerequisites
2. Break down the process into numbered steps
3. Include code examples where useful
4. Highlight common mistakes
5. End with troubleshooting tips

Process overview:
Users need to create tasks, assign priorities, update statuses, and check task statistics.

User experience level: beginner
```

### Prompt 3: FAQ Document Generation

```python
Please help me create a comprehensive FAQ document for the Python Task Manager application.

Basic information:
- This is a command-line task manager for individual productivity
- Target audience: beginner and intermediate Python users
- Focus areas: task creation, updates, prioritization, overdue tasks, tags, and statistics

Please include:
1. Questions about getting started
2. Questions about common features and functionality
3. Questions about troubleshooting common issues
4. Questions about invalid dates and task IDs

For each question, provide a concise answer that would be helpful to users.
```

---

## Common Pitfalls and Solutions

### Pitfall: Generic or unhelpful documentation
**Solution:** Ask the AI to include concrete examples, edge cases, and exact parameter behavior.

### Pitfall: Missing parameter or return value explanations
**Solution:** Explicitly ask for parameter types, return types, exceptions, and example usage.

### Pitfall: Documentation that does not match code behavior
**Solution:** Review the generated docs against the actual code and iterate until the explanations match the implementation.

---

## Practical Use in Python Projects

In a Python project like this Task Manager app, AI-assisted documentation is especially helpful for:

- adding missing function docstrings
- explaining the behavioral intent of status and priority logic
- documenting the JSON storage layer
- producing a clean README for new users
- helping a team understand CLI workflows

This is a strong way to improve maintainability without changing code behavior.

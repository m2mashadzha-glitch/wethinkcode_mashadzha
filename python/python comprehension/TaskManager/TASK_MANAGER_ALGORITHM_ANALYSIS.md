# Python Task Manager Algorithm Analysis

## Overview

These three algorithms fit naturally into the Python Task Manager project because the system already models tasks with:

- a priority enum (`TaskPriority`)
- a status enum (`TaskStatus`)
- a due date (`datetime`)
- tags (`list[str]`)
- update timestamps (`updated_at`)

The algorithms extend the existing project from a simple CRUD task manager into a more intelligent task workflow system.

---

## Algorithm 1: Task Priority Sorting Algorithm

### Purpose

This algorithm ranks tasks by importance using a weighted score. It simulates a task queue prioritization system that is useful for dashboards, top-priority views, and action lists.

### How it works

The score is built from several factors:

1. Base priority weight
   - `LOW = 1`
   - `MEDIUM = 2`
   - `HIGH = 4`
   - `URGENT = 6`
2. Due date urgency
   - overdue tasks receive a strong boost
   - tasks due today or soon also receive a bonus
3. Completion status penalties
   - completed tasks are scored down sharply
   - in-review tasks are reduced slightly
4. Tag-based boosts
   - tags like `blocker`, `critical`, and `urgent` increase urgency
5. Freshness of updates
   - recently updated tasks get a small bonus

### Python interpretation in this project

The algorithm uses the same domain model already present in the project:

```python
from datetime import datetime
from models import TaskPriority, TaskStatus
```

This matches the project’s existing design because task fields already carry the necessary information for scoring.

### What it reveals about the domain model

This algorithm depends on the following task properties:

- `task.priority`
- `task.due_date`
- `task.status`
- `task.tags`
- `task.updated_at`

That means the task object is acting as a rich business entity rather than a simple record. The algorithm demonstrates that the task model already has enough information to support operational decisions such as sorting or prioritization.

### Strengths

- A single function keeps the ranking rule in one place.
- The score is easy to understand and tune.
- It works well for a CLI or dashboard list view.

### Risks or limitations

- The logic is somewhat subjective and may not match real user expectations.
- The score is recalculated repeatedly for each task if not memoized.
- It may over-prioritize tasks with very tight due dates without considering business context.

### Example use in the project

This could be used by a `TaskManager` method such as:

```python
def get_top_priority_tasks(self, limit=5):
    tasks = self.storage.get_all_tasks()
    return sorted(tasks, key=calculate_task_score, reverse=True)[:limit]
```

---

## Algorithm 2: Task Text Parser

### Purpose

This algorithm converts free-form natural-language text into a structured task object. It is useful for quick task capture from a chat, terminal, or command input.

### What it extracts

The parser recognizes:

- `!N` or `!urgent` for priority
- `@tag` for tags
- `#tomorrow`, `#friday`, or `#2025-01-15` for due dates
- plain text as the task title

### Python interpretation in this project

This is a very natural extension of the existing `Task` model. The parser would be responsible for converting human text into the same fields used elsewhere in the project:

```python
task = Task(title)
task.priority = priority
task.due_date = due_date
task.tags = tags
```

This fits the system’s design because task creation already uses title, description, priority, due date, and tags.

### Design insight

This algorithm is an example of parsing user input into business objects before it reaches the task manager layer. It represents a good separation of concerns:

- text parsing → convert text to structured values
- task creation → validate and store values
- storage → persist entity

### Example of how it would fit

A CLI command might accept a single natural language string:

```bash
python cli.py create "Finish report !urgent #friday @client @work"
```

The parser would then produce a task whose fields are:

- title: `Finish report`
- priority: `URGENT`
- due_date: next Friday
- tags: `["client", "work"]`

### Strengths

- Very convenient for quick input
- Reduces friction for users who prefer natural language
- Maps cleanly onto the existing task schema

### Risks or limitations

- Complex text parsing can be ambiguous
- Date strings like `#monday` may be interpreted differently depending on context
- Multiple `!` or `@` markers may require careful ordering rules

---

## Algorithm 3: Task List Merging (Two-Way Sync)

### Purpose

This algorithm merges two sets of tasks from different sources, such as local and remote storage. It resolves conflicts and decides which side needs updates after synchronization.

### Why it fits the project

This code is especially relevant if the project later grows to include:

- multiple devices
- local and cloud copies
- offline editing
- periodic synchronization

The current project only stores tasks in one JSON file, but the model already supports the fields needed for conflict resolution:

- `updated_at`
- `status`
- `tags`
- `priority`
- `due_date`

### Key conflict-resolution rules

The algorithm uses a clear strategy:

1. Most recent `updated_at` wins for most fields.
2. Completed tasks win over incomplete tasks.
3. Tags are merged using a union.
4. The function returns what should be created or updated on each side.

This is a strong design pattern for distributed or multi-source systems.

### What it reveals about the project’s domain model

The design assumes that task state is rich enough to compare and merge. The `Task` object is structurally sufficient for this logic because it stores:

- title
- description
- priority
- due date
- status
- tags
- timestamps

This is a good example of why the current model is surprisingly useful: the same fields support both local CRUD operations and future synchronization scenarios.

### Strengths

- Clear conflict policy
- Safe handling of completed status
- Tag merge avoids dropping information

### Risks or limitations

- `deepcopy` is used to preserve local state but may be expensive for very large datasets
- Timestamp-based merge can still be ambiguous when clocks drift between devices
- There is no complex semantic understanding of task meaning; it is purely field-based

---

## Relationship to the existing Python Task Manager

These algorithms reinforce the project’s architecture:

- `Task` defines the core business model
- `TaskManager` coordinates logic and state transitions
- `TaskStorage` persists tasks and can be expanded for sync or export operations
- `cli.py` can call these features as new commands

The algorithms are not random additions. They are natural extensions of the project’s current domain model and storage approach.

### Example placement in this project

- Priority sorting would belong in `task_manager.py`
- Text parsing could be implemented as a helper function near the CLI or service layer
- Merge logic could be added as a new service module or a future sync manager

---

## Conclusion

The Python Task Manager is already structured in a way that supports these algorithms cleanly:

- the model is rich enough for prioritization and merge logic
- the CLI is well suited for user-driven task parsing and sorting
- the storage layer can be extended to support advanced features without changing the core domain model

Taken together, these algorithms show that the project can evolve from a basic task list into a more intelligent productivity system while keeping the same core structure.

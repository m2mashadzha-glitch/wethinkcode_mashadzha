# Task Manager Python Code Comprehension Journal

## Exercise Part 1: Understanding a Specific Feature

### 1. Files related to task creation and status updates

The main files involved in task creation and status changes are:

- [cli.py](cli.py) — parses CLI commands and triggers task creation or status updates
- [task_manager.py](task_manager.py) — business logic for creating and updating tasks
- [models.py](models.py) — domain classes and task state definitions
- [storage.py](storage.py) — persistence and retrieval of task objects

### 2. Relevant code snippets

#### CLI entry points

```python
# create task
create_parser = subparsers.add_parser("create", help="Create a new task")
create_parser.add_argument("title", help="Task title")
create_parser.add_argument("-d", "--description", help="Task description", default="")
create_parser.add_argument("-p", "--priority", help="Task priority (1-4)", type=int, choices=[1, 2, 3, 4], default=2)
create_parser.add_argument("-u", "--due", help="Due date (YYYY-MM-DD)", default=None)
create_parser.add_argument("-t", "--tags", help="Comma-separated tags", default="")
```

```python
# update status
update_status_parser = subparsers.add_parser("status", help="Update task status")
update_status_parser.add_argument("task_id", help="Task ID")
update_status_parser.add_argument("status", help="New status", choices=["todo", "in_progress", "review", "done"])
```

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
```

```python
elif args.command == "status":
    if task_manager.update_task_status(args.task_id, args.status):
        print(f"Updated task status to {args.status}")
```

#### Business logic

```python
class TaskManager:
    def create_task(self, title, description="", priority_value=2,
                   due_date_str=None, tags=None):
        priority = TaskPriority(priority_value)
        due_date = None
        if due_date_str:
            try:
                due_date = datetime.strptime(due_date_str, "%Y-%m-%d")
            except ValueError:
                print("Invalid date format. Use YYYY-MM-DD")
                return None

        task = Task(title, description, priority, due_date, tags)
        task_id = self.storage.add_task(task)
        return task_id
```

```python
def update_task_status(self, task_id, new_status_value):
    new_status = TaskStatus(new_status_value)
    if new_status == TaskStatus.DONE:
        task = self.storage.get_task(task_id)
        if task:
            task.mark_as_done()
            self.storage.save()
            return True
    else:
        return self.storage.update_task(task_id, status=new_status)
```

#### Domain model

```python
class TaskStatus(Enum):
    TODO = "todo"
    IN_PROGRESS = "in_progress"
    REVIEW = "review"
    DONE = "done"
```

```python
class Task:
    def __init__(self, title, description="", priority=TaskPriority.MEDIUM,
                 due_date=None, tags=None):
        self.id = str(uuid.uuid4())
        self.title = title
        self.description = description
        self.priority = priority
        self.status = TaskStatus.TODO
        self.created_at = datetime.now()
        self.updated_at = self.created_at
        self.due_date = due_date
        self.completed_at = None
        self.tags = tags or []
```

```python
def mark_as_done(self):
    self.status = TaskStatus.DONE
    self.completed_at = datetime.now()
    self.updated_at = self.completed_at
```

#### Storage layer

```python
class TaskStorage:
    def add_task(self, task):
        self.tasks[task.id] = task
        self.save()
        return task.id
```

```python
def update_task(self, task_id, **kwargs):
    task = self.get_task(task_id)
    if task:
        task.update(**kwargs)
        self.save()
        return True
    return False
```

### 3. Prompt template used for understanding the feature

Prompt 1: Understand how a specific feature works

```text
I’m looking at the Python Task Manager project and want to understand how task creation and status updates work.

I’ve identified these files:
- cli.py
- task_manager.py
- models.py
- storage.py

Here are the relevant code snippets:
[insert the snippets above]

Please explain:
1. What components are involved in creating a task and updating its status?
2. What is the execution flow from user input to persisted data?
3. How does the system validate and store task state?
4. What design patterns or architectural choices stand out?
```

### 4. Journal notes

#### Main components involved

- `cli.py`: command parser and user-facing logic
- `TaskManager`: orchestrates domain operations and validation
- `Task`: main business object
- `TaskStatus` enum: defines legal task states
- `TaskStorage`: persists tasks in a JSON file in memory and on disk

#### Execution flow when a task is created

1. User runs a CLI command such as `python cli.py create "Task Title" --priority 2 --due 2025-05-01`.
2. `argparse` parses the command and arguments in [cli.py](cli.py).
3. `TaskManager.create_task()` converts the priority integer into `TaskPriority`.
4. A `datetime` is parsed for the due date if provided.
5. A new `Task` object is created with default status `TaskStatus.TODO`.
6. `TaskStorage.add_task()` stores the task in a dictionary keyed by task ID.
7. `save()` writes the task list as JSON to disk using custom encoder logic.

#### Execution flow when a task status is updated

1. User runs `python cli.py status <task_id> done`.
2. `cli.py` passes the task ID and new status string to `TaskManager.update_task_status()`.
3. The string is converted to a `TaskStatus` enum.
4. If the status is set to `DONE`, the code calls `task.mark_as_done()` and immediately saves.
5. Otherwise, it updates the status through `TaskStorage.update_task()`.
6. The storage layer calls `task.update(**kwargs)`, persists the task, and returns success or failure.

#### How data is stored and retrieved

- `TaskStorage` holds an in-memory dictionary: `self.tasks = {}`.
- `add_task()` inserts a task object by ID.
- `get_task()` retrieves a task by ID.
- `get_all_tasks()`, `get_tasks_by_status()`, and `get_tasks_by_priority()` provide filtered reads.
- `save()` serializes all tasks to JSON using `TaskEncoder`.
- `load()` reconstructs `Task` objects with `TaskDecoder`, including date conversion and enum restoration.

#### Interesting design patterns discovered

- Layered architecture: CLI → service → domain → storage
- Enum-driven domain states and priorities
- Serialization wrappers for converting Python objects to JSON-safe structures
- Repository-like storage object that centralizes persistence logic
- Minimal, imperative style with direct object mutation rather than frameworks

---

## Exercise Part 2: Deepen Understanding Through Guided Questions

### 1. Initial understanding of prioritization

My initial understanding was that priorities are represented by an enumerated scale with values such as 1, 2, 3, and 4 mapped to `LOW`, `MEDIUM`, `HIGH`, and `URGENT`. In the CLI, priorities are accepted as integers and converted into enum values.

### 2. Relevant code for priority behavior

```python
class TaskPriority(Enum):
    LOW = 1
    MEDIUM = 2
    HIGH = 3
    URGENT = 4
```

```python
create_parser.add_argument("-p", "--priority", help="Task priority (1-4)", type=int, choices=[1, 2, 3, 4], default=2)
```

```python
def update_task_priority(self, task_id, new_priority_value):
    new_priority = TaskPriority(new_priority_value)
    return self.storage.update_task(task_id, priority=new_priority)
```

```python
priority_counts = {priority.name: 0 for priority in TaskPriority}
for task in tasks:
    priority_counts[task.priority.name] += 1
```

### 3. Guided-question prompt

```text
I’ve formed an initial understanding of the task prioritization system in this Python project:
- Priorities are defined by a TaskPriority enum with 4 levels.
- CLI commands accept integer values 1-4.
- The TaskManager converts user input into enum values and updates task objects.
- Statistics aggregate counts by priority name.

Please guide me with targeted questions that will help me deepen my understanding.

Questions I want you to answer by inspecting the code:
1. How are priority values validated and mapped to the enum?
2. Where are priorities used beyond creation and updates?
3. What assumptions are built into the ordering of these values?
4. Are there any edge cases or inconsistencies in how priority is represented?
```

### 4. Findings and misconceptions clarified

My initial understanding was mostly correct, but the guided questions helped me notice deeper details:

- Priority is not just a label; it is part of the domain model and is serialized into JSON values.
- The system treats priority as a business concept, not just a display attribute.
- The value hierarchy is implicit rather than explicit. `LOW = 1`, `MEDIUM = 2`, `HIGH = 3`, `URGENT = 4` suggests a simple ordering, but there is no custom comparison logic.
- The code assumes users will pass integers in the expected range.
- Statistics show priorities at the aggregate level, which reinforces that priority is a core reporting dimension.

Key insight: Priority is central to both task classification and reporting, which means it should be treated as part of the domain model rather than a UI-only field.

---

## Exercise Part 3: Mapping Data Flow

### 1. Entry points and components involved when marking a task as complete

The task completion flow touches these elements:

- [cli.py](cli.py) — user enters the status command
- [task_manager.py](task_manager.py) — the update logic
- [models.py](models.py) — `mark_as_done()` mutates state
- [storage.py](storage.py) — persistence writes to disk

### 2. Code that handles completion logic

```python
elif args.command == "status":
    if task_manager.update_task_status(args.task_id, args.status):
        print(f"Updated task status to {args.status}")
```

```python
def update_task_status(self, task_id, new_status_value):
    new_status = TaskStatus(new_status_value)
    if new_status == TaskStatus.DONE:
        task = self.storage.get_task(task_id)
        if task:
            task.mark_as_done()
            self.storage.save()
            return True
    else:
        return self.storage.update_task(task_id, status=new_status)
```

```python
def mark_as_done(self):
    self.status = TaskStatus.DONE
    self.completed_at = datetime.now()
    self.updated_at = self.completed_at
```

### 3. Data-flow prompt

```text
I want to understand how data moves through the task manager when a task is marked as complete.

Please map the complete flow for this action, including:
1. The user entry point in the CLI
2. The service-layer validation and status conversion
3. The state mutation in the Task object
4. The persistence of the updated task
5. Any potential failure points or edge cases

I would also like a diagram or step-by-step explanation of how the application stores the state after completion.
```

### 4. Data flow and state changes

```mermaid
flowchart TD
    A[User runs CLI: status <task_id> done] --> B[cli.py parses command]
    B --> C[TaskManager.update_task_status()]
    C --> D{new_status == DONE?}
    D -->|Yes| E[Task.mark_as_done()]
    D -->|No| F[TaskStorage.update_task(...)]
    E --> G[Set status = DONE]
    E --> H[Set completed_at = now]
    E --> I[Set updated_at = completed_at]
    G --> J[TaskStorage.save()]
    H --> J
    I --> J
    F --> J
    J --> K[JSON file persisted to disk]
```

#### State changes during completion

- Initial state: `TaskStatus.TODO` or another non-complete state
- After completion: `status` becomes `TaskStatus.DONE`
- `completed_at` is recorded
- `updated_at` is synchronized to the completion time

#### Potential points of failure

- `task_id` may not exist in storage
- The CLI argument may be invalid or not in the allowed status set
- The storage layer may fail to load or save JSON
- The task may already be marked complete, leading to repeated completion logic

#### Persistence behavior

The method saves the updated task immediately after completion, so the state change is written to JSON in the same logical flow. The persistence approach is simple but effective for a small CLI project.

---

## Exercise Part 4: Reflection and Presentation

### 1. Consolidated understanding

At a high level, the Python Task Manager is a small, layered application designed around a single core entity: `Task`. The structure is intentionally simple and readable:

- CLI entry point accepts commands and calls the business layer
- `TaskManager` owns the rules for task creation, updates, queries, and statistics
- `Task` is the domain model that holds state and certain business methods
- `TaskStorage` is the persistence layer responsible for saving to a JSON file

### 2. Three key features

#### Task creation

- The CLI accepts a title, description, priority, due date, and tags
- `TaskManager.create_task()` converts the raw values into domain objects
- The new task is stored with default status `TODO`

#### Task prioritization

- Priority is represented by the `TaskPriority` enum
- Values map directly to integers 1 through 4
- The same concept is used across creation, updates, and reporting logic

#### Task completion

- Completion is handled through `TaskManager.update_task_status()`
- `Task.mark_as_done()` updates status and completion timestamps
- The project immediately saves the changed task state

### 3. Interesting design pattern

One notable design pattern is a repository-like storage abstraction. The application does not talk directly to the file system everywhere. Instead, `TaskStorage` encapsulates JSON read/write operations and keeps the rest of the system focused on task behavior. This is a clean separation of concerns and makes the code easier to reason about.

### 4. Most challenging part and how prompts helped

The most challenging part was understanding the flow between the CLI layer, business layer, and persisted state. The AI prompts helped by forcing me to focus on a single feature at a time, ask specific questions, and use the code as evidence rather than assumptions. This made the architecture much clearer than reading the whole project at once.

### 5. Presentation outline (3-5 minutes)

1. Start with a brief overview of the application architecture.
2. Explain the responsibilities of `cli.py`, `task_manager.py`, `models.py`, and `storage.py`.
3. Walk through task creation from command parsing to JSON storage.
4. Explain priority handling and the enum-based design.
5. Describe completion flow and how state is persisted.
6. Reflect on how the guided prompts made it easier to understand unfamiliar code.

---

## Final reflection

This exercise showed that the easiest way to understand an unfamiliar codebase is to isolate one feature and trace it across the layers. The task creation and status update flow is straightforward once you follow the pipeline from CLI input to model mutation to JSON persistence. The most effective strategy was to combine direct code reading with targeted questions that clarified assumptions rather than guessing.

The AI prompts were especially helpful because they encouraged:

- precise questioning
- evidence-based understanding
- feature-specific investigation
- iterative clarification of misconceptions

For future unfamiliar codebases, the best approach is:

1. Identify the entry point
2. Trace one feature through the system
3. Map the domain model and state transitions
4. Confirm persistence behavior by reading the storage layer
5. Use guided questions to validate understanding before changing code

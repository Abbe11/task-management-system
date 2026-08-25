# Task Management System

A menu-driven command-line task manager written in **Python**. Add tasks with a title, description, and due date, mark them complete, view what's still pending, and track overall progress - all with input validation and clear error messages.

Built as a Python fundamentals lab for the Moringa School software engineering program.

## Features

- Add a task with a title, description, and due date
- Mark a task as complete
- View all pending tasks
- See progress as the percentage of tasks completed
- Input validation with clear, specific error messages:
  - Titles are required and capped at 100 characters
  - Descriptions are required and capped at 500 characters
  - Due dates must be real dates in `YYYY-MM-DD` format

## Design

The project is split into focused modules with a single responsibility each:

- `main.py` - the command-line menu loop and user interaction
- `task_utils.py` - the task operations (add, complete, view, progress)
- `validation.py` - reusable validation for titles, descriptions, and dates

Errors are raised as exceptions in the utility and validation layers and handled in `main.py`, so invalid input never crashes the program.

## Run locally

```bash
git clone https://github.com/Abbe11/task-management-system.git
cd task-management-system
python main.py
```

Requires Python 3.

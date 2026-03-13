# CLAUDE.md — RemindMe

## Project Overview

RemindMe is a Python/tkinter GUI application for managing reminders. It was built as an SDEV140 final project. Users can add, view, and persist reminders through a simple graphical interface.

## Repository Structure

```
RemindMe/
├── README.md                      # Minimal project description
├── reminderapp1 (2).zip           # Source archive containing all project files
│   └── reminderapp1/
│       ├── remindme.py            # Main application entry point (ReminderApp GUI)
│       ├── reminder_manager.py    # Data persistence module (file I/O)
│       ├── reminders.txt          # Plain-text data store for reminders
│       ├── addicon.png            # Button icon for "Add Reminder"
│       ├── viewicon.png           # Button icon for "View Reminders"
│       ├── RemindMeUserManual.txt # User documentation
│       ├── validationdata.txt     # Manual test cases and results
│       └── documentofprogress.txt # Project progress notes
```

**Note:** The source code currently lives inside a zip archive rather than directly in the repository tree.

## Tech Stack

- **Language:** Python 3.6+ (developed on 3.11)
- **GUI Framework:** tkinter (standard library)
- **External dependencies:** None — only uses Python standard library modules (`tkinter`, `os`, `datetime`)

## Architecture

The application follows a two-module separation:

| Module | Purpose |
|---|---|
| `remindme.py` | GUI layer — `ReminderApp(tk.Tk)` main window + `RemindersWindow(tk.Toplevel)` viewer |
| `reminder_manager.py` | Data layer — `add_reminder()` and `load_reminders()` functions for file-based persistence |

### Data Flow
1. User enters text in the Entry widget
2. Input is validated (non-empty, no `<` or `>` characters)
3. `reminder_manager.add_reminder()` appends `"{timestamp} - {text}"` to `reminders.txt`
4. Viewing reads all lines from `reminders.txt` into a read-only Text widget

## Running the Application

```bash
# Extract the source files first
unzip "reminderapp1 (2).zip"
cd reminderapp1

# Run the app (requires a display / GUI environment)
python remindme.py
```

The icon image files (`addicon.png`, `viewicon.png`) must be in the same directory as `remindme.py`.

## Testing

There is no automated test suite. Testing is manual, documented in `validationdata.txt`:

| Test Case | Input | Expected Result |
|---|---|---|
| Add valid reminder | `"Buy groceries"` | Saved successfully |
| Add empty reminder | `""` | Error dialog shown |
| Add invalid characters | `"Do not forget<>"` | Error dialog shown |
| View reminders | — | Displays all saved reminders |
| Exit application | — | Confirmation dialog, then close |

## Build & CI

- No build system, package manager, or CI/CD pipeline
- No linting or formatting tools configured
- Run directly with `python remindme.py`

## Code Conventions

- Classes use PascalCase (`ReminderApp`, `RemindersWindow`)
- Functions use snake_case (`add_reminder`, `load_reminders`)
- Constants use UPPER_SNAKE_CASE (`REMINDERS_FILE`)
- Inline comments are used liberally to explain widget creation
- No type annotations are used

## Key Files for AI Assistants

When making changes, these are the critical files to understand:

- **`remindme.py`** — All GUI logic, input validation, and event handling
- **`reminder_manager.py`** — All data persistence logic (only 17 lines)
- **`reminders.txt`** — Runtime data file; each line is `{datetime} - {reminder text}`

## Known Limitations / Future Work

- Reminders are stored in a flat text file with no structured format
- No edit or delete functionality for existing reminders
- No alarm/notification feature (noted as planned in progress docs)
- Source files are zipped rather than tracked directly in Git
- No automated tests

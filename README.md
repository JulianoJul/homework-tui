# Homework TUI

A Gruvbox-themed terminal organizer built in Go with [Bubble Tea](https://github.com/charmbracelet/bubbletea) and [Lip Gloss](https://github.com/charmbracelet/lipgloss) for managing university assignments, deadlines, and local study materials.

The interactive interface renders in Spanish following the Gruvbox Dark visual specification in [`DESIGN.md`](DESIGN.md), while discovering subjects automatically from your local coursework directory and storing task state outside the repository in XDG user directories.

## Features

- **Automatic subject discovery**: Detects immediate subdirectories under your coursework root (defaulting to `~/Documentos/homework` or `~/Documents/homework`) and refreshes every 3 seconds without deleting tasks if a folder disappears.
- **Three-panel Gruvbox workspace**: Displays **Subjects**, **Tasks**, and **Study Materials** side by side with clear focus indicators (orange border for the active panel, aqua border on mouse hover).
- **Task and deadline management**:
  - Create, edit, complete/reopen, filter, and delete tasks with priority (`high`, `medium`, `low`), notes, and flexible due-date parsing (`hoy`, `mañana`, `DD/MM`, `YYYY-MM-DD`).
  - Toggle between tasks for the selected subject and a global view across all subjects (`g`), show or hide completed tasks (`c`), and delete a task directly from its detail/edit form (`Ctrl+D`) with confirmation.
  - Visualizes calendar urgency with a seven-dot deadline indicator (`●`/`○`) from creation date to due date, flagging tasks due within one day or less in red.
- **Structured study materials browser**:
  - Recursively scans each subject folder without modifying files, grouping materials by numbered activity folders (plus `General` for root-level files).
  - Splits files into **My files** (`created_by_me`), **Support material** (`teacher_resources`), and **Other**, and opens files or subject folders with `xdg-open` or custom per-extension desktop openers.
- **Safe local persistence**: Saves task state atomically to `~/.local/share/homework/data.json` (or `$XDG_DATA_HOME/homework/data.json`) with optional configuration in `~/.config/homework/config.json`.

## Controls

### Navigation & Mouse

| Input | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Cycle focus across Subjects, Tasks, and Materials |
| `1` / `2` | Focus Tasks / Materials panel |
| `↑` / `↓`, `Home`, `End`, `PgUp`, `PgDn` | Navigate lists |
| `←` / `→` | Switch between sidebar and right pane (or material categories when focused on Materials) |
| Left click | Focus Subjects, Tasks, Materials, or a material category tab (hold `Shift` for terminal text selection) |
| Mouse hover | Highlight hovered panel border in aqua |

### Tasks

| Key | Action |
| --- | --- |
| `n` / `Ctrl+N` | Create a new task |
| `Enter` / `e` | Edit the selected task (or jump from Subjects to Tasks) |
| `Space` | Toggle task completion |
| `c` | Show or hide completed tasks |
| `d` / `Delete` | Delete task (with confirmation) |
| `g` | Toggle between current subject tasks and all subjects |

Inside the task form:
- `Tab` / `Shift+Tab` / `↑` / `↓`: Move between fields (Title, Due Date, Notes, Priority, Subject, Status)
- `←` / `→` / `Space`: Cycle Priority, Subject, or Status
- `Ctrl+S` / `Enter`: Save task
- `Ctrl+D`: Prompt to delete the task being edited (canceling returns to the form)
- `Esc`: Cancel and close form

### Study Materials & General

| Key | Action |
| --- | --- |
| `[` / `]` or `,` / `.` | Switch numbered activity folder in Materials |
| `←` / `→` | Switch category (`created_by_me`, `teacher_resources`, Other) |
| `Enter` / `o` | Open the selected file |
| `O` | Open the selected subject folder |
| `/` / `Ctrl+F` | Filter the active Tasks or Materials panel (`Enter` applies, `Esc` clears) |
| `r` / `Ctrl+R` / `F5` | Manually rescan subjects and materials |
| `?` / `F1` | Toggle help overlay |
| `q` / `Ctrl+Q` / `Ctrl+C` | Quit |

## Project Layout

```text
.
├── DESIGN.md                        # Gruvbox TUI Design System specification
├── DESIGN-LICENSE                   # License for the Gruvbox design system
├── .github/workflows/ci.yml         # Go build & test CI workflow
└── go/
    ├── go.mod / go.sum              # Go module (Bubble Tea, Bubbles, Lip Gloss)
    ├── main.go / main_test.go       # Bubble Tea model, layout, keyboard/mouse handling
    ├── deadline.go / deadline_test.go # Seven-dot deadline urgency indicator
    └── internal/
        ├── config/                  # XDG config loading, defaults, and custom openers
        ├── dateutil/                # Due-date parsing and day-delta calculations
        ├── discover/                # Subject directory discovery and ignore filtering
        ├── materials/               # Recursive activity/category file scanner and opener
        ├── model/                   # Core Subject/Task data types, normalization, sorting
        └── store/                   # Atomic JSON data store
```

## Running & Testing

Requires Go 1.27+ (see [`go/go.mod`](go/go.mod)) and a terminal of at least `80 × 20` with TrueColor support.

Run directly from `go/`:

```bash
cd go
go run .
```

Specify a custom coursework folder or task data file for a single run:

```bash
cd go
go run . -root /path/to/subjects -data /path/to/data.json
```

Build a standalone binary or run the test suite:

```bash
cd go
go build -o homework .
go test ./...
```

## Configuration & Data Storage

- **Task data**: `$XDG_DATA_HOME/homework/data.json` (defaults to `~/.local/share/homework/data.json`), overridable with `HOMEWORK_DATA` or `-data`.
- **Optional config**: `$XDG_CONFIG_HOME/homework/config.json` (defaults to `~/.config/homework/config.json`), overridable with `HOMEWORK_CONFIG`.

Example `config.json`:

```json
{
  "root": "~/Documentos/homework",
  "ignore": ["go", "python", ".git"],
  "openers": {
    "pdf": ["okular"]
  }
}
```

Precedence for the coursework directory: `-root` CLI flag > `root` in `config.json` > `HOMEWORK_ROOT` environment variable > default Documents path detection. Commands under `openers` receive the file path directly as the final argument without invoking a shell.

## Design System

The palette, borders, and icon conventions follow the [Gruvbox TUI Design System](DESIGN.md) (licensed under [`DESIGN-LICENSE`](DESIGN-LICENSE)).

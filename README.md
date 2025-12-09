# JavaScript Sticky Notes / TODO List

A lightweight, client-side sticky-notes TODO list built with plain HTML, CSS and JavaScript. Notes are interactive — you can create, edit, delete, drag-and-drop, and the state persists in `localStorage` so notes survive page reloads.

**Live files:** `index.html`, `stylesheet.css`, `icons/`, `fonts/`

**Main features**
- Create tasks with a title and body text.
- Drag notes around the page to reposition them.
- Edit note content inline and save it.
- Delete notes.
- Notes persist in the browser via `localStorage`.
- Random color pairing for each note header/content for a visually distinct UI.

**How it works (high level)**
- `createNote(col, data)`
  - Builds the DOM structure for a note and sets its position using `data.left` and `data.top`.
  - Appends the note to the provided column element (`col`).
  - Picks a random color pair from `colorPairs` and applies it to the note header and body.
  - Hooks up event handlers via `buttonsEvent`.

- `buttonsEvent(note, editBtn, deleteBtn, p)`
  - `deleteBtn` removes the note and calls `saveNotes()`.
  - `editBtn` toggles inline edit mode on the note content (using `contentEditable`) and saves when toggled off.
  - Mouse events (`mousedown`, `mousemove`, `mouseup`) implement dragging and update the note's `left`/`top` styles, calling `saveNotes()` on mouseup.

- `saveNotes()`
  - Collects all `.note` elements and serializes their `title`, `text`, `left`, and `top` into an array stored as JSON in `localStorage` under the key `stickyNotes`.

- `loadNotes(col)`
  - Reads the `stickyNotes` entry from `localStorage` and re-creates each saved note by calling `createNote(col, noteData)`.

**Common usage**
- Open `index.html` in your browser (double-click or serve it via a static server).
- Type a task into the input field and click `Add`.
- Drag notes with the mouse to reposition them.
- Click the edit (pencil) button to toggle edit mode; click again to save.
- Click the delete button to remove a note.

**Run locally (recommended for modern browsers)**
If you want to run a small local server (so resources load consistently), you can use Python or a simple PowerShell one-liner.

- With Python 3 (from the project directory):

```powershell
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

- With PowerShell (one-liner to serve on port 8000):

```powershell
Start-Process -NoNewWindow "powershell" -ArgumentList "-NoExit", "-Command", "python -m http.server 8000"
```

**Files of interest**
- `index.html` — main HTML + embedded script. Key functions: `createNote`, `buttonsEvent`, `saveNotes`, `loadNotes`.
- `stylesheet.css` — styles and CSS variables for the color palette.
- `icons/` — button icons (edit/diskette etc.).

**Customization**
- Colors: Edit the CSS variables in `stylesheet.css` to change the `colorPairs` used by the script.
- Default note position: change the `left`/`top` values used when creating a new note in the `addButton` click handler.

**Troubleshooting**
- Error: "TypeError: Cannot read properties of undefined (reading 'left')"
  - Cause: `createNote` expects two arguments `(col, data)`. If `createNote` was called with only one argument (for example `createNote(noteData)`), then `col` becomes `noteData` and `data` is `undefined`. Accessing `data.left` throws this TypeError.
  - Fix: Ensure `loadNotes` passes the column element as the first argument: `createNote(col, noteData)`. This repository's `index.html` already contains the fix: `loadNotes(col)` and `function loadNotes(col) { ... saved.forEach(noteData => createNote(col, noteData)); }`.

**Notes & next improvements**
- Consider generating unique IDs for notes to avoid reordering issues when saving/removing notes.
- Add keyboard accessibility for moving notes and saving edits.
- Add touch event handlers for drag on mobile devices.

If you want, I can:
- Add a small visual README screenshot or GIF (please provide one or let me generate an example),
- Add a `CONTRIBUTING.md` with code style and testing steps, or
- Improve persistence to use stable IDs instead of array indexes.

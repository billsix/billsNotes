# One Emacs cheat sheet in Markdown, replacing the plain-text notes and the LSP notes

**Status:** proposed — needs go-ahead

**Priority:** 4

**Difficulty:** 2

**Created:** 2026-12-18, by the agent, at the request of William Emerison Six
<billsix@gmail.com>.

## BLUF

Write `tasks/reference/emacs-cheat-sheet.md`, one cheat sheet for Emacs. It opens with
tables that pair each ordinary text-editor operation and its usual shortcut (left) with
the Emacs command and key (right), then has an "IDE features" section for what lsp-mode
provides. Done = the cheat sheet holds everything in `emacs-frequently-used-inputs.txt`
and in the "Emacs LSP (lsp-mode), and what an IDE calls it" section of
`.randomnotes.org` (corrected where those are wrong), and both are deleted: the `.txt`
file entirely, and that one section of `.randomnotes.org`.

## Context

- **The two sources being replaced:**
  - `emacs-frequently-used-inputs.txt`: files, windows, search, movement, region and
    kill/yank, `C-l`, `M-x` commands (`apropos`, `cd`, `compile`, `ispell`, `grep`,
    `gdb` with a list of gdb commands), `M-/`, keyboard macros, and package upgrades.
  - `.randomnotes.org`, the `* Emacs LSP (lsp-mode), and what an IDE calls it` heading
    and its subheadings (`** Navigate`, `** Edit`, `** Read`, `** When it misbehaves`):
    already IDE-to-Emacs tables. Their content moves into the "IDE features" section.
- **Gotcha, `.randomnotes.org` has uncommitted edits of the maintainer's** (a new
  `* macos take up less ram` section at the end, as of 2026-12-18). Remove only the LSP
  section; stage only that hunk (`git add -p`) or leave the file unstaged and say so.
  Never stage or revert the maintainer's own edit.
- **The Emacs being described** is the maintainer's container config, in
  github.com/billsix/billsEmacsConfigs (one `.emacs.d` per language, e.g.
  `c/entrypoint/dotfiles/.emacs.d/`): Emacs 31, `helm.el` remaps `find-file` to
  `helm-find-files`, `M-x` to `helm-M-x` and `switch-to-buffer` to `helm-mini`;
  `init.el` turns on `company` (completion pops up by itself) and lsp-mode, with lsp's
  own `s-l` prefix unset; `which-key` is installed. Emacs often runs in a terminal
  there, so prefer keys that work in a terminal and mark GUI-only ones.
- **Wrong entries in the `.txt` file, checked 2026-12-18 with
  `emacs -Q --batch` and `where-is-internal` on Emacs 31.1:**
  - `C-x f` is `set-fill-column`; open file is `C-x C-f`.
  - `C-x s` is `save-some-buffers` (asks about each modified buffer); save is
    `C-x C-s`.
  - `C-x c` is helm's command prefix in this config, not close; close (kill) a buffer is
    `C-x k`; quit Emacs is `C-x C-c`.
  - The gdb breakpoint key written `C-x-a-b` is `C-x C-a C-b` (`gud-break`), or
    `C-x SPC` in a source buffer. Verify both with `C-h k` while gdb runs.

## The "normal text editor" column (researched 2026-12-18)

The left column uses the shortcuts the GNOME HIG lists as standard
(https://developer.gnome.org/hig/reference/keyboard.html) and VS Code's Linux defaults
(https://code.visualstudio.com/docs/reference/default-keybindings). Where they differ,
give both. For the IDE section, use VS Code's keys, since that is what "an IDE" means to
most readers.

Emacs defaults below were read from Emacs 31.1 (`where-is-internal`). Rows to cover, as
`operation: usual key → Emacs`:

- **Files and buffers:** new file Ctrl+N → `C-x C-f` with a new name; open Ctrl+O →
  `C-x C-f`; save Ctrl+S → `C-x C-s`; save as Ctrl+Shift+S → `C-x C-w`; save all →
  `C-x s`; close tab Ctrl+W → `C-x k`; quit Ctrl+Q → `C-x C-c`; switch tab Ctrl+Tab →
  `C-x b` (helm-mini); quick open file in project Ctrl+P → `C-x p f`.
- **Undo and cancel:** undo Ctrl+Z → `C-/` (also `C-_`, `C-x u`); redo Ctrl+Shift+Z
  (GNOME) or Ctrl+Y (VS Code) → `C-?` / `C-M-_` (`undo-redo`; a GUI-only key in a
  terminal, so give `M-x undo-redo` too); cancel/escape Esc → `C-g`.
- **Selecting:** start a selection (Shift+arrow) → `C-SPC` then move, or Shift+arrow
  (`shift-select-mode` is on by default); select all Ctrl+A → `C-x h`; swap the
  selection's ends → `C-x C-x`.
- **Clipboard:** cut Ctrl+X → `C-w`; copy Ctrl+C → `M-w`; paste Ctrl+V → `C-y`; paste
  an older clip → `M-y` after `C-y`; cut to end of line → `C-k`.
- **Deleting:** delete word right Ctrl+Delete → `M-d`; delete word left Ctrl+Backspace →
  `M-DEL`.
- **Moving:** line start/end Home/End → `C-a` / `C-e`; word left/right Ctrl+arrow →
  `M-b` / `M-f`; document start/end Ctrl+Home/End → `M-<` / `M->`; page down/up →
  `C-v` / `M-v`; go to line Ctrl+G (VS Code) → `M-g g`; matching bracket → `C-M-f` /
  `C-M-b`; center the cursor line → `C-l` (again: top, again: bottom).
- **Search:** find Ctrl+F → `C-s` (again for next), `C-r` backward; replace Ctrl+H →
  `M-%` (y/n per match, `!` for all); find in files Ctrl+Shift+F → `C-x p g`
  (project) or `M-x rgrep`.
- **Editing:** toggle comment Ctrl+/ → `M-;`; indent Ctrl+\] → `TAB`, or `C-x TAB` on a
  region; word completion → `M-/` (dabbrev; repeat for others).
- **Windows (split editor):** split right Ctrl+\\ → `C-x 3`; split below → `C-x 2`; next
  pane → `C-x o`; close this pane → `C-x 0`; only this pane → `C-x 1`.
- **Emacs-only, no editor equivalent:** `M-x` (command palette Ctrl+Shift+P is the
  nearest), keyboard macros `C-x (`, `C-x )`, `C-x e`, `C-h k` (what does this key
  do), `C-h f`, `M-x apropos`.

## Sections of the cheat sheet

1. A short "how to read this" line: `C-` is Ctrl, `M-` is Alt (or Esc then the key in a
   terminal), and Emacs calls an open file a buffer and a pane a window.
1. Basic editing: the tables above, one per group, two columns (normal editor and its
   key | Emacs key and command name).
1. IDE features (lsp-mode): the `.randomnotes.org` tables, with VS Code's keys on the
   left (go to definition F12, back, references Shift+F12, rename F2, quick fix Ctrl+.,
   format, completion Ctrl+Space, parameter hints Ctrl+Shift+Space, hover, problems
   Ctrl+Shift+M, next problem F8, symbols in file Ctrl+Shift+O, symbols in workspace
   Ctrl+T), and the "when it misbehaves" notes.
1. Building and debugging: `M-x compile`, `M-x cd`, and `M-x gdb` with the gdb command
   list from the `.txt` (corrected breakpoint key).
1. Other `M-x` commands: `ispell`, `grep`, packages (`package-refresh-contents`,
   `list-packages`, `U` to mark upgrades, `x` to run them; the `.txt`'s lowercase `u`
   is wrong; `U` checked on Emacs 31.1).

## Plan

1. Write `tasks/reference/emacs-cheat-sheet.md` as above. Check every Emacs key with
   `emacs -Q --batch` (`where-is-internal`), or with `C-h k` in the container config for
   the helm/lsp/company ones.
1. Check that each line of the `.txt` file and each row of the `.randomnotes.org`
   section has a place in the cheat sheet (or is deliberately dropped, said in the
   done-record).
1. `git rm emacs-frequently-used-inputs.txt`; delete the LSP section from
   `.randomnotes.org` (see the uncommitted-edits gotcha in Context).
1. Stage the cheat sheet, the deletion and the `.randomnotes.org` hunk.

## Open questions

None.

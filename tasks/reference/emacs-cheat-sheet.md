# Emacs cheat sheet

**Reference document.** The Emacs keys for what any text editor or IDE does, set next to
the key a normal editor uses. Describes the maintainer's container Emacs (Emacs 31, the
`.emacs.d` in each language directory of github.com/billsix/billsEmacsConfigs: helm,
company, lsp-mode, flycheck). The Emacs defaults were checked on Emacs 31.1 with
`where-is-internal` (2026-12-18). The normal-editor keys are the GNOME standard
shortcuts (https://developer.gnome.org/hig/reference/keyboard.html) and VS Code's Linux
defaults (https://code.visualstudio.com/docs/reference/default-keybindings); where the
two differ, both are given.

## How to read the keys

- `C-x` is Ctrl+x. `M-x` is Alt+x; in a terminal where Alt does not work, press Esc,
  release it, then press x.
- `C-x C-f` is Ctrl+x then Ctrl+f. `C-x b` is Ctrl+x then a plain b.
- `SPC`, `RET`, `DEL` and `TAB` are Space, Enter, Backspace and Tab.
- Emacs calls an open file a **buffer**, a pane a **window**, the selection the
  **region**, cut **kill**, and paste **yank**.
- `C-g` cancels whatever is half-typed: a key sequence, a prompt, a search.
- To find out what a key does, `C-h k` then the key. To find a command by name, `C-h a`.
- Type a prefix such as `C-x` or `C-c @` and pause: which-key lists the keys that can
  follow (where the config turns `which-key-mode` on; elsewhere, `M-x which-key-mode`).
- `M-x name` runs any command by its name; helm narrows the list as you type.

## Files and buffers

| Normal editor                            | Emacs                                               |
| ---------------------------------------- | --------------------------------------------------- |
| New file, Ctrl+N                         | `C-x C-f`, then type a name that does not exist yet |
| Open file, Ctrl+O                        | `C-x C-f` (`helm-find-files`)                       |
| Open file in the other pane              | `C-x 4 C-f`                                         |
| Save, Ctrl+S                             | `C-x C-s`                                           |
| Save as, Ctrl+Shift+S                    | `C-x C-w`                                           |
| Save all                                 | `C-x s` (asks about each modified buffer)           |
| Close the file (tab), Ctrl+W             | `C-x k`                                             |
| Quit, Ctrl+Q                             | `C-x C-c`                                           |
| Switch between open files, Ctrl+Tab      | `C-x b` (`helm-mini`)                               |
| Quick open a file in the project, Ctrl+P | `C-x p f`                                           |

## Undo and cancel

| Normal editor                                  | Emacs                                                     |
| ---------------------------------------------- | --------------------------------------------------------- |
| Undo, Ctrl+Z                                   | `C-/` (also `C-_` and `C-x u`)                            |
| Redo, Ctrl+Shift+Z (GNOME) or Ctrl+Y (VS Code) | `C-M-_`, in a terminal Esc then `C-_`; or `M-x undo-redo` |
| Cancel, Esc                                    | `C-g`                                                     |

## Selecting

| Normal editor                          | Emacs                                                 |
| -------------------------------------- | ----------------------------------------------------- |
| Start selecting, Shift+arrow           | `C-SPC`, then move the cursor; Shift+arrow also works |
| Select all, Ctrl+A                     | `C-x h`                                               |
| Jump to the other end of the selection | `C-x C-x`                                             |
| Deselect                               | `C-g`                                                 |

## Cut, copy and paste

| Normal editor                              | Emacs                                          |
| ------------------------------------------ | ---------------------------------------------- |
| Cut, Ctrl+X                                | `C-w`                                          |
| Copy, Ctrl+C                               | `M-w`                                          |
| Paste, Ctrl+V                              | `C-y`                                          |
| Paste an earlier clip (clipboard history)  | `C-y`, then `M-y` until it is the one you want |
| Cut from the cursor to the end of the line | `C-k`                                          |

## Deleting

| Normal editor                               | Emacs                     |
| ------------------------------------------- | ------------------------- |
| Delete the word to the right, Ctrl+Delete   | `M-d`                     |
| Delete the word to the left, Ctrl+Backspace | `M-DEL`                   |
| Delete up to a character                    | `M-z`, then the character |

## Moving the cursor

| Normal editor                                 | Emacs                                          |
| --------------------------------------------- | ---------------------------------------------- |
| Start / end of line, Home / End               | `C-a` / `C-e`                                  |
| Word left / right, Ctrl+Left / Ctrl+Right     | `M-b` / `M-f`                                  |
| Start / end of the file, Ctrl+Home / Ctrl+End | `M-<` / `M->`                                  |
| Page down / up, PageDown / PageUp             | `C-v` / `M-v`                                  |
| Go to line, Ctrl+G (VS Code)                  | `M-g g`                                        |
| Matching bracket, forward / backward          | `C-M-f` / `C-M-b`                              |
| Scroll so the cursor's line is in the middle  | `C-l`; again for the top, again for the bottom |

## Search and replace

| Normal editor               | Emacs                                                      |
| --------------------------- | ---------------------------------------------------------- |
| Find, Ctrl+F                | `C-s`, type; `C-s` again for the next match, `RET` to stop |
| Find previous               | `C-r`                                                      |
| Replace, Ctrl+H             | `M-%`; then `y` or `n` per match, `!` for all the rest     |
| Find in files, Ctrl+Shift+F | `C-x p g` (in the project), or `M-x rgrep` / `M-x grep`    |

## Editing

| Normal editor                              | Emacs                                            |
| ------------------------------------------ | ------------------------------------------------ |
| Toggle comment, Ctrl+/                     | `M-;` (on the region, or at the end of the line) |
| Indent the line                            | `TAB`                                            |
| Indent the selection, Ctrl+\]              | `C-x TAB`, then Left / Right to shift it         |
| Complete the word from words in open files | `M-/`; again for the next candidate              |
| Upper-case / capitalize the word           | `M-u` / `M-c`                                    |
| Swap two characters                        | `C-t`                                            |
| Spell check                                | `M-x ispell`                                     |

## Splitting the screen

| Normal editor                          | Emacs   |
| -------------------------------------- | ------- |
| Split the editor side by side, Ctrl+\\ | `C-x 3` |
| Split top and bottom                   | `C-x 2` |
| Move to the next pane                  | `C-x o` |
| Close this pane (the file stays open)  | `C-x 0` |
| Close every other pane                 | `C-x 1` |

## Emacs only

| What                                                            | Emacs                                             |
| --------------------------------------------------------------- | ------------------------------------------------- |
| Run a command by name (VS Code's command palette, Ctrl+Shift+P) | `M-x`                                             |
| Record a keyboard macro / stop / replay                         | `C-x (` / `C-x )` / `C-x e` (`e` again to repeat) |
| Change the working directory                                    | `M-x cd`                                          |

## IDE features (lsp-mode)

lsp-mode starts by itself in a code buffer. Its own key prefix, `s-l` (Super+l), is
unset in the config and does not reach Emacs in a terminal, so run these with `M-x`
unless a key is given. The xref keys (`M-.`, `M-,`, `M-?`) use lsp whenever lsp-mode is
on. The left column is VS Code's key.

### Navigate

| IDE                                     | Emacs                                                         |
| --------------------------------------- | ------------------------------------------------------------- |
| Go to definition, F12                   | `M-.` or `lsp-find-definition`                                |
| Go back, Ctrl+Alt+- (Linux) or Alt+Left | `M-,` (`xref-go-back`)                                        |
| Find all references, Shift+F12          | `M-?` or `lsp-find-references`                                |
| Go to declaration                       | `lsp-find-declaration` (in C, the prototype in the header)    |
| Go to type definition                   | `lsp-find-type-definition`                                    |
| Go to implementation                    | `lsp-find-implementation` (overrides of a C++ virtual only)   |
| Peek definition / references            | `lsp-ui-peek-find-definitions`, `lsp-ui-peek-find-references` |
| Switch between header and source (C)    | `lsp-clangd-find-other-file`                                  |
| Symbols in this file, Ctrl+Shift+O      | `helm-imenu` or `lsp-ui-imenu`                                |
| Symbol anywhere in the project, Ctrl+T  | `helm-lsp-workspace-symbol`                                   |

### Edit

| IDE                                   | Emacs                                                       |
| ------------------------------------- | ----------------------------------------------------------- |
| Rename symbol, F2                     | `lsp-rename`                                                |
| Quick fix / code action, Ctrl+.       | `lsp-execute-code-action`                                   |
| Format document, Ctrl+Shift+I (Linux) | `lsp-format-buffer`                                         |
| Format selection, Ctrl+K Ctrl+F       | `lsp-format-region`                                         |
| Organize imports                      | `lsp-organize-imports`                                      |
| Trigger completion, Ctrl+Space        | company pops up by itself; force it with `company-complete` |
| Parameter hints, Ctrl+Shift+Space     | `lsp-signature-activate`                                    |

### Read

| IDE                                    | Emacs                                                |
| -------------------------------------- | ---------------------------------------------------- |
| Hover documentation, Ctrl+K Ctrl+I     | `lsp-describe-thing-at-point` or `lsp-ui-doc-glance` |
| Problems panel, Ctrl+Shift+M           | `C-c ! l` (`flycheck-list-errors`)                   |
| Next / previous problem, F8 / Shift+F8 | `C-c ! n` / `C-c ! p`                                |

### When it misbehaves

- "LSP :: Not found for: name" from `lsp-goto-implementation` on a C function is correct:
  implementation means overrides, and C has none. Use `M-.` for the definition.
- Restart the server: `lsp-workspace-restart`. See what it is doing:
  `lsp-describe-session`.
- Not installed, so not available: call hierarchy (lsp-treemacs) and debugging
  (dap-mode).

## Folding code (hideshow)

Hideshow (`hs-minor-mode`) folds a function or block down to its first line. Every key
starts `C-c @`; on a US keyboard `@` is Shift+2. The project configs that turn it on for
every programming mode (`prog-mode-hook` in `init.el`) are spimulator, hanoi (cpp,
python, rust), apue, geometricalgebra and Programming3DComputerGraphics; elsewhere, turn
it on with `M-x hs-minor-mode`. The left column is VS Code's key. The keys were read
from `hs-minor-mode-map` on Emacs 31.1.

| IDE                                    | Emacs                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------- |
| Toggle fold, Ctrl+K Ctrl+L             | `C-c @ C-c` (`hs-toggle-hiding`; also `C-c @ C-e`, or Shift+middle-click) |
| Fold, Ctrl+Shift+\[                    | `C-c @ C-h` (`hs-hide-block`; also `C-c @ C-d`)                           |
| Unfold, Ctrl+Shift+\]                  | `C-c @ C-s` (`hs-show-block`)                                             |
| Fold all, Ctrl+K Ctrl+0                | `C-c @ C-t` or `C-c @ C-M-h` (`hs-hide-all`)                              |
| Unfold all, Ctrl+K Ctrl+J              | `C-c @ C-a` or `C-c @ C-M-s` (`hs-show-all`)                              |
| Fold the nested blocks, Ctrl+K Ctrl+\[ | `C-c @ C-l` (`hs-hide-level`; a prefix such as `C-u 2` sets the depth)    |
| Cycle: folded, children folded, open   | `C-c @ TAB` (`hs-cycle`)                                                  |
| Toggle every fold in the file          | `C-c @ S-TAB` (`hs-toggle-all`)                                           |

A search (`C-s`) opens a folded code block (not a folded comment) when it finds a match
inside it (`hs-isearch-open` is `code`).

To fold an arbitrary selection instead of a block, mark it and run `M-x fold-this` (the
`fold-this` package, installed in the configs above and billsEmacsConfigs' c config,
with no key); `RET` on the `[[…]]` opens it again, and `M-x fold-this-unfold-all` opens
them all.

## IDE-like built-ins

| IDE                                              | Emacs                                                      |
| ------------------------------------------------ | ---------------------------------------------------------- |
| Find all in this file (a list of matching lines) | `M-s o` (`occur`); `RET` on a line jumps there             |
| Find the symbol under the cursor                 | `M-s .`                                                    |
| Go to symbol in file, Ctrl+Shift+O               | `M-g i` (`imenu`)                                          |
| Next / previous compile error, F8                | `M-g n` / `M-g p`, after `M-x compile`                     |
| Build from the project root                      | `C-x p c` (`project-compile`)                              |
| Open a project                                   | `C-x p p`                                                  |
| Terminal in the project root                     | `C-x p s` (shell) or `C-x p e` (eshell)                    |
| Replace in files, Ctrl+Shift+H                   | `C-x p r` (regex, asks per match like `M-%`)               |
| Show only this function / show everything again  | `C-x n d` / `C-x n w` (narrowing)                          |
| Go back to where the cursor was                  | `C-u C-SPC` (in this buffer), `C-x C-SPC` (across buffers) |

## Editing power tools

| What                                                                 | Emacs                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Column selection                                                     | `C-x SPC`, then move                                                                        |
| Type the same text on every line of a column (like multiple cursors) | select the column, then `C-x r t` and the text                                              |
| Cut / paste a column                                                 | `C-x r k` / `C-x r y`                                                                       |
| Replace with a regular expression                                    | `C-M-%`                                                                                     |
| Highlight every match of a pattern / remove it                       | `M-s h r` / `M-s h u`                                                                       |
| Join this line onto the previous one                                 | `M-^`                                                                                       |
| Indent the selection                                                 | `C-M-\`                                                                                     |
| Repeat the last command                                              | `C-x z`, then `z` again                                                                     |
| Rename many files by editing their names as text                     | `C-x d` (the file browser, dired), `C-x C-q` to make it editable, edit, `C-c C-c` to rename |

## Bookmarks and registers

| What                                                    | Emacs                                                 |
| ------------------------------------------------------- | ----------------------------------------------------- |
| Bookmark this spot (kept across restarts)               | `C-x r m`                                             |
| Jump to a bookmark / list them                          | `C-x r b` / `C-x r l`                                 |
| Remember this spot in a register (a letter) / jump back | `C-x r SPC` then a letter / `C-x r j` then the letter |
| Copy the selection into a register / insert it          | `C-x r s` then a letter / `C-x r i` then the letter   |

## Git: magit

Magit is a menu-driven git front end. Most of it starts from the status buffer, where
one key opens a menu (shown at the bottom of the screen) and a second key picks the
action; `C-g` closes a menu. The keys were read from the installed magit (20260613).

| Git                                             | Magit                                                             |
| ----------------------------------------------- | ----------------------------------------------------------------- |
| `git status`                                    | `C-x g`                                                           |
| Every git command, from a menu                  | `?` or `h` in the status buffer; `C-x M-g` anywhere               |
| Commands for this file                          | `C-c M-g`, then `b` (blame) or `l` (this file's log)              |
| Show a file's diff                              | `TAB` on it (again to hide)                                       |
| `git add` a file / a hunk / some lines          | `s` on the file / on the hunk / on a selection inside a hunk      |
| `git add` every modified file                   | `S`                                                               |
| Unstage / unstage everything                    | `u` / `U`                                                         |
| Discard the change at the cursor                | `k`                                                               |
| `git commit`                                    | `c c`, write the message, `C-c C-c` to commit (`C-c C-k` cancels) |
| `git commit --amend` / reword / fixup           | `c a` / `c w` / `c f`                                             |
| `git log` (this branch / all branches)          | `l l` / `l b`                                                     |
| `git checkout -b` / switch branch               | `b c` / `b b`                                                     |
| `git rebase -i`                                 | `r i`                                                             |
| `git stash` / pop                               | `z z` / `z p`                                                     |
| `git fetch --all` / `git pull`                  | `f a` / `F u`                                                     |
| `git reset --hard` / `--soft`                   | `X h` / `X s`                                                     |
| Cherry-pick / merge                             | `A A` / `m m`                                                     |
| Resolve a conflict side by side                 | `e` on the file (ediff)                                           |
| See the git commands magit ran and their output | `$`                                                               |
| Refresh / close the status buffer               | `g` / `q`                                                         |

`P p` pushes, but pushing happens on the host, never from a container.

### Without magit

The built-in version control works on any file, with no package:

| Git                                         | Emacs                 |
| ------------------------------------------- | --------------------- |
| `git diff` this file / the whole repository | `C-x v =` / `C-x v D` |
| `git log` this file                         | `C-x v l`             |
| `git blame`                                 | `C-x v g`             |

## Help

| What                                  | Emacs                                           |
| ------------------------------------- | ----------------------------------------------- |
| What does this key do?                | `C-h k`, then the key                           |
| What does this command do?            | `C-h f`                                         |
| Find commands by a word in their name | `C-h a` (`M-x apropos` also searches variables) |
| What do keys do in this mode?         | `C-h m`                                         |
| Every key that works right now        | `C-h b`                                         |
| Describe a function or variable       | `C-h o`                                         |

## Building and debugging

- `M-x compile` runs `make` (editable at the prompt) in the current directory; `M-x cd`
  changes that directory first.
- `M-x gdb`, then the program to debug. Typed at the `(gdb)` prompt:

| gdb command                        | What it does                                                      |
| ---------------------------------- | ----------------------------------------------------------------- |
| `set args ...`                     | the program's arguments                                           |
| `run`                              | start the program                                                 |
| `break main`                       | breakpoint at the function `main`                                 |
| `n` / `s`                          | next line (over calls) / step (into calls)                        |
| `c`                                | continue to the next breakpoint                                   |
| `bt`                               | backtrace                                                         |
| `up` / `down`                      | move up / down one stack frame                                    |
| `info frame`                       | the current frame, with its locals                                |
| `RET` on an empty line             | repeat the last command                                           |
| `set disassemble-next-line on`     | run this first to see each instruction when you `stepi`           |
| `stepi`                            | step one instruction                                              |
| `disassemble` / `disassemble name` | instructions around the PC / the whole function                   |
| `info registers`                   | every register                                                    |
| `p $w1`                            | print a register (here `$w1`)                                     |
| `x/20x $sp`                        | 20 words from the stack pointer in hex (`d` signed, `u` unsigned) |

- In the source buffer, `C-x C-a C-b` sets a breakpoint on the cursor's line, as does a
  click in the left fringe (GUI).
- Earlier commands at the `(gdb)` prompt: `M-p` / `M-n`, or Ctrl+Up / Ctrl+Down (not
  the plain arrows).

## Packages

- `M-x package-refresh-contents` fetches the package lists.
- `M-x list-packages`: `U` marks every available upgrade, `x` installs them.

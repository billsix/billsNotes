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
| What does this key do?                                          | `C-h k`, then the key                             |
| What does this command do?                                      | `C-h f`                                           |
| Find commands by a word in their name                           | `C-h a` (`M-x apropos` also searches variables)   |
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

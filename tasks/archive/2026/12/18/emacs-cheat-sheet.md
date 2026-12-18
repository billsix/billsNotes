# One Emacs cheat sheet in Markdown, replacing the plain-text notes and the LSP notes

**Created:** 2026-12-18, by the agent, at the request of William Emerison Six
<billsix@gmail.com>. **Done:** 2026-12-18.

## What was done

- Wrote `tasks/reference/emacs-cheat-sheet.md`: two-column tables of a normal editor's
  operation and key against the Emacs key and command (files and buffers, undo,
  selecting, clipboard, deleting, moving, search, editing, splitting, Emacs-only), then
  the lsp-mode IDE tables with VS Code's keys on the left, building and debugging (the
  gdb command list), and packages.
- Deleted `emacs-frequently-used-inputs.txt` and the
  `* Emacs LSP (lsp-mode), and what an IDE calls it` section of `.randomnotes.org`;
  every line of both has a place in the cheat sheet.
- The normal-editor keys came from the GNOME standard shortcuts
  (https://developer.gnome.org/hig/reference/keyboard.html) and VS Code's Linux defaults
  (https://code.visualstudio.com/docs/reference/default-keybindings).

## Corrections to the old notes

Each Emacs default was checked on Emacs 31.1 with `emacs -Q --batch` and
`where-is-internal`; the config's remaps were read from `helm.el` and `init.el` in
github.com/billsix/billsEmacsConfigs.

- Open file is `C-x C-f`, not `C-x f` (`set-fill-column`).
- Save is `C-x C-s`; `C-x s` is save-all (`save-some-buffers`).
- Close a buffer is `C-x k`; `C-x c` is helm's command prefix in this config.
- The gdb breakpoint key is `C-x C-a C-b` (`gud-break`, on `gud-key-prefix`), not
  `C-x-a-b`. `C-x SPC`, which a comment in `gud.el` mentions, is `rectangle-mark-mode`
  in Emacs 31.
- In `list-packages`, `U` marks upgrades, not `u`.
- The IDE rows whose VS Code key neither source listed (go to declaration, type
  definition, implementation, peek, organize imports) have no key on the left.

## Follow-up: folding

- Added "Folding code (hideshow)" to the cheat sheet: the `C-c @` keys (`@` is Shift+2)
  read from `hs-minor-mode-map` on Emacs 31.1, VS Code's fold keys beside them, the
  project configs whose `init.el` turns `hs-minor-mode` on (spimulator, hanoi, apue,
  geometricalgebra, Programming3DComputerGraphics), and `M-x fold-this` for an arbitrary
  region.

## Follow-up: magit, built-ins and which-key

- Researched other features worth listing (the magit manual and refcard, and
  articles on overlooked Emacs built-ins) and the maintainer picked them all. Added
  sections for IDE-like built-ins (occur, imenu, project.el, narrowing, the mark ring),
  editing tools (rectangles, regex replace, wdired), bookmarks and registers, magit,
  built-in `vc`, and help. Magit's keys were read from the installed magit 20260613
  (`magit-status-mode-map` and its transient menus); the rest from Emacs 31.1.
- `which-key` was installed in every project container config but never turned on.
  Turning it on became
  the task `turn-on-which-key-mode` in github.com/billsix/billsEmacsConfigs, followed by
  the fleet task `turn-on-which-key-mode-in-every-project` in
  github.com/billsix/runClaudeInContainer.

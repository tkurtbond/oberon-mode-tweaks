# oberon-mode-tweaks

`oberon-defun.el` adds better procedure handling to the Emacs
`oberon-mode` package (MELPA [oberon](https://melpa.org/#/oberon),
version 20120715.909, or in the
[emacs orphanage](https://github.com/emacsorphanage/oberon)). It
improves defun motion and adds a procedure index. Both handle
indented, nested and type-bound procedures. The package itself is not
modified; everything is done from user code through hooks and key
remaps.

`oberon-pocls.el` connects `oberon-mode` to
[pocls](https://github.com/tkurtbond/pocls), the language server for `poc`,
through eglot. It is separate and optional.

## Features

- **C-M-a** (`beginning-of-defun`): moves back to the previous `PROCEDURE` heading, even
  when it is indented or nested. Before the first procedure it goes to the `MODULE` line.
- **C-M-e** (`end-of-defun`): moves to the end of the right block by matching `END Name`.
  - On a heading line: the end of that procedure.
  - Otherwise: the end of the next procedure inside the current block, or the end of the
    block that encloses point.
  - From inside a nested procedure, it no longer stops at the enclosing procedure's
    `BEGIN`.
  - On the `MODULE` line or in the module's declarations, it no longer fails with
    "No matching END".
- **C-M-h** (`mark-defun`) and **C-x n d** (`narrow-to-defun`): act on the same block
  that C-M-e picks.
- **imenu** (`M-x imenu`, and the **Oberon → Index** submenu): lists every procedure,
  including nested ones, in file order.
  - Nested procedures get qualified names such as `f1.f2`.
  - Type-bound procedures include their receiver, such as `(VAR r: R1) Print`.
  - Exported procedures keep their `*` export mark.

Comments (including nested `(* … *)`) and strings are skipped when looking for
`PROCEDURE`, `MODULE` and `END`.

### oberon-pocls.el

- Starts eglot with pocls in every `oberon-mode` buffer, so poc's errors show as you type
  (flymake), hover shows declarations (eldoc), and **M-.** goes to definitions, including
  ones in imported modules.
- When an imported module's source is not found (a library in poc's installation has
  none), **M-.** opens the read-only `M.Def` interface that pocls writes; eglot is not
  started in it, so it gets no second pocls.
- **C-c C-r** (`oberon-pocls-rename-across-project`) renames the name at point, exported
  or not, in every module of the project that names it: it lists the modules and the
  places in each and asks first. **M-x eglot-rename** stays within one module, and pocls
  refuses it for an exported name. Needs a poc that writes a name index.
- Starts pocls, in Python, or poclso, the same server in Oberon-2
  (`oberon-pocls-server`); **M-x oberon-pocls-choose-server** switches the current project
  to the other. A server that exits without being asked to (poclso stops on a trap) is
  started again by eglot, when it had run for `eglot-autoreconnect` seconds (3 by default).
- Leaves imenu alone by default, so **M-x imenu** keeps the index above. Set
  `oberon-pocls-use-server-imenu` to use pocls's outline instead.
- Options (`M-x customize-group RET oberon-pocls`): `oberon-pocls-server` (`pocls`, the
  default, or `poclso`), `oberon-pocls-command` (default nil: the server
  `oberon-pocls-server` names; set, it is started instead),
  `oberon-pocls-start-automatically` (default on; off means start it with
  `M-x eglot`), and `oberon-pocls-use-server-imenu` (default off).

pocls's own settings (import path, extra poc arguments, `-strict`) go in a `.pocls.json`
at the project's root or in `eglot-workspace-configuration`; see
[pocls's README](https://github.com/tkurtbond/pocls#readme).

## Installation

Install the `oberon` package, then load this file after it, for example:

```elisp
(with-eval-after-load "oberon"
  (load "/path/to/oberon-defun.el"))
```

Or put `oberon-defun.el` on your `load-path` and `(load "oberon-defun")`. It sets things up
in `oberon-mode-hook` and in `oberon-mode-map`. Buffers that are already in `oberon-mode`
need `M-x oberon-mode` again to pick up the hook settings.

For pocls, install [pocls](https://github.com/tkurtbond/pocls) (it needs `poc` on
`PATH`; `make install PREFIX=$HOME/.local` in its directory puts it in `~/.local/bin`),
and load `oberon-pocls.el` the same way:

```elisp
(with-eval-after-load "oberon"
  (load "/path/to/oberon-defun.el")
  (load "/path/to/oberon-pocls.el"))
```

It needs eglot, which is built into Emacs 29 and later.

## Limitations

- A `PROCEDURE` heading must be the first thing on its line.
- A procedure with no matching `END Name` is left out of the index.
- From a procedure's `VAR` section, C-M-e goes to the end of the first nested procedure,
  not the enclosing one.
- From the module body, C-M-a goes to the nearest heading above, not to `MODULE`.

## Files

- `oberon-defun.el`: the defun motion and imenu code.
- `oberon-pocls.el`: the eglot connection to [pocls](https://github.com/tkurtbond/pocls).
- `LICENSE`: the GNU GPL, version 3.
- `Example.Mod`: a test module with records, type-bound procedures, nested procedures and
  a module body. It is written for the Peaseblossom Oberon Compiler (`poc`); Vishap Oberon
  (`voc`) rejects some of its extensions.
- `init.el`: sample Oberon settings (file associations, indentation, font-lock).
- `AGENTS.md`, `HANDOFF.md`: development notes and test results.

## License

Copyright (C) 2026 T. Kurt Bond. Licensed under the GNU General Public License, version 3
or (at your option) any later version. See `LICENSE`.

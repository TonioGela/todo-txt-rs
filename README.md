# todo-txt-rs

![todo-txt-rs in action](https://raw.githubusercontent.com/TonioGela/todo-txt-rs/main/todo.gif)

An inline terminal UI for [todo.txt](https://todotxt.org/). It reads and writes the same files as `todo.sh`, filters by project, context and priority, and keeps the todo directory in sync with git.

## Using it

- `←`/`→` (or `h`/`l`): change the value of the focused filter
- `tab` / `shift-tab`: focus Project, Context or Priority
- `↑`/`↓` (or `j`/`k`): move through the list
- `/`: filter the list by text (`enter` keeps it, `esc` clears it)
- `a`: add a todo, `e`: edit the selected one
- `x`: complete the selected todo, or restore a done one
- `d`: show or hide done items
- `q` (or `esc` with no filter): quit

The prompt on the bottom line takes the usual arrow, `home`, `end`, `backspace` and `delete` keys.

Filters only show the axes that have values. Project, Context and Priority tabs appear once the file has a `+project`, `@context` or `(A)` priority.

## Where it reads and writes

In order of precedence:

1. Environment variables `TODO_DIR`, `TODO_FILE` and `DONE_FILE`
2. `~/.todo/config` or `~/.todo.cfg`, the same files `todo.sh` uses
3. `~/.todo` is the default directory

If the todo file lives in a git repository, the app runs `git pull --rebase --autostash` when it starts. Every change is committed on its own (`todo: add ...`, `todo: done ...`, and so on), and the commit is pushed straight away.

## Settings

Settings are read from environment variables first, then from `~/.todo/config` (the same file `todo.sh` uses, with `KEY=value` lines):

- `TODO_HEIGHT`: todo rows shown in the list. Default `10`. The app adds the rows for its border, keymap and, when the file has projects, contexts or priorities, the filter tabs, so the terminal space it takes is a little larger.
- `TODO_THEME`: color theme, one of `nord` (default), `gruvbox` or `solarized`, or the name of your own theme (below). An unknown name falls back to `nord` with a message on the status line.

## Custom themes

A theme is a file `~/.todo/themes/<name>.theme` with one `key = #rrggbb` per line. Keys you leave out keep their nord color, and `#` at the start of a line is a comment:

```
# ~/.todo/themes/mine.theme
bg = #1d1f21
accent = #81a2be
priority_a = #cc6666
```

Then set `TODO_THEME=mine`. A theme file with the same name as a built-in one wins over it. A bad line shows its line number on the status line.

| Key | Colors |
|---|---|
| `bg` | Background of the whole app |
| `fg` | Plain text, and the values not selected in the filter |
| `muted` | Done items, the help line, and the inactive filter tabs |
| `border` | The frame and the rules under the tabs and values |
| `accent` | The active tab, the prompt, and the filter note under the keymap |
| `selected_bg` | Background of the selected todo and selected filter value |
| `selected_fg` | Text of the selected todo and selected filter value |
| `project` | `+project` words |
| `context` | `@context` words |
| `error` | The status line messages |
| `priority_a` | The `(A)` marker at the start of a line |
| `priority_b` | The `(B)` marker at the start of a line |
| `priority_c` | The `(C)` marker at the start of a line |

Priorities below C keep the `fg` color.

# Installing


## Requirements

- **`git`** on your `PATH`. The app calls `git` for the pull at startup and for every commit and push. The sync only happens when the todo directory is a git repository; otherwise the app works without `git`.
  - Linux and macOS: install `git` from your package manager or Xcode Command Line Tools.
  - Windows: install [Git for Windows](https://gitforwindows.org/) and make sure `git.exe` is on `PATH` (its installer offers this by default). Push over HTTPS uses Git Credential Manager, which Git for Windows includes.
- **A terminal with raw mode and ANSI support.** Windows Terminal or the classic console on Windows 10 and later.
- **Home directory:** `$HOME`, or `%USERPROFILE%` on Windows when `HOME` is unset. Config files and the default `.todo` directory are looked up there.

## Installing without Nix

To install it on your `PATH` from crates.io:

```sh
cargo install todo-txt-rs  # installs ~/.cargo/bin/todo
```

```sh
cargo build --release   # binary at target/release/todo
```

Or from a local checkout:

```sh
cargo install --path .  # installs ~/.cargo/bin/todo
```

## Installing with Nix

### Npins

Track the repository with [npins](https://github.com/andir/npins):

```sh
npins add github TonioGela todo-txt-rs --name todo-txt-rs
```

Then use the pin in your `default.nix`:

```nix
let
  sources = import ./npins;
  pkgs = import sources.nixpkgs { };
  todo = import sources.todo-txt-rs { inherit pkgs; };
in
todo
```

Run `npins update todo-txt-rs` to move to the latest release. To track the latest commit on `main` instead, add `--branch main` to the `npins add` command.

### Tack

Pin the repository with `tack` from your configuration directory:

```sh
tack add todo-txt-rs github:TonioGela/todo-txt-rs --fetch --tag 'v{version}'
tack update
```

This follows the newest `v*` release. Leave out `--tag 'v{version}'` to follow the latest commit on `main`.

Then use the pin in your `default.nix`:

```nix
let
  tack = import ./.tack;
  pkgs = import tack.nixpkgs { };
  todo = import tack.todo-txt-rs { inherit pkgs; };
in
todo
```

Run `tack update` to move to the newest release.

### fetchFromGithub

From your own Nix configuration, fetch the repository with `fetchFromGitHub`. Use a commit or tag in `rev`; `hash` starts as `lib.fakeHash`, and Nix prints the right value on the first build:

```nix
let
  todoSrc = pkgs.fetchFromGitHub {
    owner = "TonioGela";
    repo = "todo-txt-rs";
    rev = "<commit or tag>";
    hash = lib.fakeHash;
  };
  todo = import todoSrc { inherit pkgs; };
in
{
  environment.systemPackages = [ todo ];
}
```

### flakes

```sh
nix run github:TonioGela/todo-txt-rs
```

## Building with Nix

The build uses the `nixpkgs` pinned in `.tack/`. No flakes needed.

```sh
nix-build              # builds ./result/bin/todo
./result/bin/todo
```

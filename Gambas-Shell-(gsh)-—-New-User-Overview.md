## Gambas Shell (gsh) — New User Overview

### What is gsh?

Gambas Shell (aka *gsh*) is a versatile command-line shell that operates similarly to Bash or sh, but it leverages **Gambas 3 BASIC syntax** along with extensions for pipelines and redirection. It’s designed for both interactive use and scripting, making experimentation and development more seamless and expressive.

### Key Features

* **Familiar syntax with added power**
  Use complete Gambas-style code blocks (`for-next`, `if-endif`, `do…done`, etc.) or single-line statements. It integrates shell functionality with structured scripting.

* **Persistent, shared state**
  Maintains an **in-memory database** of global variables (\$var notation) and functions, which can be saved to disk and shared across sessions or processes.

* **Dynamic plugin loading**
  gsh automatically searches and loads plugin modules (subs, classes, structs, scripts) dynamically from designated directories like `~/vars/...` and `/usr/share/gsh/...`, in prioritized order ([See file and directory overview](https://github.com/justlostintime/GambasShell/wiki/Files%2C-Directories-with-Overview)).

* **Seamless file and variable redirection**
  You can redirect input/output to both files and global variables or functions, thanks to the persistent in-memory storage.

* **Extensible CLI operations**
  Common shell tasks are simplified with built-in commands:

  * `browse`: open file manager
  * `google`: perform a web search in your browser
  * `toclipboard` (`tcb`): copy content to clipboard
  * `fromclipboard` (`fcb`): retrieve clipboard content or store it to variables or files ([lists.gambas-basic.org](https://lists.gambas-basic.org/pipermail/user/2022-January/075050.html)).

### System Requirements & Installation

* **Gambas Shell version 1.8.5 (gsh)**
  Requires **Gambas 3.22 or newer**, including components like `gambas3-runtime`, `gambas3-dev-tools`, `gambas3-scripter`, `gambas3-gb.highlight`, `gambas3-gb-args`, among others.

* **Installation methods**

  * **AppImage** (easiest): Download and run `gsh-1.8.5-x86_64.AppImage` from the [release page](https://github.com/justlostintime/gsh/releases/tag/v1.8.5). It includes Gambas, so nothing else has to be installed.
  * **Release packages**: Download the .deb from the [release page](https://github.com/justlostintime/gsh/releases/tag/v1.8.5) and install it with `sudo apt install ./<file>`:
    [gsh_1.8.5-0ubuntu16_all.deb](https://github.com/justlostintime/gsh/releases/download/v1.8.5/gsh_1.8.5-0ubuntu16_all.deb) for Ubuntu,
    [gsh_1.8.5-16_all.deb](https://github.com/justlostintime/gsh/releases/download/v1.8.5/gsh_1.8.5-16_all.deb) for Debian.
  * **Package installations**: For Debian/Ubuntu and derivatives, add the PPA via `curl … KEY.gpg` and `gsh.list`, then install with `apt install gsh`.
  * The older `gshinstall` approach is deprecated.

### Getting Started Tips

* **Make it your default shell**
  Add `/usr/bin/gsh` to `/etc/shells`, then run `chsh -s /usr/bin/gsh`. Log out and log back in to apply .

* **Profile and startup behavior**

  * `~/vars/profile.gsh` runs during installation and sets up aliases and environment defaults.
  * `~/.gshrc` acts like `.bashrc`, executed at every startup.
  * `~/vars/subs/onstart` and `~/vars/subs/onexit` are plugin scripts executing at session start and exit, respectively (e.g. `onstart` can show a fortune message and set the prompt style) ([See Overview of files](https://github.com/justlostintime/GambasShell/wiki/Files%2C-Directories-with-Overview)).

* **Best practices**

  * Use `clearsubs` when upgrading across major versions to avoid residual in-memory functions, and `savesubs` to backup your subs/scripts.
  * For unexpected behavior, delete `~/vars/gsh.image` and `/dev/shm/gsh*` to reset the shell state.

* **Explore examples**
  Browse example scripts and usage samples via the wiki’s "*Getting Started Guide*" and "*Examples*" sections.

---

### Topics Table

| Topic              | Summary                                           |
| ------------------ | ------------------------------------------------- |
| *Shell language*   | Gambas 3 BASIC + shell features                   |
| *State management* | Persistent variables/functions via in-memory DB   |
| *Dynamic modules*  | Auto-load of plugins and scripts                  |
| *Requirements*     | Gambas 3.22 >, necessary libs installed          |
| *Install options*  | AppImage, .deb from the release page, or PPA; old installer deprecated |
| *Setup*            | Profile templates, aliases, startup plugins       |
| *Workflow tips*    | Use clearsubs, savesubs, reset image when needed  |
| *Extras*           | Built-ins like browse, google, clipboard commands |

---
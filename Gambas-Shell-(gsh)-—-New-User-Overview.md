## Gambas Shell (gsh) — New User Overview

### What is gsh?

Gambas Shell (aka *gsh*) is a versatile command-line shell that operates similarly to Bash or sh, but it leverages **Gambas 3 BASIC syntax** along with extensions for pipelines and redirection ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]). It’s designed for both interactive use and scripting, making experimentation and development more seamless and expressive.

### Key Features

* **Familiar syntax with added power**
  Use complete Gambas-style code blocks (`for-next`, `if-endif`, `do…done`, etc.) or single-line statements. It integrates shell functionality with structured scripting ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).

* **Persistent, shared state**
  Maintains an **in-memory database** of global variables (\$var notation) and functions, which can be saved to disk and shared across sessions or processes ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).

* **Dynamic plugin loading**
  gsh automatically searches and loads plugin modules (subs, classes, structs, scripts) dynamically from designated directories like `~/vars/...` and `/usr/share/gsh/...`, in prioritized order ([[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki/Files%2C-Directories-with-Overview?utm_source=chatgpt.com)][3]).

* **Seamless file and variable redirection**
  You can redirect input/output to both files and global variables or functions, thanks to the persistent in-memory storage ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).

* **Extensible CLI operations**
  Common shell tasks are simplified with built-in commands:

  * `browse`: open file manager
  * `google`: perform a web search in your browser
  * `toclipboard` (`tcb`): copy content to clipboard
  * `fromclipboard` (`fcb`): retrieve clipboard content or store it to variables or files ([[GitHub](https://github.com/justlostintime/GambasShell?utm_source=chatgpt.com)][4], [[lists.gambas-basic.org](https://lists.gambas-basic.org/pipermail/user/2022-January/075050.html?utm_source=chatgpt.com)][5]).

### System Requirements & Installation

* **Gambas version**
  Requires **Gambas 3.18.4 or newer**, including components like `gambas3-runtime`, `gambas3-dev-tools`, `gambas3-scripter`, `gambas3-gb.highlight`, `gambas3-gb-args`, among others ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).

* **Installation methods**

  * **AppImage** (easiest): Download and run `gsh.appimage` (e.g. version 1.6.2.13 as of June 23, 2024) ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1], [[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).
  * **Package installations**: For Debian/Ubuntu and derivatives, add the PPA via `curl … KEY.gpg` and `gsh.list`, then install with `apt install gsh` ([[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).
  * The older `gshinstall` approach is deprecated ([[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com)][2]).

### Getting Started Tips

* **Make it your default shell**
  Add `/usr/bin/gsh` to `/etc/shells`, then run `chsh -s /usr/bin/gsh`. Log out and log back in to apply ([[GitHub](https://github.com/justlostintime/GambasShell?utm_source=chatgpt.com)][4]).

* **Profile and startup behavior**

  * `~/vars/profile.gsh` runs during installation and sets up aliases and environment defaults.
  * `~/.gshrc` acts like `.bashrc`, executed at every startup.
  * `~/vars/subs/onstart` and `~/vars/subs/onexit` are plugin scripts executing at session start and exit, respectively (e.g. `onstart` can show a fortune message and set the prompt style) ([[GitHub Wiki See](https://github-wiki-see.page/m/justlostintime/GambasShell/wiki/Files%2C-Directories-with-Overview?utm_source=chatgpt.com)][3]).

* **Best practices**

  * Use `clearsubs` when upgrading across major versions to avoid residual in-memory functions, and `savesubs` to back up your subs/scripts ([[GitHub](https://github.com/justlostintime/GambasShell?utm_source=chatgpt.com)][4]).
  * For unexpected behavior, delete `~/vars/gsh.image` and `/dev/shm/gsh*` to reset the shell state ([[GitHub](https://github.com/justlostintime/GambasShell?utm_source=chatgpt.com)][4]).

* **Explore examples**
  Browse example scripts and usage samples via the wiki’s "*Getting Started Guide*" and "*Examples*" sections ([[GitHub](https://github.com/justlostintime/gambasshell/wiki)][1]).

---

### Topics Table

| Topic              | Summary                                           |
| ------------------ | ------------------------------------------------- |
| *Shell language*   | Gambas 3 BASIC + shell features                   |
| *State management* | Persistent variables/functions via in-memory DB   |
| *Dynamic modules*  | Auto-load of plugins and scripts                  |
| *Requirements*     | Gambas 3.18.4+, necessary libs installed          |
| *Install options*  | AppImage or PPA; old installer deprecated         |
| *Setup*            | Profile templates, aliases, startup plugins       |
| *Workflow tips*    | Use clearsubs, savesubs, reset image when needed  |
| *Extras*           | Built-ins like browse, google, clipboard commands |

---

[1]: https://github.com/justlostintime/gambasshell/wiki "Home · justlostintime/GambasShell Wiki · GitHub"
[2]: https://github-wiki-see.page/m/justlostintime/GambasShell/wiki?utm_source=chatgpt.com "Home - justlostintime/GambasShell GitHub Wiki"
[3]: https://github-wiki-see.page/m/justlostintime/GambasShell/wiki/Files%2C-Directories-with-Overview?utm_source=chatgpt.com "Files, Directories with Overview - justlostintime/GambasShell GitHub ..."
[4]: https://github.com/justlostintime/GambasShell?utm_source=chatgpt.com "justlostintime/GambasShell: Gambas shell gsh for linux a ... - GitHub"
[5]: https://lists.gambas-basic.org/pipermail/user/2022-January/075050.html?utm_source=chatgpt.com "[Gambas-user] Gambas Linux Shell - GSH"
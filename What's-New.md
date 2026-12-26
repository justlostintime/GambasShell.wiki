## Update 1.8.5 The AppImage runs without Gambas installed
The 1.8.5 AppImage contains the Gambas runtime, the SharedMem and Scripter libraries, readline, less and dash.
It runs on Ubuntu 22.04, 24.04 and 26.04, Debian 13, Fedora 44, Mageia 9, Arch Linux, openSUSE Leap 15.6 and Tumbleweed, and Slackware 15.0 without Gambas installed. The packages need Gambas 3.22 or later; they were tested on Ubuntu 24.04, Fedora 44 and openSUSE Leap 15.6 and Tumbleweed. Mageia 9 only has Gambas 3.18, use the AppImage there.
```
   curl -LO https://github.com/justlostintime/gsh/releases/download/v1.8.5/gsh-1.8.5-x86_64.AppImage
   chmod +x gsh-1.8.5-x86_64.AppImage
   ./gsh-1.8.5-x86_64.AppImage
```
The .deb packages are on the same [release page](https://github.com/justlostintime/gsh/releases/tag/v1.8.5), for Ubuntu:
```
   curl -LO https://github.com/justlostintime/gsh/releases/download/v1.8.5/gsh_1.8.5-0ubuntu23_all.deb
   sudo apt install ./gsh_1.8.5-0ubuntu23_all.deb
```
and for Debian:
```
   curl -LO https://github.com/justlostintime/gsh/releases/download/v1.8.5/gsh_1.8.5-23_all.deb
   sudo apt install ./gsh_1.8.5-23_all.deb
```
Changes for the AppImage:
- readline is loaded as libreadline.so, so any readline version works (readline 7 on openSUSE Leap 15.6); the AppImage includes it
- the system subs, classes and structures are found inside the AppImage, through `$APPDIR`
- Shell uses the bundled dash inside the AppImage, so gbc3 and the other bundled programs are found
- a sub run as a command in a pipe (`!mysub | cat`), runvar and `@var(...)` start the bundled gsh
- help uses the bundled less
- Gambas help needs the system CA certificates; on minimal Ubuntu, Debian and Slackware installs, install `ca-certificates`
- the packages depend on less, on the readline development package that provides libreadline.so (libreadline-dev, readline-devel,
  lib64readline-devel on Mageia) and on gambas3-dev-tools (gambas3-devel on Mageia) for the gbc3 compiler; the .deb packages also on ca-certificates
- the AppImage is built for Ubuntu 24.04 with the Gambas master repository, see
  [Building the AppImage](https://github.com/justlostintime/GambasShell/wiki/Documentation#building-the-appimage)

Libraries in the [PPA](https://github.com/justlostintime/ppa), packaged for every distribution:
- westwood-sharedmem 3.25.0, included in gsh; its symbol table class is now SharedMemSymbolTable, so a program can use both the sharedmem and the shmmem library
- westwood-gb-scripter 3.22.6, included in gsh, finds its libraries inside the AppImage and caches compiled programs; 3.22.6 compiles a cached program again when a library it uses changes; 3.22.5 compiles about 2.5 ms faster, it no longer starts `rm` to remove the previous temporary project
- westwood-shmmem 2.4.2, see the [ShmMem wiki](https://github.com/justlostintime/shmmem/wiki)

The gsh package contains the same library files, install gsh or the separate library packages, not both.

The line being typed is coloured as it is typed:
- Gambas code with the Gambas highlighter, command lines with the shell highlighter; on a line with several commands
  separated by `:;` each part has its own colours
- only colours are added, the characters stay as typed; long lines that wrap, vi and emacs editing, completion and
  history all work with the colours
- on by default, `$usehighlight` is private to each session: `$usehighlight = false` turns it off for one session, set it
  in onstart to change it for every session, see
  [Highlighting as you type](https://github.com/justlostintime/GambasShell/wiki/Documentation#highlighting-as-you-type)
- the escape sequences of the prompt are marked for readline, so long lines are edited correctly with a coloured prompt;
  `set horizontal-scroll-mode on` in .inputrc is no longer needed
- the end of a block, such as `End If`, `Next` or `Wend`, is redrawn at the indent of the block it closes, with no blank line after it (package revisions 4 and 5)
- upgrading from a version before 1.8.5: highlighting was stored as off, run `update` after installing to load the new profile, which turns it on for every session (package revision 5)
- resizing the window while you type no longer draws a second prompt on the same line (package revision 6)
- varwatch, installed in /usr/share/gsh/scripts, redraws the whole screen at the new size when the terminal is resized, see [varwatch](https://github.com/justlostintime/GambasShell/wiki/Documentation#varwatch-watch-the-shared-variables-live) (package revision 7)
- programs started from gsh get the size of the terminal after a resize: gsh and readline no longer export LINES and COLUMNS, which ncurses programs such as varwatch and htop took over the real size; varwatch redraws once the size settles and works on narrow screens (package revision 8)
- highlighted listings use the terminal's own foreground and background colours instead of the theme's black (package revision 8)
- `list`, `lsubs` and `lclass` print the code indented the way the IDE does, under a comment line naming the sub or class and its file; `list` with no name shows only the last program, not every lambda before it (package revision 8)
- when `help` finds several matches, choose one with Up/Down and Enter or type its number, Esc goes back to the prompt, see [Help System](https://github.com/justlostintime/GambasShell/wiki/Documentation#help-system---gambasgshlinux-cli-combined) (package revision 8)
- with newer Gambas versions, where `RegExp.Match` only matches at the start of the string, highlighting as you type again leaves lines with tabs, control or wide characters alone, and `name(` after a sub in a sh style line is reported again (package revision 8)
- varwatch_gui, installed next to varwatch, shows the shared variables in a window with a filter, sorting by any column and the whole value on a double click, see [varwatch_gui](https://github.com/justlostintime/GambasShell/wiki/Documentation#varwatch_gui-watch-the-shared-variables-in-a-window); varwatch and varwatch_gui start with `#!/usr/bin/env -S gsh -u --` (package revision 8)
- killing a script started by `gsh -u`, the first line of compiled scripts, ends the script too: gsh -u passes SIGTERM, SIGHUP, SIGINT and SIGQUIT on to it, before the script went on running (package revision 8)
- `restart` clears the cached subs and classes and starts gsh again in the same terminal, so subs and classes changed on disk are compiled again without leaving gsh, see [restart](https://github.com/justlostintime/GambasShell/wiki/Documentation#restart-clears-the-cached-subs-and-classes-and-starts-gsh-again-in-place)
- varwatch_tray puts an icon in the desktop panel's notification area: a click opens varwatch_gui, another closes it, the package starts it at login, its menu turns that off for one user, see [varwatch_tray](https://github.com/justlostintime/GambasShell/wiki/Documentation#varwatch_tray-varwatch_gui-from-the-panel) (package revision 9)
- varwatch and varwatch_gui work before any gsh runs: they make the segment the way gsh does and load gsh's image, a gsh started later finds its variables, see [varwatch](https://github.com/justlostintime/GambasShell/wiki/Documentation#varwatch-watch-the-shared-variables-live) (package revision 9)
- the varwatch_tray right click menu shows in the desktop panel: it is exported over DBus, before the panel showed no menu (package revision 10)
- varwatch_gui adds, edits and frees variables: an Add button, and View, Edit, Remove and Help in the right click menu of a variable; values are typed as String, Integer, Long, Float, Boolean, Date or a Gambas expression for arrays and collections, and keep their types; gsh's own variables cannot be removed, see [varwatch_gui](https://github.com/justlostintime/GambasShell/wiki/Documentation#varwatch_gui-watch-the-shared-variables-in-a-window) (package revision 11)
- `clearvars` keeps `$envresync`, `$lasthelp`, `$lasthtmlhelp` and `$laststatus`, which gsh uses itself; varwatch and varwatch_gui show arrays of numbers, which made them fail (package revision 11)
- compiled programs are reused across sessions: the westwood-gb-scripter 3.22.5 library keeps them in `~/.cache/gambas3/gb.scripter` and removes those not used for 30 days, so a line, a script and the programs gsh runs at startup are compiled once, not in every session; several gsh sessions can use the cache at the same time; compiled subs and classes are cached the same way in `~/.cache/gambas3/gsh`, see [Compiled programs are cached](https://github.com/justlostintime/GambasShell/wiki/Documentation#compiled-programs-are-cached) (package revision 12)
- donut_gui, installed in /usr/share/gsh/scripts, draws the spinning donut in a window: pixels with smooth lighting and a shifting colour, it follows the window size, `+` and `-` change the scale, Space pauses, see [donut_gui](https://github.com/justlostintime/GambasShell/wiki/Documentation#donut_gui-the-donut-in-a-window) (package revision 13)
- gsh bundles westwood-sharedmem 3.25.0 and westwood-gb-scripter 3.22.6: a program cached before a library upgrade is compiled again instead of failing with `Cannot open file` for the old library (package revision 14)
- `gsh -S` gives the session a private copy of the shared memory: a segment of its own, loaded from the image and never saved. Its lines, blocks, subs in pipes and runvar all use it; before, each line ran in new empty memory and a variable set on one line was not found on the next. A script compiled in a `-S` gsh gets a copy of the image when it runs (package revision 15)
- gsh bundles westwood-shmmem 2.4.2, the notify fix: a process's notify queue is freed only after it left every watched variable's list, so a process that ended or closed its segment no longer leaves "the list was freed" errors or a queue growing unread
- `gsh -u`, the first line of compiled scripts, sleeps until the script ends or a signal comes; before, it woke 10 times a second for as long as the script ran (package revision 17)
- `playground` gets its examples and their index from [their own repository](https://github.com/justlostintime/gambas-playground-examples), where all of them are collected; without a connection it uses the saved index (package revision 18)
- `restart` and `update` work in the AppImage; before, gsh ended with `restart failed, 2`. The AppImage now contains the Gambas of [gambas-westwood](https://gitlab.com/justlostintime/gambas-westwood), whose JIT compiles with the included TinyCC (libtcc): no C compiler is needed, and the message `no compiler found. JIT is disabled.` is gone (package revision 19).
- With the AppImage on a computer where gsh is also installed, your own subs, classes and structs are used by `lany`, `clearsubs` and `update`; before, those of the installed gsh hid them, and `update` asked to save subs that had not changed (package revision 20).
- A line that starts with your own sub is a command line when it has a pipe or a redirect, `mysub a 2>&1 | cat` or `mysub > file`; the `!` in front is no longer needed. Put `|`, `<` and `>` in quotes or brackets when they belong to an argument. `cd` with a pipe or a redirect is now a clear error, because it could not change the directory (package revision 21).
- Pipes no longer hang when a command ends very quickly; before, the next command sometimes waited for ever for the end of its input, mostly on a busy computer (package revision 21).
- Error messages are no longer cut in two by the normal output with `2>&1`, `&|`, `&|>` and `&|<`, both arrive in the order they were written; `./command` works after `&|`, `&|>` and `&|<` (package revision 21).
- gsh bundles westwood-shmmem 2.4.3: a program that fails, or closes its segment while it holds the lock, no longer leaves the shared memory locked for the others; no variable is lost when names collide; programs using the same queue or list at once no longer block each other; the first save makes `~/vars`. Log out and in after the update (package revision 23).

Other fixes:
- Gambas help pages are converted to text by the new `htmltotext` sub, with the gb.xml.html component: html2text is no
  longer needed, the different html2text programs of Fedora, openSUSE and Arch Linux did not work. Other subs can call it,
  `HtmlToText(sHtml, Width)`, and `gethtmlastext` uses it too
- a sub defined inside a `{ ... }` block is part of the program built for the block, it is not added to the shell
- the Fedora, Mageia and openSUSE packages work: gsh installs its libraries in /usr/lib/gambas3/westwood on every system
  and loads them by their full path, Gambas on these systems only searches /usr/lib64/gambas3; the rpm packages no longer
  claim /usr/lib, which Fedora refused

## Update 1.7.2.07 Provided optimizations, fixes and highlighting. 
![example of text highlighting](https://github.com/justlostintime/GambasShell/blob/master/Screenshot%20at%202026-09-20%2015-28-04.png)
<br>You can run a sample from the appimage:
```
   curl -o gsh.appimage https://raw.githubusercontent.com/justlostintime/ppa/main/appimage/gsh-1.7.2-x86_64.AppImage
   chmod 777 gsh.appimage
   ./gsh.appimage
```
This release requires Gambas 3.21 or greater. Use older versions of gsh if required for older versions of Gambas3. You can get the latest Stable or Master version of Gambas3 for your distribution by following these direction from the gambas wiki: <br>
[Mint LMDE/Debian from binary](https://gambaswiki.org/wiki/install/debian#t2) or [Mint/Ubuntu from binary](https://gambaswiki.org/wiki/install/ubuntu#t2)
<br>Otherwise please see [All Binary Distributions](http://download.opensuse.org/repositories/home:/gambas:/master/) for your distribution binary package. both stable and Master versions are available for : Archlinux,Fedora,Opensuse,Debian, xubuntu.

## Update 1.6.3.7 Provides numerous fixes and updates to work well with gambas 3.20.x and above
Updated to use nerd font for better prompts
Using NotoSansM Nerd Font Mono Regular to get the fancy prompts;
![Fancy Screen](https://github.com/justlostintime/GambasShell/blob/master/Screenshot%20at%202025-06-05%2015-45-13.png)
```
   curl -o gsh.appimage https://raw.githubusercontent.com/justlostintime/ppa/main/appimage/gsh-1.6.3-x86_64.AppImage
   chmod 777 gsh.appimage
   ./gsh.appimage
```
To make gsh you default shell you still need to install one of the native packages from
``` 
  curl -O  https://raw.githubusercontent.com/justlostintime/ppa/main/{Your distro}/gsh[-_]1.6.3{distro naming}
```
### Images examples
```
curl -O  https://raw.githubusercontent.com/justlostintime/ppa/main/debian/gsh_1.6.3-8_all.deb
curl -O  https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/gsh_1.6.3-0ubuntu8_all.deb
```

## Update 1.6.2.13 Provides an appimage to allow a testdrive of the app
With appimage version of the gsh it is not possible to make it your default shell.
```
   curl -o gsh.appimage https://raw.githubusercontent.com/justlostintime/ppa/main/appimage/gsh-1.6.2-x86_64.AppImage
   chmod 777 gsh.appimage
   ./gsh.appimage
```

To make gsh you default shell you still need to install one of the native packages from
``` 
  curl -O  https://raw.githubusercontent.com/justlostintime/ppa/main/{Your distro}/gsh[-_]1.6.2{distro naming}
```
See the root document for information on adding the PPA to your package source list.

## Update 1.6.2    Remove requirement for gb.scripter and sharedmem components
No longer required SharedMem or gb.scripter be installed
Many Bug fixes and updated
Updated to support 3.19 release of gambas, Used older release if before this date
or install gamabas from  the gambas daily PPA

## Update 1.5.3.26 Bug fixes and enhancement
Fixed support for pipelines and tee fitting\
Fixed Support for alias replacement, mult-statement lines\
Added paths for, sub/class/struct search locations\
Cleaned up a documented many functions\
Improved stability, in daily use now for 2 years\
Removed limit of 20 parameters in Aliases with parameters

## Many updates 1.3.111
add Support << for inline input\
add Support <<< for inputting a string into a process\
cleanup process management\
bug fixes

## Note before installing Gambas 3.17 and above 04/10/2022
Due to a bug fix in Gambas 3.17, a bug was introduced into gsh < 1.3.106.
The WAIT implementation was changed in Gambas 3.17 and above Requiring a fix to
gsh.
Ensure gsh 1.3.106 or above in installed before moving to Gambas 3.17 or above, if possible.

## Special Note 02/20/2022
If you find that your alias substitution has stopped working and if you are using the latest PPA: gambas daily, there was a change in gambas3 as to how objects are written to memory, which seems to making the alias process fail. So to fix this you need to make sure that /dev/shm/ is empty and then ~/vars/gsh.image is deleted. The image contains the environment and used the old object format.

## Release  1.3.105
Many Updates and improved stability!
Extended some cli shell functionality.\
Extended the brace expansion, such that leading zero padding and bash 4 like 'step' may be added:
```
  for each s as integer in $"0..1000..5"
```
Will enumerate from 0 to 1000 step 5.\
 
One point here is that cli lines containing filename or parameters  with -+ etc embedded must be enclosed in quotes.


## Release  1.3.98
Updates to variable and function identifiers to correctly allow _ or $ as part of the name, be careful as a $ in front still
caused the use of shell variables.\
Added function objdef which will return the text class/type name of an object of variable.\
Cleaned up using a variable as a function, parameter passing using $0...$n\
Calls now return string[] one entry for each line returned
```
   $a = "for i as integer = 0 to 9\nprint i;;$0;;\nnext"
   ?? @a("This msg")
outputs:
   0 This msg 1 This msg 2 This msg 3 This msg 4 This msg 5 This msg 6 This msg 7 This msg 8 This msg 9 This msg
```
## Cleaner, hopefully more complete update process

## Extended editable datatypes, improved display of more, datatypes

## Automated update process more completely
Corrected how gsh detected new updates, correctly updates the base subs and classes of the gsh environment.

## ClearSubs and ClearClass , lsubs, lclass updated
clearsubs and clearclass  both now prompt for unsaved classes
lcass, lsub both now display in same formatted way

## Cli command line can now be inline with Gambas/gsh statements
It is now possible to include a linux command line into a gambas statement with the use of back ticks \`
as a simple example:
```
if `ls -l | tr [a-z] [A-Z] > $a` = 0 then
    print $a
else
    echo the command failed
endif
```
Unlike bash, csh and sh, back ticks return the exit code of the last command executed.

## Added some Useful Plugins/commands
google - search for info online and display results in the firefox browser

    google "New Socks"

toclipboard - Copy a file to the clipboard, this used the xclip cli to do this, it must be installed. There is an alias tcb that can be used as a short form.

    tcb Thisfile                       ' Copy this file to the clipboard
    toclipboard ThisFile

fromclipboard - copy the clipboard to the standard out. Useful for directing the clipboard to other tasks. The is a shortform alias fcb.

    !fcb > "thisfile"                  ' copy to a file
    !fcb | tc [a-z] [A-Z] | less       ' pass contents to a process
    !fcb > $a                          ' To a global variable for use in a script
    fromclipboard                      ' just print it to the terminal

browse - open the system default file browser at the current or specified directory

    browse                             ' Opens the current directory with no wait
    browse /                           ' Opens the browser at the root directory


## Statement Seperator changed 
Statement seperators have changed from : to :; as gambas now supports 
name spaces which use the : to separate namespace from contained variables.

## Change in Linux cli variable passing
     {GambasVarName} - pass a gambas variable to the CLI
     $GshVariableName - pass gambas shell variable to the CLI

## Parameterized Alias format changed
```
defined as :
alias ifor()='for i as integer = 0 to &1:;&2:;next'
Used as:
ifor(20,"print \"this is an alias use\";;i:;print i+1")
Max of 20 parameters are allowed
parameters may be enclosed in "..." for complex information and may contain other aliases
:; is recognized in alias as statement separators.
(Updated: this version used : and '..', a ' now always starts a comment.)
```
## lambda and parameterized lambda format update
```
Lambda functions are defined starting with begin..end, lambda..end, {...}
Are used in scripts to create an executable code block.. see documentation
define as:
begin
  dim a as string = "Test String"
  print a
  end
or with parameters:
begin("one")
  dim a as string = "This Parm "&param[0]     ' prints This Parm one
  print a
  end
```
## Help now displays all of available help for gambas, gsh and plugins, first use is slow as it collects info

So a 'help str' will return:
```
NAME
Str$
String = Str$ ( Expression ) String = Str ( Expression )
Convert an expression into its printable string representation. It is the exact contrary of Val.
The current localization is used for converting numbers and dates.


Example
' Print on standard output or in a message
Public Const ON_STDOUT As Integer = 1
Public Const ON_MESSAGE As Integer = 2
Sub PrintOn(Where As Integer, What As Variant)
  If Where = ON_STDOUT Then
    Print What
  Else If Where = ON_MESSAGE Then
    Message(Str$(What))
  Endif
End

See also
    * Conversion_Functions
    * Localization_and_Translation_Functions
    * PRINT
```
## Made cli inteface more regular
passing gambas variables etc to cli is much more regular
```
sub clidemo
dim a as string = "this string"
echo a
echo {a}
echo {(a)}
echo {10*20}
echo 10*20
echo {(10*20)}
echo $"m{0..5}fil"
end
'now run it with:
clidemo
Outputs:
a
this string
this string
10*20
10*20
200
m0fil m1fil m2fil m3fil m4fil m5fil
```
## Expansion has been added As an example:
```
   for i as integer = 0 to 100
      echo count {i}  interates $"This{1..10}"
      next
or

  for each i as integer in $"0..100"
     echo {i}
     next
or 

  for each s as string in $"*/*"
    print "File name";; s;; "found"
    next
```
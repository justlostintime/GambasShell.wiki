<div title="header">

Gambas Shell V1.2

</div>

<font face="Liberation Sans, Arial, sans-serif"><font size="4" style="font-size: 16pt">**Gambas Shell gsh**</font></font>

<font face="Liberation Sans, Arial, sans-serif"><font size="4" style="font-size: 16pt">**Version 1.2**</font></font>

<font face="Liberation Sans, Arial, sans-serif"><font size="4" style="font-size: 16pt">**May 2020**</font></font>

<font face="Liberation Sans, Arial, sans-serif"><font size="4" style="font-size: 16pt">**Gambas Shell - gsh - 1.2 - Table of Contents**</font></font>

<div id="Table of Contents1" dir="ltr">

[Introduction 6](#__RefHeading___Toc209_2876409098)

[Requirements 8](#__RefHeading___Toc209_1961539047)

[Installation 9](#__RefHeading___Toc125_3216797651)

[Quick Overview 10](#__RefHeading___Toc354_2876409098)

[Getting Started 10](#__RefHeading___Toc215_2876409098)

[Getting Help Interactively for gsh 11](#__RefHeading___Toc217_2876409098)

[Overview of Interactive and Script Syntax 12](#__RefHeading___Toc220_2876409098)

[gsh Command Line Parameters 14](#__RefHeading___Toc222_2876409098)

[Keyboard Input and Configuration 15](#__RefHeading___Toc226_2829647683)

[Current working directory 15](#__RefHeading___Toc228_2829647683)

[File and path name expansion for Linux Cli commands 15](#__RefHeading___Toc230_2829647683)

[First Scripts: Examples 16](#__RefHeading___Toc332_2876409098)

[Let’s Print “hello world” 16](#__RefHeading___Toc338_2876409098)

[Let’s Print "hello world" Ten Times 16](#__RefHeading___Toc340_2876409098)

[Let’s Look at History 17](#__RefHeading___Toc342_2876409098)

[Let's Define a Function/Sub/Procedure 18](#__RefHeading___Toc344_2876409098)

[Let's Write a Simple Gambas Short Program Interactively 18](#__RefHeading___Toc346_2876409098)

[Let's Look at the edit Command 19](#__RefHeading___Toc348_2876409098)

[Summary of What We Learned So Far 20](#__RefHeading___Toc350_2876409098)

[Let's Look at the Shell Interface to Linux Commands 21](#__RefHeading___Toc352_2876409098)

[Let's Look at Aliases and Alias Substitution 22](#__RefHeading___Toc334_2876409098)

[Let's Look at Global Variables 23](#__RefHeading___Toc356_2876409098)

[Let's Look at Input and Output Redirection 24](#__RefHeading___Toc336_2876409098)

[Let's Look at Pipes 26](#__RefHeading___Toc360_2876409098)

[Summary of | and |> output messaging 26](#__RefHeading___Toc22_820234672)

[Now let's look at using pipes to have multiple input streams to a single task! 26](#__RefHeading___Toc606_1004977946)

[Summary of Pipes and Pipe Fitting or Tees as They Are Known in Some Shells 27](#__RefHeading___Toc26_820234672)

[Gambas Shell Reference 28](#__RefHeading___Toc29_820234672)

[How command classes and structures are handled 28](#__RefHeading___Toc232_2829647683)

[gsh.image 28](#__RefHeading___Toc31_820234672)

[profile.gsh contains system wide definitions 28](#__RefHeading___Toc234_2829647683)

[gsh.rc contains all user specific definitions 28](#__RefHeading___Toc236_2829647683)

[onstartup() executed at start of interactive session 28](#__RefHeading___Toc35_820234672)

[onexit() executed at end of interactive session 28](#__RefHeading___Toc134_2829647683)

[Global Variables 29](#__RefHeading___Toc37_820234672)

[$VarName = <value> 29](#__RefHeading___Toc39_820234672)

[$0 to $n gsh command line parameter 29](#__RefHeading___Toc105_222107296)

[$# gsh command line parameter count 29](#__RefHeading___Toc107_222107296)

[$result 29](#__RefHeading___Toc41_820234672)

[$trace 29](#__RefHeading___Toc43_820234672)

[$prompt 29](#__RefHeading___Toc45_820234672)

[$editor 30](#__RefHeading___Toc47_820234672)

[$hexeditor 30](#__RefHeading___Toc49_820234672)

[$alias 30](#__RefHeading___Toc51_820234672)

[$profile 30](#__RefHeading___Toc190_3705831925)

[$blockindent 30](#__RefHeading___Toc55_820234672)

[$maxhistory 30](#__RefHeading___Toc57_820234672)

[$historycurrent 30](#__RefHeading___Toc59_820234672)

[$history 30](#__RefHeading___Toc61_820234672)

[$pwd 30](#__RefHeading___Toc63_820234672)

[$env 30](#__RefHeading___Toc65_820234672)

[$helpdisplay 30](#__RefHeading___Toc67_820234672)

[$ 30](#__RefHeading___Toc608_1004977946)

[$UID 30](#__RefHeading___Toc610_1004977946)

[$GID 30](#__RefHeading___Toc612_1004977946)

[Shell operators 31](#__RefHeading___Toc45_3411073610)

[! or | Direct the stdout from one task/process/function to another 31](#__RefHeading___Toc614_1004977946)

[Input Output Redirection targets 32](#__RefHeading___Toc156_2829647683)

[Files: Files may be the source or destination of redirection. Specified as follows 32](#__RefHeading___Toc158_2829647683)

[Variables : Output or input may be send/recieved from/to any global variable 32](#__RefHeading___Toc160_2829647683)

[Functions: Output to any function who's parameter is a string 32](#__RefHeading___Toc162_2829647683)

[Functions: Input from any function that returns a string 32](#__RefHeading___Toc164_2829647683)

[Constants: Any string or numeric constant or inline array of such types 32](#__RefHeading___Toc166_2829647683)

[< Redirect input from file/sub/variable 32](#__RefHeading___Toc49_3411073610)

[> >> Redirect output to file/sub/variable 32](#__RefHeading___Toc51_3411073610)

[&> &>> Redirect Error Output to file/sub/variable 32](#__RefHeading___Toc53_3411073610)

[|< |> Pipe fitting output or input from multiple tasks/processes/functions 33](#__RefHeading___Toc55_3411073610)

[:> Store the return code from this process to a variable 33](#__RefHeading___Toc136_2829647683)

[HistoryEntryNumber! 33](#__RefHeading___Toc57_3411073610)

[[0]findpattern/replacepattern/ 33](#__RefHeading___Toc616_1004977946)

["#{expression}" 34](#__RefHeading___Toc618_1004977946)

[? Same as print 34](#__RefHeading___Toc63_3411073610)

[& Start the command/function as a detached process 34](#__RefHeading___Toc65_3411073610)

[Global Commands/Functions/Classes 35](#__RefHeading___Toc73_3411073610)

[get <Command> <Command> … <obsolete> 35](#__RefHeading___Toc75_3411073610)

[edit class|function|variable 35](#__RefHeading___Toc77_3411073610)

[run "Scriptname" 36](#__RefHeading___Toc624_1004977946)

[quit 36](#__RefHeading___Toc103_2315703034)

[alias text substitution of values before evaluation 37](#__RefHeading___Toc296_3411073610)

[compile <Output Script Name> 38](#__RefHeading___Toc298_3411073610)

[@GlobalVariableName(don't include $) 39](#__RefHeading___Toc300_3411073610)

[Parameters $0-$n and $# 39](#__RefHeading___Toc87_3411073610)

[Sub/Function/Procedure and Class/Structures 39](#__RefHeading___Toc626_1004977946)

[{ } or Lambda … end 40](#__RefHeading___Toc105_2315703034)

[Code Blocks Defined/Described 40](#__RefHeading___Toc620_1004977946)

[Commands – Plugins from subs/class/struct Directories 41](#__RefHeading___Toc93_3411073610)

[cd directorypath - change the current working directory 41](#__RefHeading___Toc95_3411073610)

[clear Clears the screen 41](#__RefHeading___Toc97_3411073610)

[clearclass Clears all classes and structures from the image 41](#__RefHeading___Toc238_2829647683)

[clearhist Clears the history of entered commands 41](#__RefHeading___Toc99_3411073610)

[clearsubs Clears all subs/functions/procedures from the image 41](#__RefHeading___Toc240_2829647683)

[compload Loads a gambas3 component into the image 41](#__RefHeading___Toc242_2829647683)

[fprint Print to a file the content of arrays or collections 41](#__RefHeading___Toc101_3411073610)

[getfile “FileName” Loads a binary copy of the file into a global variable 41](#__RefHeading___Toc103_3411073610)

[hist <start at><number of entries> Print a list input lines to the stdout 41](#__RefHeading___Toc105_3411073610)

[hh Lists the last 10 history entries only 42](#__RefHeading___Toc168_2829647683)

[jobs < pid | ON |OFF > Prints a list of current background jobs 42](#__RefHeading___Toc622_1004977946)

[lclass <GlobalClassname> - prints a list of global classes 42](#__RefHeading___Toc107_3411073610)

[lenv prints the current environment for exec 42](#__RefHeading___Toc109_3411073610)

[dbload <"ImageFileName"> Loads and uses a memory image from a file . 42](#__RefHeading___Toc192_3705831925)

[dbsave <"ImageFileName"> - Save the current image to a file 42](#__RefHeading___Toc170_2829647683)

[lprint Print the content of arrays, collections, Object or Classes 43](#__RefHeading___Toc113_3411073610)

[fprint Print the content of arrays, collections, Object or Classes to a file 43](#__RefHeading___Toc172_2829647683)

[lcompsub List all subs/functions compiled and loaded 43](#__RefHeading___Toc174_2829647683)

[lenv list the current environment 43](#__RefHeading___Toc176_2829647683)

[lnotify List the variables the current task is waiting to be notified on change 43](#__RefHeading___Toc178_2829647683)

[lsclasses List all the classes in the current environment 43](#__RefHeading___Toc115_3411073610)

[lsubs <GlobalSubName> - prints a list of global functions, subs, procs 43](#__RefHeading___Toc117_3411073610)

[lvars <$GlobalVarName> - list all variables or specific variable with content 43](#__RefHeading___Toc119_3411073610)

[readto(GlobalVar as string) For next command redirect output to variable 44](#__RefHeading___Toc123_3411073610)

[resetdefaults Reset the system variables to their default value 44](#__RefHeading___Toc125_3411073610)

[resetenv Reset the current image to default 44](#__RefHeading___Toc127_3411073610)

[savesubs save all or some of the subs in memory to the ~/vars/subs directory 44](#__RefHeading___Toc244_2829647683)

[saveclasses save all/some of the classes to ~/vars/class or ~/vars/struct directories 44](#__RefHeading___Toc246_2829647683)

[traceoff Turns off shell command tracing 44](#__RefHeading___Toc131_3411073610)

[traceon Turns on shell command tracing 44](#__RefHeading___Toc133_3411073610)

[vardel “$globalvar” - Delete a global variable/Sub/Class/Struct 44](#__RefHeading___Toc135_3411073610)

[varread $GlobalVarName <"filename"> - read a global variable value from a file 45](#__RefHeading___Toc107_2315703034)

[varrd read a list of global variables from their default filenames 45](#__RefHeading___Toc248_2829647683)

[varstat varname display<true|false> - displays info about a variable 45](#__RefHeading___Toc109_2315703034)

[varwrite $GlobalVarName <"filename"> - write a global variable value to a file 45](#__RefHeading___Toc141_3411073610)

[varwr Writes a list of global variables to their default files names 45](#__RefHeading___Toc250_2829647683)

[Job control 46](#__RefHeading___Toc188_2829647683)

[jobs on turns on the job control and recording 46](#__RefHeading___Toc252_2829647683)

[jobs off turn off the job control and recording 46](#__RefHeading___Toc254_2829647683)

[jobs pid Lists the current state of the job with pid(process id) 46](#__RefHeading___Toc256_2829647683)

[jobs by its self lists all terminated, running, suspended background jobs. 46](#__RefHeading___Toc258_2829647683)

[Sample Functions for Pipe Fitting 47](#__RefHeading___Toc148_3673232024)

[Sub filter() ' this is a simple filter to do upper to lower case 47](#__RefHeading___Toc306_3411073610)

[Sub injector(num as integer) Simple Example of a Data Injector 47](#__RefHeading___Toc308_3411073610)

[Sub Sink() ' simple example of a data sink receiver 48](#__RefHeading___Toc310_3411073610)

[Sample Functions for Stream Redirection 49](#__RefHeading___Toc150_3673232024)

[Sub DataSink(Data as string) ‘ example output data redirection sink 49](#__RefHeading___Toc152_3673232024)

[Sub DataSource(filename as string) as string ‘ example input redirection source 49](#__RefHeading___Toc154_3673232024)

</div>

# <a name="__RefHeading___Toc209_2876409098"></a>Introduction

Gambas Shell(**gsh**) is a general purpose shell much like bash or sh which may be used for interactive terminal sessions or job control. The major difference is the use of complete Gambas3 Basic syntax with a few exceptions that were required to be somewhat Posix compliant. Its real power is the ability to share data between running processes and to store the state and environment between invocations. **gsh** really brings into line a complete development and support environment based upon the single syntax and code base of Gambas.

Interactively function can be created and tested individually, and later compiled into a single Gambas script.

**gsh** required Gambas 3.14.90-3.15 be installed as its base Gambas release.

It only <span style="font-weight: normal">uses</span> the GAMBAS3-RUNTIME, **gambas3-eval-highlight.** No graphic classes are used at all.

But these can be <span style="font-weight: normal">used</span> if wanted or needed.

Some of the differences are that redirection is directed to and from global variable or functions. These variable work through an in-memory database. Global variables may be saved to and loaded from files. The functions may open and feed data from a file or to a file, for example.

The in-memory database is utilized throughout the shell to store persistent values and uses the dollar sign variable name($varname Case matters) notation throughout scripts and interactive sessions. This is important to understand as gsh compiles and executes blocks of code as they are completed from the command line or read from a script file. Only global variables persist between code blocks.

Code blocks are defined as any statement or statements containing Gambas syntax block as examples for-next, if-endif etc. A single line is also considered a complete code block for execution.

To allow programs to be entered for one time use lambda-end notation has been added to the valid syntax.

The remainder of this document attempts to describe the Gambas shell interface and general usage.

The development of this shell started as a test program and fun project for the in-memory database development and sort of just grew. I enjoy using it now in day-to-day operations at work and home. Enjoy!

Gambas shell 1.2 currently only supports a subset of Gambas syntax, outside of functions.

You can find Gambas syntax at:

<font color="#000080"><span lang="zxx"><u>[http://gambaswiki.org/wiki](http://gambaswiki.org/wiki)</u></span></font>

The shell extends this syntax with command extensions and interactive compilations.

# <a name="__RefHeading___Toc209_1961539047"></a>Requirements

Gsh has a few important requirements.

Gambas3 version 3.14.90 or greater

Gambas3 and C libraries

Gambas3 libs:

- gambas3-runtime >= 3.14.90

- gambas3-scripter >= 3.14.90

- gambas3-dev >= 3.14.90

- gambas3-gb-signal >= 3.14.90

- gambas3-gb-pcre >= 3.14.90

- gambas3-gb-eval-highlight >= 3.14.90

- gambas3-gb-args >= 3.14.90

C Libs

libreadline7 or greater version depending on your OS

GNU readline and history libraries

Libc6 or greater

Libpthread-2.27 or greater

sharedmem Component, included in the data section of gsh project files

An installable version of gsh and sharedmem are included the data section of project file

Optionally the fortune app can be installed as the onstart() default startup will try to run it….

# <a name="__RefHeading___Toc125_3216797651"></a>Installation

Sharedmem and gsh may be downloaded from

<font color="#000080"><span lang="zxx"><u>[<span style="font-variant: normal"><font face="Ubuntu"><font size="2" style="font-size: 10pt"><span style="letter-spacing: normal"><span style="font-style: normal">**https://github.com/justlostintime/GambasShell**</span></span></font></font></span>](https://github.com/justlostintime/GambasShell)</u></span></font>

<font color="#000080"><span lang="zxx"><font color="#000000"><span style="text-decoration: none">The Gambas Shell wiki can be found at</span></font></span></font>

<font color="#000080"><span lang="zxx"><u>[<span style="font-variant: normal"><font color="#5565af"><font face="Ubuntu"><font size="2" style="font-size: 10pt"><span style="letter-spacing: normal"><span style="font-style: normal">**https://github.com/justlostintime/GambasShell/wiki**</span></span></font></font></font></span>](https://github.com/justlostintime/GambasShell/wiki)</u></span></font>

Add repositories.

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**sudo add-apt-repository -y ppa:gambas-team/gambas-daily && sudo apt-get update**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">Install Gambas.</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**sudo apt install gambas3**</font></font>

Install shared memory library.

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**gambas3-westwood-sharedmem_3.14.87-0ubuntu1_all.deb**</font></font>

Install Gambas shell gsh.

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**gsh_1.2.30-0ubuntu1_all.deb**</font></font>

Make shell available as a login shell.

**Add an entry to the /**_**etc/**_<span style="font-style: normal">**shells**</span>

You must add the line

**/usr/bin/gsh**

to the end of the etc/shells file to enable gsh as a login shell

<span style="font-weight: normal">Then you may change the user’s default shell in the</span> **passwd** <span style="font-weight: normal">file or through the tool provided by your distro. Most distros include the 'chsh' command so the following command line should work</span>

<span style="font-weight: normal">sudo chsh -s /</span>_<span style="font-weight: normal">usr/</span>_<span style="font-style: normal"><span style="font-weight: normal">bin/gsh UserName</span></span>

# <a name="__RefHeading___Toc354_2876409098"></a>Quick Overview

### <a name="__RefHeading___Toc215_2876409098"></a>Getting Started

Download and install gsh. The project is available from the Gambas farm. The data section of the contains an install .deb and .rpm file to install both the gsh shell and sharedmem lib required to run the Gambas shell. Each should install the other requirements as dependencies.

Once installed you may change your default shell in your login configuration file. After you play with gsh for a while and are happy with it.

Gsh uses two directories, ~/vars where all the files are stored, and ~/bin where created scripts are stored by default. On first startup of the gsh it will create these directories if the don’t exist.

A copy of the default profile called profile.gsh will be copied into the ~/vars directory and loaded into and executed by gsh. This file defines most of the shell builtin commands. These commands are loaded as plugins after being compiled.

Three files will be created by the startup. These are:

**~/vars/gsh.image** – this is the default image used by the shell and will be updated as variables , functions and classes are added, as well as when gsh exits. This is the environment used by gsh on all future startups. The state of all global objects are stored here.

<span style="font-style: normal">**/dev/shm/UserNamegsh**</span> <span style="font-style: normal">– this is the storage are for the in memory database strings, arrays and objects</span>

<span style="font-style: normal">**/dev/shm/UserNamegshCol** </span><span style="font-style: normal">– this is the Index/Storage area used to store simple variables and storage pointers.</span>

These files are shared by all instances of the gsh shell for a single user, and may be used to communicate between tasks. It is possible to specify different shared memory databases at gsh start.

<span style="font-style: normal">When the gsh shell enters interactive mode, the onstart() function is executed. Commands and variables may be set here that are required by interactive sessions. The default startup tries to run</span> <span style="font-style: normal">**fortune**</span><span style="font-style: normal">...lol</span>

<span style="font-style: normal">The default onstart() function is defined in the profile.gsh script. Almost all editable functions and variables may be edited with the built in</span> <span style="font-style: normal">**edit**</span> <span style="font-style: normal">command.</span>

### <a name="__RefHeading___Toc217_2876409098"></a>Getting Help Interactively for gsh

**help** – basically this document and functions defined in **profile.gsh** command summary

or

**help** <command name> - command name will print a more detailed description

of the external commands loaded from the **profile.gsh**

### <a name="__RefHeading___Toc220_2876409098"></a>Overview of Interactive and Script Syntax

You may use most Gambas language and variables definitions.

Regular Gambas variables will not persist between command blocks. Only global variables will denoted with a starting $. Global variables are created and type set on first use and may not change type during their lifetime. Global variables may be removed using

**vardel $variablename**

then reassigned if data type changes.

**gsh** compiles and runs code blocks as a Gambas scripts unless the function or command has been compiled and loaded as a plugin. This happens automatically the first time a function compiles without error.

**USE**, **INCLUDE** and **EXTERN** may be used in each function definition. Unlike Gambas programs where they must be at the beginning of the file.

All Subs and Classes are automatically **PUBLIC** and defined as global.

Example Sub or Command definition

<font size="2" style="font-size: 10pt">**sub ex(parm1 as variant) as variant**</font>

<font size="2" style="font-size: 10pt">**USE gb.gui,mybiz.comp**</font>

<font size="2" style="font-size: 10pt">**extern malloc(size as integer, count as integer) as pointer in "libc:6"**</font>

<font size="2" style="font-size: 10pt">**Include xxx**</font>

<font size="2" style="font-size: 10pt">**while x=yy**</font>

<font size="2" style="font-size: 10pt">**......**</font>

<font size="2" style="font-size: 10pt">**......**</font>

<font size="2" style="font-size: 10pt">**wend**</font>

<font size="2" style="font-size: 10pt">**end**</font>

**gsh** takes care of creating and compiling the Gambas script correctly.

When a function or class compiles correctly, it is loaded into the shell as a plugin and may be directly executed from the command line in the context of the shell with access to all classes, etc. If changes are made to the function after the plugin is loaded then the plugin is ignored and the new version is executed as a script. Gambas can not unload a plugin so the changes are not internal to the shell until the next start of gsh.

You may use a lambda expression as the syntax of a single simple inline function. This allows the definition of local variables, etc within a script section. More on lambda later. Remember that script lines or blocks i.e. (such as **for-next** <span style="font-weight: normal">or</span> **while**<span style="font-weight: normal">-</span>**wend** structure or any Gambas language component with a **begin** – **end** structure) are executed as they are encountered in a script. They are each essentially treated as a separate module with a main function in Gambas terms.

For example

<font size="2" style="font-size: 10pt">**lambda**</font>

<font size="2" style="font-size: 10pt">**dim a as string**</font>

<font size="2" style="font-size: 10pt">**a = “hello world”**</font>

<font size="2" style="font-size: 10pt">**print a**</font>

<font size="2" style="font-size: 10pt">**end**</font>

Gambas variable are not accessible outside of a block. The above lamda function may also be expressed using global variables as follows. But remember that global variables are just that, available to every copy of gsh running for the current user upon creation.

<font size="2" style="font-size: 10pt">**$a = "Hello World"**</font>

<font size="2" style="font-size: 10pt">**? $a**</font>

This may not seem clear but writing a script full of individual lines is not the most efficient thing in the world.

For example, writing the following is quite inefficient because it executes each line as an individual block. "[" & editnum & "]" &

<font size="2" style="font-size: 10pt">**$a = 24**</font>

<font size="2" style="font-size: 10pt">**print $a**</font>

<font size="2" style="font-size: 10pt">**$b = $a**</font>

<font size="2" style="font-size: 10pt">**print $b**</font>

<font size="3" style="font-size: 12pt">This is better written as one block of code as follows, since it is executed as a single block of code.</font>

<font size="2" style="font-size: 10pt">**lambda**</font>

<font size="2" style="font-size: 10pt">**$a = 24**</font>

<font size="2" style="font-size: 10pt">**print $a**</font>

<font size="2" style="font-size: 10pt">**$b = $a**</font>

<font size="2" style="font-size: 10pt">**print $b**</font>

<font size="2" style="font-size: 10pt">**end**</font>

### <a name="__RefHeading___Toc222_2876409098"></a>gsh Command Line Parameters

--help Display the help pages

-a --about Display information about gsh

-C --cleanup Force the close of the in-memory database then reopen.

-c --command Used by the remote ssh or other access for Posix compliance, not used in other  
cases.

-d --service Run Shell as a service point

-D --dictsize Define the size of the space reserved for the in memory database dictionary.

The default size is 1.5m.

-f --from Execute the content of a global variable. The global variable may contain any **gsh**  
script

-h --help Get this information

-i --image Load a specific image from an image file upon start. The Image can be viewed

as the total environment. It is possible to have many project environments saved.

-M --memsize Defines the starting allocated variable memory size for in memory database.

Defaults to 4.5m.

-m --manual Print the detailed extended help information.

-n --noload Do Not load the image, Its already loaded. This is used mainly if

you are not using the default image. Mostly gsh will detect if the

image is already loaded.

-r --runline Execute the following command line

-s --shmname The name of the in memory database to use. Defaults to username

Two in memory files are created, data segment and Index/Collection segment

-S --single Do Not Use Shared Memory, Only Shared with tasks/threads

-t --trace Turn on tracing in scripts

-V --version Display the version number

-v --version Display the version information as gsh starts

# <a name="__RefHeading___Toc226_2829647683"></a>Keyboard Input and Configuration

<span style="font-style: normal"><span style="font-weight: normal">gsh</span></span> uses the C readline function, and it is very configurable. For details on keyboard support and configuration, please see

<font color="#000080"><span lang="zxx"><u>[http://man7.org/linux/man-pages/man3/readline.3.html](http://man7.org/linux/man-pages/man3/readline.3.html)</u></span></font>

The readline7 or greater package must be installed for gsh to work correctly.

The shell will run with readline 5 library but it does not pass the signals to the shell program. This causes the about ctrl-c to fail and other control seq to fail as well.

# <a name="__RefHeading___Toc228_2829647683"></a>Current working directory

gsh manages the current working directory for the shell environment. The processes current working directory is set after each command execution. The env variable PWD and the global variable $pwd are set after each function to the current processes working directory.

Some cli functions use the env variable PWD others use the process cwd current working directory. The shell attempts to keep both in sync.

Linux process table contains an inode reference to the current working directory. The shell keeps this in sync with the PWD environment variable.

# <a name="__RefHeading___Toc230_2829647683"></a>File and path name expansion for Linux Cli commands

The shell uses the glob library call to create all file expansion lists. It then takes the paths returned and turns them into absolute paths before passing them to and CLI or internal function running as a task.

For example : ls /*/*/gsh/subs would be expanded by the shell to _'/usr/share/gsh/subs' before being passed to ls._

_Another example would be to echo /*. this would echo a directory listing of the root directory_

_echo /*_

_outputs:_

_/bin/ /boot/ /cdrom/ /core /dev/ /etc/ /home/ /initrd.img /initrd.img.old /lib/ /lib32/ /lib64/ /libx32/ /lost+found/ /media/ /mnt/ /oldhome/ /oldSrvToo/ /opt/ /proc/ /root/ /run/ /sbin/ /srv/ /srvToo/ /sys/ /tmp/ /usr/ /var/ /vmlinuz /vmlinuz.old_

# <a name="__RefHeading___Toc332_2876409098"></a>First Scripts: Examples

The following is a simple example script. It attempts to include most of the syntax elements and may be entered from the interactive terminal. Follow the examples by entering them into the interactive shell. As you progress, it is hoped you will get a reasonably good feel for the gsh scripts and implementation.

### <a name="__RefHeading___Toc338_2876409098"></a>Let’s Print “hello world”

**? "hello world" '**Gambas3 supports the use of ? to print a value. “Hello world” is displayed

We may also do the same thing using the Linux **echo** command.

Try the following as well.

**echo "hello world"**

gsh allows the embedding of Linux commands into your script.

### <a name="__RefHeading___Toc340_2876409098"></a>Let’s Print "hello world" Ten Times

**for I as integer = 0 to 5**

**? "print hello world" ' internal Gambas print**

**echo "echo Hello World" ' print with shell command**

**next**

This will display “hello world” ten times, 5 times from each command. If you made a mistake you need to start again! No editing here! We will talk about editing in the next section.

Right now you can use the up and down arrow to move back and forth through the history and correct the error.

You may have noticed that the shell auto indents the code at the beginning of each block.

You will notice the ability to use both Linux commands and Gambas3 commands in the same script.

This is one of the most important additions to the Gambas syntax.

It should be noted that, if you’re using a Linux command, it must be the first thing on the line.

### <a name="__RefHeading___Toc342_2876409098"></a>Let’s Look at History

You may recall lines and execute them from history by using the <HistoryLinenumber!> expression.

Enter:

**hist** ‘ which displays the entire history

or

**hh** ‘an alias which displays the last 10 entries

This will display a list of everything we have entered so far

Look at the listing and find the line containing the start of the **for** loop. The output should look something like this:

**[ 2]for I as integer = 0 to 10**

**[ 3] ? "hello world"**

**[ 4] echo "echo hello world"**

**[ 5] next**

<span style="font-weight: normal">Now enter the history number containing the</span> **for** <span style="font-weight: normal">keyword followed by an !</span>

**2!**

You should see "hello world" ten more times.

If you made an error when entering you can use the edit history expression to change and rerun it.

Let’s change "hello world" to "goodbye world."

**[3]hello/goodbye/** <span style="font-weight: normal">‘This will change the “hello” to “goodbye”, using regular expressions and syntax</span>

**hh** <span style="font-weight: normal">‘We can see the change.</span>

Let’s run it again.

**2!**

<span style="font-weight: normal">It</span> <span style="font-weight: normal">prints "goodbye world" 5 times and "hello world" 5 times.</span>

### <a name="__RefHeading___Toc344_2876409098"></a>Let's Define a Function/Sub/Procedure

All functions/sub/procedures are public so don’t use public keyword.

Type the following:

**Sub mytest(msg as string) as string**

**return upper(msg) & “ one more”**

**end**

Again you will notice that the shell auto indents as you’re typing the function.

Don’t forget the end!

Let's run our new function.

**? mytest("this is a message")** ‘This will print the message in upper case to the console

### <a name="__RefHeading___Toc346_2876409098"></a>Let's Write a Simple Gambas Short Program Interactively

Improper script code:

**dim a as string = "this"** ‘This will run but variable ’a’ goes away as soon as the line executes.  
‘The line was executed immediately after the <Enter> was pressed.

**? a** ‘This will print an error. It dumps the compiled script with an unknown variable error.

To clear the screen, enter

**clear** ‘This will clear the screen.

or

**cls** ‘This is an alias to for “clear” to clear the screen

Lets use a lambda expression. You may use { and } rather than lambda but they are the same. It is possible to pass parameters into a lambda expression. Have a look at the lambda section of this document.

<u>**Using Lambda Using Braces**</u>**  
lambda {**

**dim a as string = "this" dim a as string = "this"**

**? a** **? a**

**end** }

This will print the value of ‘a’ correctly.

We can add a call to our mytest in the lambda function by editing it.

### <a name="__RefHeading___Toc348_2876409098"></a>Let's Look at the edit Command

**? $editor** ‘This prints the editor defined as the default text editor.

You can change it now changing by setting the global variable $editor to your favorite editor.

**$editor = "/bin/nano"** ‘ I am just setting it to the default again.

**edit lambda** ‘ This opens the editor, defaults to nano.

We can change the **? a** line to read **? mytest(a)**

Save the file and it will execute as soon as you save it. You may only edit the most recent lambda expression.

Let's change our mytest function to do something else.

**edit mytest**

Change the return line to ‘return upper(msg) & “one more”.’

Save it. It will compile but not run the function.

Enter:

**? mytest("this")** ‘ You should see ‘**THIS one more**’ printed to the console.

### <a name="__RefHeading___Toc350_2876409098"></a>Summary of What We Learned So Far

So far we have learned that subroutines, functions and procedures become global as soon as they are created and persist in the environment. These sub routines become immediately available to all other running gsh sessions upon creation.

You can see what’s loaded by executing the “lsubs” command .

We have also learned that each script line is executed as soon as the section of code is completed. And we learned that the lambda expression allows us to group Gambas code into related block for execution.

### <a name="__RefHeading___Toc352_2876409098"></a>Let's Look at the Shell Interface to Linux Commands

To run a Linux CLI command just enter it on the command line.

For example:

**ls -l**

This will produce the usual directory listing.

**gsh** looks for executable in the following order:

Gambas keywords Execute the line as a Gambas program

Shell global functions Execute the sub as a Gambas function.

Linux Command Line programs Execute the external program.

If there is a keyword or function with the same name as a linux cli command then you can force the command to be evaluated as a linux cli by adding a ! to the beginning of the line.

For example:

chmode "filename" to "rw-rw-rw"

chmod 777 filename

Both have the same name but executing the second line will give you an error regarding ‘to’ being missing. So to execute the cli use ! As follows

!chmod 777 filename

This will execute as expected.

In most cases the **gsh** shell will make the correct choice. Passing parameters from Gambas variables to Linux commands is a little more complicated than just putting them onto the command line.

### <a name="__RefHeading___Toc334_2876409098"></a>Let's Look at Aliases and Alias Substitution

Alias substitution is performed on the line before being passed to the shell parser. “ls” has an alias defined in the profile.gsh file.

Let’s look at the aliases currently defined as default aliases in the profile.gsh file.

Enter the following command:

**alias**

‘You should see a list of current aliases. You may create or delete aliases using the **alias** command.

For example:

**alias hello='? "hello world"'**

Notice the single quote around the definition. This is required.

Enter:

**alias**

You should see our new alias listed. Now enter:

**hello**

We should see "hello world" printed. Now let's delete our alias.

**alias hello=**

This deleted the definition, we can list them again and see its gone.

**alias**

Changing an alias is simple process of redefining it.

### <a name="__RefHeading___Toc356_2876409098"></a>Let's Look at Global Variables

Global variables persist across command blocks, Restarting **gsh**, and are available to tasks and processes using the same in memory database. By default all invocation of **gsh** by a user accesses the same in memory database.

By convention a $ starts a global variable and is seen by the pre-processor and converted to a database access. So be careful how you use the $. Global data types are defined at creation according to the type of data assigned to them. This can not be changed after creation.

Enter:

**$a = "this is a string" '** This will work well.

**? $a '** This will print $a.

**$a = 2** ' This will print and error about change type.

**vardel $a '** This will delete the variable.

**$a = 2** ' This works.

**? $a '** Prints 2.

**vardel $a** ' Remove it again.

**$a = "This string" '** Define it as a string.

**? mytest($a) '** Prints the string in upper case and ‘one more.’

And of course we can use

env["myvalue"] = "this" ' This stores Linux environment values.

### <a name="__RefHeading___Toc336_2876409098"></a>Let's Look at Input and Output Redirection

There are several forms of output redirection.

This is how you direct the output of a linux cli command to a global variable.(stdout)

Enter:

**ls > $a**

**? $a** ‘ Displays the listing.

This is how you add the output from a cli command to the end of a global variable

value (concatenated from stdout)

**ls >> $a**

**? $a** ‘ Displays the listing twice.

This is how to pass data from a global variable into a linux cli command(stdin from $a).

**cat < $a** ‘ Displays the listing again.

This is how you capture the error output from a linux cli command into a global variable(stderr).

**ls nnnnvvvv &> $b** ‘ $b now contains the error file not found.

**? $b** ‘ Prints the error message.

This is how to redirect output from stderr to a variable(concatenated).

**ls nnnnvvvv &>> $b** ‘ $b now contains the error file not found.

**? $b** ‘ Will display both errors.

Now let's define a data sink function to receive data.

**sub echodata(data as string)**

**print data;**

**flush**

**end**

Let's use this to display the output from ls …, just a simple example.

**ls > echodata** ‘ You should see the listing output like normal.

Let's define a null output function.

**sub devnull(data as string)**

**'** **do nothing**

**end**

**ls > devnull** ' this will do nothing and throw away the data

Let's define a data source function.

**sub datasource() as string**

**return** **"this is the data to\noutput\nto\nthe\nterminal\n"**

**end**

**cat < datasource '** <span style="font-weight: normal">This will print the datasource data to the terminal</span>

Let's use our functions to send and receive data thru cat.

**cat < datasource > echodata** <span style="font-weight: normal">' this should display the source data to the terminal</span>

Let's define a filter function that changes data as it is passed through.

**sub filterdata(data as string) as string**

**print upper(data)**

**end**

**ls > filterdata ' this should display everything in upper case**

Let's save the output to multiple variables.

**ls > $a > $b >> $c '** <span style="font-weight: normal">this will place the data into all of the variables and add it to the last</span>

**? $a, $b, $c** <span style="font-weight: normal">' this should display the data three times</span>

Let's send multiple data sources to the command.

**cat < $a <$b < $c < datasource '** <span style="font-weight: normal">again it should display the data three times, and our source</span>

Let's define a fileread function to source filedata.

**sub filesource(filename as string) as string**

**dim data as string**

**data = file.load(filename)**

**return** **data**

**end**

**cat > filterdata < filesource(user.home &/ "/vars/profile.gsh") '**<span style="font-weight: normal">displays file in uppercase</span>

### <a name="__RefHeading___Toc360_2876409098"></a>Let's Look at Pipes

Pipes allow data to be sent from process to process or many processes

Let's do a simple pipe USING | OR ! BOTH WORK HERE

**ls | less** <span style="font-weight: normal">‘ We should see a list of files in less.</span>

Now let's send the data to a number of process for examples output to cat and less at the same time

**ls |> cat > $b | less** <span style="font-weight: normal">‘ We can look at data with less.</span>

**? $b** <span style="font-weight: normal">‘</span> **cat** <span style="font-weight: normal">outputs to $b this should print listing again.</span>

Let's add one more process and add our filter function we defined earlier.

**ls |> cat > $b |> cat > filterdata | less** <span style="font-weight: normal">‘ You will notice that the listing in uppercase was displayed</span>

‘<span style="font-weight: normal">if you press the up arrow in less the uppercase data will disappear</span>

#### <a name="__RefHeading___Toc22_820234672"></a>Summary of | and |> output messaging

We see here that we can send data to the next task using a | or !. We have also seen that we can send the same data to multiple tasks at the same time for processing.

##### <a name="__RefHeading___Toc606_1004977946"></a>Now let's look at using pipes to have multiple input streams to a single task!

Let's do a simple multi input stream

**cat |< ls |< ls -l | sort** ‘ This should put out a sorted list of both **ls** commands.

We have seen how we can do pipe fitting with |> and |< to pipe multiple processes into a single process or pipe the output from to many process.

Let's try something more complex.

**ls -1 |> sort -r > $a | sort > $b '** This will create two sorted lists.

**? $a;"\n";$b '** <span style="font-weight: normal">We should see the two list one reverse order.</span>

Let's define a gambas function as a filter, we will call it dog and make it bark!

**Sub dog()**

**dim buffer as string**

**while not eof()**

**try line input buffer**

**if error then break**

**print "bark..";buffer**

**wend**

**print "Ruff Ruff!!"**

**end**

Don’t forget you can just edit it if there is an error with ‘edit dog.’

Let's try it out.

**ls -1 | dog |> sort -r > $a | sort > $b**

**? $a;"\n";$b '**<span style="font-weight: normal">We should see the two lists, one in reverse order.</span>

‘Let's try to bark twice

ls -1 | dog |> sort -r > $a | sort | dog > $b

**? $a;"\n";$b '**<span style="font-weight: normal">We should see the two list one reverse order</span>

'the second list will be bark bark

#### <a name="__RefHeading___Toc26_820234672"></a>Summary of Pipes and Pipe Fitting or Tees as They Are Known in Some Shells

So we have looked at creating pipes with filters and tees.

It is very simple to write Gambas functions and mix them with existing Linux commands.

The |> and |< are unique to gsh and replace the tee used in other shells.

# <a name="__RefHeading___Toc29_820234672"></a>Gambas Shell Reference

## <a name="__RefHeading___Toc232_2829647683"></a>How command classes and structures are handled

In gsh each system command, user function, classes and structures are stored in the ~/vars/subs or ~/vars/class or ~/vars/struct in the users directory, these will hold the users functions etc. If the user wishes to modify one of the system commands then a copy saved here will override the default system version. The system versions of sub/class/struct reside in the _'/usr/share/gsh/subs', '/usr/share/gsh/subs', '/usr/share/gsh/subs'directories_

_Upon first use or reference the subs/classes/struct are loaded and compiled into the shell name space._

## <a name="__RefHeading___Toc31_820234672"></a>gsh.image

At startup **gsh** loads the environment from the default image ~/vars/gsh.image if it is exists.

This any image may be loaded explicitly with the --image startup parameter.

The gsh.image file is created when ever the gsh shell exits or save is called with no parameters.

The gsh.image and ~/vars directory will be created if they do not exist upon first startup of **gsh**.

## <a name="__RefHeading___Toc234_2829647683"></a>profile.gsh contains system wide definitions

This script is checked at each startiup and if it has changed then it is executed upon startup and may be edited. This file is the system wide default profile. A copy is made in ~/vars and you may change it at your own risk.

## <a name="__RefHeading___Toc236_2829647683"></a>gsh.rc contains all user specific definitions

This is run at every startup and is the place to put anything needed by your private image during runtime. It will be loaded into the image when ever it changes. This file is found in the ~/vars directory

## <a name="__RefHeading___Toc35_820234672"></a>onstartup() executed at start of interactive session

This function is executed at the beginning of every interactive session. It is defined in the onstartup file found in the ~/vars/subs directory

## <a name="__RefHeading___Toc134_2829647683"></a>onexit() executed at end of interactive session

This function is executed at the end of every interactive session. It is defined in the onexit file found in the ~/vars/subs directory

## <a name="__RefHeading___Toc37_820234672"></a>Global Variables

Global variables start with $ for example $history. Case matters

These variables are not dim'd. Data type is assigned at first.

Use And the type may not change after the first assignment.

Global variables persist and are saved at the time of closing the **gsh** shell.

Global variables may be used the same way regular variables are used except for iteration

not allowed: for $i = 0 to 100 .....

Global variables can be referenced in any process or sub process of **gsh**. They are system wide.

Remember to vardel("varname") at the end of a session if you don't want it to appear when you next start **gsh**.

##### <a name="__RefHeading___Toc39_820234672"></a>$VarName = <value>

Global Variables Definition, value defines the type and must not change after first use.

##### <a name="__RefHeading___Toc105_222107296"></a>$0 to $n gsh command line parameter

Parameters passed on the command line of a **gsh** script.

##### <a name="__RefHeading___Toc107_222107296"></a>$# gsh command line parameter count

This is the number of parameters passed to a script, including the script name.

##### <a name="__RefHeading___Toc41_820234672"></a>$result

This reserved variable will have the returned value after each builtin function is called.

This may be used by your functions to return values.

Note, you must VarDel "$result" if you change the type away from string type.

##### <a name="__RefHeading___Toc43_820234672"></a>$trace

Turn on or off shell script tracing. Writes line to stderr as they are executed.

This Is Global And will affect system wide scripts On the fly

$trace = true ' turns on tracing

$trace = false ' turn off tracing this is the default

##### <a name="__RefHeading___Toc45_820234672"></a>$prompt

The prompt, it is displays as 'print eval($prompt);;' so can be edited with any valid eval statement to change the prompt just 'edit $prompt'. The change is apparent when the editor closes.

Be warned if the expression fails the prompt will be reset to the default.

The default prompt is -

<font size="2" style="font-size: 10pt">"\x1b[31m"&user.name&"@"&system.host&":\x1b[32m]"&env["PWD"]&"$\x1b[0m]"&gsh.blockindent</font>

##### <a name="__RefHeading___Toc47_820234672"></a>$editor

This variable contains the name of the default text editor.

##### <a name="__RefHeading___Toc49_820234672"></a>$hexeditor

This variable contains the default binary editor for binary information.

##### <a name="__RefHeading___Toc51_820234672"></a>$alias

The collection of aliases.

##### <a name="__RefHeading___Toc190_3705831925"></a>$profile

1.  <font face="Liberation Sans, Arial, sans-serif"><font size="2" style="font-size: 10pt"><font color="#000000"><font face="Liberation Serif, Times New Roman, serif"><font size="3" style="font-size: 12pt"><span lang="en-US"><span style="font-weight: normal">Set to true or false . Indicates if profile should be reloaded on next start.</span></span></font></font></font></font></font>

“True” means is loaded. “False” means to load/reload profile.gsh.

##### <a name="__RefHeading___Toc55_820234672"></a>$blockindent

This is the characters used when indenting block levels during interactive sessions.

set to “ “ 2 spaces by default

##### <a name="__RefHeading___Toc57_820234672"></a>$maxhistory

Maximum line entries to be kept as history

##### <a name="__RefHeading___Toc59_820234672"></a>$historycurrent

The current history entry, never roles over. Use clearhist to reset history

##### <a name="__RefHeading___Toc61_820234672"></a>$history

This is the collection of lines entered.

##### <a name="__RefHeading___Toc63_820234672"></a>$pwd

Current working directory.

##### <a name="__RefHeading___Toc65_820234672"></a>$env

The environment that is passed to the Tasks and processes

##### <a name="__RefHeading___Toc67_820234672"></a>$helpdisplay

This is the command used to display the help text information

##### <a name="__RefHeading___Toc608_1004977946"></a>$$

This will substitute the current pid onto a command line

##### <a name="__RefHeading___Toc610_1004977946"></a>$UID

This will substitute the user id onto the command line

##### <a name="__RefHeading___Toc612_1004977946"></a>$GID

This will substitute the Group id onto the command line

## <a name="__RefHeading___Toc45_3411073610"></a>Shell operators

##### <a name="__RefHeading___Toc614_1004977946"></a>! or | Direct the stdout from one task/process/function to another

Is used at the beginning of a line to define an external command or force a function to be executed as a process.

In nany cases the shell will detect an external command but using ! forces it to execute as a command or functions as a command | may only be used between commands not at the beginning of a line.

For example '!ls or 'ls' to list a directory.

<font size="2" style="font-size: 10pt">**!ls > $a**</font>

<font size="2" style="font-size: 10pt">or just</font>

<font size="2" style="font-size: 10pt">**ls -1 > $a**</font>

Will store the returned value into the global value $a, if a local variable is used it needs to be dim'd first and will only persist during the command execution.

This may also be used to pipe stdout to stdin of next command.

<font size="2" style="font-size: 10pt">**!cat < $f ! cat ! cat ! cat > $r**</font>

<font size="2" style="font-size: 10pt"><span style="font-weight: normal">or</span></font>

<font size="2" style="font-size: 10pt">**!cat < $f | cat | cat | cat > $r**</font>

This will send output from first to second command and so on. The ! is not needed for the first command as gsh checks the first symbol to see if its external so from

<font size="2" style="font-size: 10pt">**cat < $f | cat | cat | cat > $r ' will also work.**</font>

Any function that reads or writes to stdin stderr or std out may be used in the pipe string

Examples see sample finction at end of help

<font size="2" style="font-size: 10pt">**cat < $f | SampleFilter() < $f | tr [a-z] [A-Z] | SampleReciever()**</font>

In the above case SampleFilter get input from $f and cat at the same time

<font size="2" style="font-size: 10pt">**!SampleInjector | cat > $r | tr [a-z][A-Z] | SampleReciever()**</font>

The ! before the function is required to force the line to be treated as a pipe fitting without it the shell will pass this line to the Gambas compiler directly. This causes the shell to create a task with this function as the source. Ant function n the pipe wil cause the creation of a process with the function as the main process.

<font size="2" style="font-size: 10pt">**cat < DataSource() | less**</font>

Functions may be used as an input to a command/function as long as it returns a string

<font size="2" style="font-size: 10pt">**sub Datasource() as string**</font>

<font size="2" style="font-size: 10pt">**return "MsgHeader"&application.name**</font>

<font size="2" style="font-size: 10pt">**end**</font>

<font size="2" style="font-size: 10pt">**cat < "hello" > datasink | less**</font>

The datasink function will be called each time data is available from cat

The function must recieve a string as it only input parameter

<font size="2" style="font-size: 10pt">**sub datasink(data as string)**</font>

<font size="2" style="font-size: 10pt">**...... ' process data**</font>

<font size="2" style="font-size: 10pt">**end**</font>

##### <a name="__RefHeading___Toc156_2829647683"></a>Input Output Redirection targets

There are four types of targets or sources for input and output redirection.

###### <a name="__RefHeading___Toc158_2829647683"></a>Files: Files may be the source or destination of redirection. Specified as follows

may start with ./ ~/ / followed by path and filename. Or just a filename from the current working directory. If the file name conflicts with a command or keywork then a @ may be placed in front of the filename.

Examples: ./thisfile or ~/thisfile or _/usr… or @filename or filename_

Shell substitution such as ~/*/filename will be expanded as required

###### <a name="__RefHeading___Toc160_2829647683"></a>Variables : Output or input may be send/recieved from/to any global variable

###### <a name="__RefHeading___Toc162_2829647683"></a>Functions: Output to any function who's parameter is a string

###### <a name="__RefHeading___Toc164_2829647683"></a>Functions: Input from any function that returns a string

###### <a name="__RefHeading___Toc166_2829647683"></a>Constants: Any string or numeric constant or inline array of such types

##### <a name="__RefHeading___Toc49_3411073610"></a>< Redirect input from file/sub/variable

Direct content of global variable or source function into external command.

It is allowed to send multiple Variable contents to a command

You may also send variable input to a command in a pipe sequence

Example:

**cat < $f <$t | cat < $r | cat > $b | cat > $s**

##### <a name="__RefHeading___Toc51_3411073610"></a>> >> Redirect output to file/sub/variable

Direct Output from an external command to a global variable or sink function

It is allowed to write the output to multiple variables and also pipe to next external command

Example:

**cat < $f < $t > $g > $d | cat < $u > $s | cat | cat > $z**

**>>** appends to variable content or calls a sink function

**>** clears variable first then sets content, or calls sink function

##### <a name="__RefHeading___Toc53_3411073610"></a>&> &>> Redirect Error Output to file/sub/variable

Direct stderr to a global variable. It is allowed to send it to many variables as needed

Example:

**cc "myprog.c" > $g &> MyFunc() &> $cerr &>> $cerrhist | cat | cat | cat > $z**

**&>>** appends to Variable content, Also may send data to a sink function

**&>** clears variable first then sets value. Also may send data to a sink function

##### <a name="__RefHeading___Toc55_3411073610"></a>|< |> Pipe fitting output or input from multiple tasks/processes/functions

These allow more that one input/output function.task to feed a command or one command to feed many tasks like a tee in pipe fitting.

Example:

**NetMonitor |< NetConnect1() |< NetConnect2() |> netforward() | cat >> $logger**

In this example network traffic is received by NetMonitor from NetConnect 1 and 2, NetMonitor output goes to netforward and Cat and finally appended into $logger database entry.

**|<** send data to a process from a source function or another process

**|>** send data from a process to a sink function or another process.

##### <a name="__RefHeading___Toc136_2829647683"></a>:> Store the return code from this process to a variable

Assign the result code from the command or process to a variable

Example:

**ls xvxdfdr :> $s**

ls outputs the message : directory xvxdfdr not found

**print $s** outputs 2 which is from **ls**. It means not found.

The 2 is the **ls** commands exit code equivalent to the Gambas quit(2)

##### <a name="__RefHeading___Toc57_3411073610"></a>HistoryEntryNumber!

Will re-execute the command from history for example :

**3!**

##### <a name="__RefHeading___Toc616_1004977946"></a>[0]findpattern/replacepattern/

Edit the content of history lines using regular expression regex.replace()

[historyEntryNumber] is the history entry number enclosed in []

findpattern is a regular expression to locate in the history entry.

replacepatern is the text to use to replace the matching entry.

##### <a name="__RefHeading___Toc618_1004977946"></a>"#{expression}"

Evaluate the expression immediately and replace text with evaluated expression

example:

**"#{'print'}" application.name; User.name**

This translates to and executes this line

**print application.name; user.name**

Inside expressions use single quote ' instead of double quote ".

This example will be evaluated to 'print application.name; "stuff"..'

After the evaluation the line will be executed

Example using the default prompt:

**print "#{quote(Sharedmem['$pwd']&' $'&sharedmem['$blockindent'])}"**

Remember the evaluation is executed in this context, the line is executed in its own context.

This allows to pass values from this context to the next.

Example:

**print "#{quote(application.name)}"** ‘this will print "gsh"

**print application.name** ‘this will print "execgbs"

They happen in different contexts, global variables span contexts

##### <a name="__RefHeading___Toc63_3411073610"></a>? Same as print

At the beginning of a line will print what ever follows this is a standard Gambas notation.

For example ? $a;$b,c,d -- will print the content of these variables

##### <a name="__RefHeading___Toc65_3411073610"></a>& Start the command/function as a detached process

Place this after the last line of your command to execute the command as an independent process.

## <a name="__RefHeading___Toc73_3411073610"></a>Global Commands/Functions/Classes

##### <a name="__RefHeading___Toc75_3411073610"></a>get <Command> <Command> … <obsolete>

List of additional commands to be loaded these are complete modules having many functions only the provided command name may be called from the command line.

Command may be a file name or filename and path as a file "/usr/bin/mycommand" or CommandName which is loaded from ~/vars.

The interface entry point is the function with the same name as command

**Commands and subroutines/classes and structures are loaded as they are referenced**

**in a command line or script. Location ~/vars/subs, ~/vars/class,~/vars/struct**

##### <a name="__RefHeading___Toc77_3411073610"></a>edit class|function|variable

Edit or create a class,function,string or string[] variable for your environment starts the editor defined in the $editor global variable classes and functions become part of the image and are linked to commands as needed.

$editor - holds the name of the text editor to be used for texted based editing.

$hexeditor - holds the name of the editor to be used for binary type variables.

Examples:

sub test() is defined then 'edit test' will allow you to change this function

class test2 is defined then 'edit test2' will allow you to change this

$h = ["ddd","dddd"] then edit this like 'edit $h'

$h = "djjdjdjddj" then edit this like 'edit $h' the shell knows the base type and will save it in the same form.

$h = new byte[] when you edit $h then the hex editor will open with content

Edit a collection of string values in the same way eg edit $history.

Edit the system prompt edit $prompt.

You can create a new variable, class, or function

enter edit newname

You will be prompted to create a variable,class or function

In summary you can edit just about everything!

##### <a name="__RefHeading___Toc624_1004977946"></a>run "Scriptname"

Execute an external gsh script immediately. Scripts should return information in global variables. This is a Gambas shell script not a Gambas script.

##### <a name="__RefHeading___Toc103_2315703034"></a>quit

End of execution or close gsh session. Gsh shells/scripts return values in global variables.

##### <a name="__RefHeading___Toc296_3411073610"></a>alias text substitution of values before evaluation

Alias replace a command at run time with the alias and are defined much the same as posix shell. The input is scanned and matching entries are replaced by the alias. The process is repeated after each substitution until all aliases have been checked ensuring that each is only applied once to the line. Currently aliases don’t support parameter substitution(functions).

Alias function are created by creating a sub of the name of the command its replacing.

Examples of aliases from the profile.gsh defaults directly imported from .profile

<font size="2" style="font-size: 10pt">alias fgrep='fgrep --color=auto'</font>

<font size="2" style="font-size: 10pt">alias grep='grep --color=auto'</font>

<font size="2" style="font-size: 10pt">alias l='ls -CF'</font>

<font size="2" style="font-size: 10pt">alias la='ls -A'</font>

<font size="2" style="font-size: 10pt">alias ll='ls -alF'</font>

<font size="2" style="font-size: 10pt">alias ls='ls --color=auto'</font>

<font size="2" style="font-size: 10pt">alias cls='clear'</font>

<font size="2" style="font-size: 10pt">alias home='cd ~'</font>

<font size="2" style="font-size: 10pt">alias pkill='!kill' ← need to use this as KILL is a Gambas language keyword</font>

<font size="2" style="font-size: 10pt">alias ps='ps -u'</font>

<font size="2" style="font-size: 10pt">alias update='run "profile.gsh"'</font>

<font size="2" style="font-size: 10pt">alias hh='hist -10'</font>

<font size="2" style="font-size: 10pt">alias path='? env["PATH"]'</font>

<font size="2" style="font-size: 10pt">alias exit='quit'</font>

Aliases must be enclosed in ' single quotes and are applied only to command lines not

program code.

Adding an alias:

The alias keyword followed by the alias name an equal sign and then a single quote substitution string.

alias xxx='this'

Remove an alias:

Simply assign with no content

Example

alias home ' this will remove the home alias

List all aliases:

Just type the alias command by itself.

##### <a name="__RefHeading___Toc298_3411073610"></a>compile <Output Script Name>

This will not execute the script entered but will produce an executable Gambas script.

The script is standalone and may be executed directly.

The default program name if not specified is ~/bin/script.out

The mode is changed to executable as well.

In terms of functional programming.

You may compile and test each function and then after the final test. Create a function which is the master function and compile it.

Example Session

**sub asub1(printString as string) as string**

**return upper(printstring) & “ Not much spoken!”**

**end**

now let's test our new sub enter:

_? asub1("this")_

it works!

Let's test it in a silly usage case

<font size="2" style="font-size: 10pt">**cat < asub1("This message to all\nNot Done\nJoy and life job\nNot hello") | tr [A-Z][a-z] | grep Not**</font>

<font size="3" style="font-size: 12pt">It now works how we want. So now let's produce a standalone Gambas script.</font>

<font size="3" style="font-size: 12pt">**Compile nntest**</font>

<font size="3" style="font-size: 12pt">**for i as integer = 0 to 10**</font>

<font size="2" style="font-size: 10pt">**cat < asub1("This message to all\nNot Done\nJoy and life job\nhello") | tr [A-Z][a-z] | grep Not**</font>

<font size="2" style="font-size: 10pt">**next**</font>

<font size="2" style="font-size: 10pt">**end compile**</font>

<font size="3" style="font-size: 12pt">Let's run our standalone script:</font>

<font size="2" style="font-size: 10pt">**nntest**</font>

The script produced will be a ready to execute stand alone Gambas Script gbs type.

##### <a name="__RefHeading___Toc300_3411073610"></a>@GlobalVariableName(don't include $)

This will execute the content of the variable as a program and place the text output into the current program line. Sort of self modifying code. It must return a string.

eg. $j = "Print quote(\"hello\")" ‘this stores program"

? @j ‘this prints hello

###### <a name="__RefHeading___Toc87_3411073610"></a>Parameters $0-$n and $#

This will contain all the parameters passed to the @variable(parm0...) call

eg $j = "Print quote($0)" ‘ this sets the code

? @j("hello") ‘ prints hello that was passed as a parameter

##### <a name="__RefHeading___Toc626_1004977946"></a>Sub/Function/Procedure and Class/Structures

Each are compiled immediately after creation. If there are errors they are listed with the line number. Use ‘edit’ command to make changes to the code they are recompiled as soon as the editor exits. The syntax and definitions follow Gambas rules with the exception that USE for defining gambas components and shared libraries, Extern for defining external c,c++ libraries, may be defined inside the sub or function for which it is required. Public and private variables may be defined before the sub definition.

If function is used as a command then they are executed in the context of the current shell

Example:

cd / ‘ changes the current working directory to the root directory

cd("/") ‘ this will cause the function cd to be linked to whatever script its called from.

When compiled without error the function, class etc will be loaded as a memory resident plugin and executed withing context of the shell. It will also be linked to any function or class that calls it

If used as functions then they execute in the context of the block or app executed that is running at the time.

Functions ,classes and structures may be edited with the ‘edit’ command.

##### <a name="__RefHeading___Toc105_2315703034"></a>{ } or Lambda … end

Are used to create a block of executable code. Gsh will execute code as it is read.

Also any other block type command will start a block eg for .... next, while...do etc .

example:

<font size="2" style="font-size: 10pt">{ lambda("this\nthat") parm1 parm2 ...</font>

<font size="2" style="font-size: 10pt">Dim i As String Dim i As String ‘as a use one time function</font>

<font size="2" style="font-size: 10pt">i = "this\nthat" i = param[0]</font>

<font size="2" style="font-size: 10pt">dim j as string[] dim j as string[]</font>

<font size="2" style="font-size: 10pt">j = split(j,"\n") j = split(j,"\n")</font>

<font size="2" style="font-size: 10pt">$e = j $e = j</font>

<font size="2" style="font-size: 10pt">} <&> end <&></font>

You may edit and execute the last lambda expression by using edit lambda.

Parameters may be passed to a lambda expression using the param for Gambas ‘...’ functions

This is basically a syntactic trick to let the editor know your entering code that should be executed as one block. By default gsh executes each line as it is entered.

If used in gsh scripts variable declarations are only local to the lambda expression.

Parameters are useful if the expression is executed within script called many times with changing values.

##### <a name="__RefHeading___Toc620_1004977946"></a>Code Blocks Defined/Described

Will execute independently in the order they appear in the script.

eg if – endif, while - wend , lambda- end

In this document a code block is a single logically related section of code that is encased by any valid Gambas language construct.

A single line such as:

**a = 24**

Would be considered a singular block of code. And is executed as soon as it’s read by gsh.

The value of a is lost immediately after it executes.

<font size="2" style="font-size: 10pt">**For I as integer = 0 to 100**</font>

<font size="2" style="font-size: 10pt">**dim j as integer = i+1**</font>

<font size="2" style="font-size: 10pt">**print I,j,i*j**</font>

<font size="2" style="font-size: 10pt">**next**</font>

This is an example of a multi line block of code. And would execute after the next keyword is read.

And again all variables defined within this block disappear after the block executes.

## <a name="__RefHeading___Toc93_3411073610"></a>Commands – Plugins from subs/class/struct Directories

##### <a name="__RefHeading___Toc95_3411073610"></a>cd directorypath - change the current working directory

uses the global $pwd variable

updates the global $env variable PWD entry

Function cd("directory")

Command cd "directory"

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc97_3411073610"></a>clear Clears the screen

returns true if cleared, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc238_2829647683"></a>clearclass Clears all classes and structures from the image

##### <a name="__RefHeading___Toc99_3411073610"></a>clearhist Clears the history of entered commands

Function clearhist()

Command clearhist()

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc240_2829647683"></a>clearsubs Clears all subs/functions/procedures from the image

##### <a name="__RefHeading___Toc242_2829647683"></a>compload Loads a gambas3 component into the image

Compload "componentname" …

loads the list of components into the shell

##### <a name="__RefHeading___Toc101_3411073610"></a>fprint Print to a file the content of arrays or collections

or objects/classes with the special _print function

function fprint(filename,...) print the valiables

command lprint filename ..... prints the variables

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc103_3411073610"></a>getfile “FileName” Loads a binary copy of the file into a global variable

Defaults to ~/vars/filename

loaded file may be dumped using fprint

used a byte[] as the medium edit will hex edit this type

##### <a name="__RefHeading___Toc105_3411073610"></a>hist <start at><number of entries> Print a list input lines to the stdout

as function hist(optional StartAt, NumberOfEntriesToDisplay)

as command hist startAt NumberOfEntriesToDisplay

uses the global collection $history

Start at can be negative meaning from most recent History back

returns true if read, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc168_2829647683"></a>hh Lists the last 10 history entries only

##### <a name="__RefHeading___Toc622_1004977946"></a>jobs < pid | ON |OFF > Prints a list of current background jobs

Turns Job Control ON or OFF Default is OFF

This lists all the jobs currently running for a user or requested PID

That is every instance of a task started by all gsh sessions for a user

##### <a name="__RefHeading___Toc107_3411073610"></a>lclass <GlobalClassname> - prints a list of global classes

prints the content of specific class if name is provided

function lsub(<subname>)

Command lsub <subname>

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc109_3411073610"></a>lenv prints the current environment for exec

as function env()

as command env

uses the global $env string[] variable

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc192_3705831925"></a>dbload <"ImageFileName"> Loads and uses a memory image from a file .

Images may be saved to a file and loaded as needed

Images may contain any application environment

Function load(<"filename">)

Command load <"filename">

the default path is ~/vars/filename

The default filename is gsh.image

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc170_2829647683"></a>dbsave <"ImageFileName"> - Save the current image to a file

Images may be saved to a file and loaded as needed.

Images may contain any application environment.

function save(<"filename">)

Command save <"filename">

Returns true if found, false otherwise.

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc113_3411073610"></a>  
lprint Print the content of arrays, collections, Object or Classes

Having a special _print or write function

function lprint(...) print the variables

command lprint ..... prints the variables

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc172_2829647683"></a>fprint Print the content of arrays, collections, Object or Classes to a file

Having a special _print or write function

function fprint(filename,...) print the variables

command fprint filename ..... prints the variables

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc174_2829647683"></a>lcompsub List all subs/functions compiled and loaded

##### <a name="__RefHeading___Toc176_2829647683"></a>lenv list the current environment

##### <a name="__RefHeading___Toc178_2829647683"></a>lnotify List the variables the current task is waiting to be notified on change

##### <a name="__RefHeading___Toc115_3411073610"></a>lsclasses List all the classes in the current environment

This is the Gambas classes collection for the current application

##### <a name="__RefHeading___Toc117_3411073610"></a>lsubs <GlobalSubName> - prints a list of global functions, subs, procs

Prints the content of function if name is provided.

function lsub(<subname>)

Command lsub <subname>

Returns true if found, false otherwise.

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc119_3411073610"></a>lvars <$GlobalVarName> - list all variables or specific variable with content

function lvars(<varname>)

command lvars <varname>

list all if no parameter, other wise varname passed

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc123_3411073610"></a>readto(GlobalVar as string) For next command redirect output to variable

##### <a name="__RefHeading___Toc125_3411073610"></a>resetdefaults Reset the system variables to their default value

This is not destructive and will change all gsh system variables to

their default values.

##### <a name="__RefHeading___Toc127_3411073610"></a>resetenv Reset the current image to default

You must call save or quit to save this image to disk.

function resetenv()

command resetenv

returns true if found, false otherwise.

$result contains the error text or "OK."

##### <a name="__RefHeading___Toc244_2829647683"></a>savesubs save all or some of the subs in memory to the ~/vars/subs directory

savesubs suba suba .. or just savesubs which with save them all

##### <a name="__RefHeading___Toc246_2829647683"></a>saveclasses save all/some of the classes to ~/vars/class or ~/vars/struct directories

saveclasses class1 struct1 … or just saveclasses to save them all

##### <a name="__RefHeading___Toc131_3411073610"></a>traceoff Turns off shell command tracing

Will cause the printing of each input line with time stamp and required terminator.

terminator is the current block termination string.

command traceoff

Returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc133_3411073610"></a>traceon Turns on shell command tracing

Will cause the printing of each input line with time stamp and required terminator

terminator is the current block termination string

command traceon

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc135_3411073610"></a>vardel “$globalvar” - Delete a global variable/Sub/Class/Struct

as function vardel("varname")

as command vardel "varname"

global functions have format "sub.subname"

global classes have format "class.classname"

structures have format “struct.structname”

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc107_2315703034"></a>varread $GlobalVarName <"filename"> - read a global variable value from a file

Default File name = ~/var/varname

as function - varread("varname <, "filename">)

as command - varread "varname" <"filename”>

returns true if read, false otherwise ,$result contains the error text or "OK"

##### <a name="__RefHeading___Toc248_2829647683"></a>varrd read a list of global variables from their default filenames

varrd $a $b ...

##### <a name="__RefHeading___Toc109_2315703034"></a>varstat varname display<true|false> - displays info about a variable

varname with display=yes defaults to display info other wise just returns Stat

Displays the var type, class etc

##### <a name="__RefHeading___Toc141_3411073610"></a>varwrite $GlobalVarName <"filename"> - write a global variable value to a file

default file name = ~/var/varname

as function - varwrite("varname <, "filename">)

as command - varwrite "varname" <"filename>

returns true if write, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc250_2829647683"></a>varwr Writes a list of global variables to their default files names

varwr $a $b ….

## <a name="__RefHeading___Toc188_2829647683"></a>Job control

Job control allows the user to keep track of jobs executing in background and collect statistics about the jobs execution time.

<a name="__RefHeading___Toc252_2829647683"></a><font face="Liberation Sans, Arial, sans-serif"><font size="2" style="font-size: 10pt">**jobs on turns on the job control and recording**</font></font>

<a name="__RefHeading___Toc254_2829647683"></a><font face="Liberation Sans, Arial, sans-serif"><font size="2" style="font-size: 10pt">**jobs off turn off the job control and recording**</font></font>

<a name="__RefHeading___Toc256_2829647683"></a><font face="Liberation Sans, Arial, sans-serif"><font size="2" style="font-size: 10pt">**jobs pid Lists the current state of the job with pid(process id)**</font></font>

<a name="__RefHeading___Toc258_2829647683"></a><font face="Liberation Sans, Arial, sans-serif"><font size="2" style="font-size: 10pt">**jobs by its self lists all terminated, running, suspended background jobs.**</font></font>

Output looks like this after a job completes in forground

<font size="2" style="font-size: 9pt">Complete pid=10382 State=0 Value=0</font>

<font size="2" style="font-size: 9pt">Start=06/18/2020 22:08:52.509 End=06/18/2020 22:08:52.545 Duration=0.041630119085312</font>

When background jobs complete an entry is made into list by entering the jobs command it returns a list of and status of all jobs. For example:

jobs

<font size="2" style="font-size: 9pt">18591 06/18/2020 19:20:03.468 06/18/2020 19:20:03.476 [Complete] result=0 Duration=0.009266659617424 "time" , "-v" , "ls"</font>

<font size="2" style="font-size: 9pt">18829 06/18/2020 19:22:03.923 06/18/2020 19:22:03.926 [Complete] result=0 Duration=0.003492459654808 "time" , "--help"</font>

<font size="2" style="font-size: 9pt">18915 06/18/2020 19:22:45.385 06/18/2020 19:22:45.388 [Complete] result=0 Duration=0.003445893526077 "ls" , "--color=auto"</font>

<font size="2" style="font-size: 9pt">10388 06/18/2020 22:08:52.535 06/18/2020 22:08:52.542 [Complete] result=0 Duration=0.008102506399155 "ls" , "--color=auto" , "-l"</font>

<font size="2" style="font-size: 9pt">10661 06/18/2020 22:11:11.243 06/18/2020 22:11:11.248 [Complete] result=0 Duration=0.005774199962616 "ls" , "--color=auto" , "-l"</font>

<font size="2" style="font-size: 9pt">10672 06/18/2020 22:11:12.697 06/18/2020 22:11:12.703 [Complete] result=0 Duration=0.006938353180885 "ls" , "--color=auto" , "-l"</font>

<font size="3" style="font-size: 12pt">After the jobs are listed any completed ones are removed from the list</font>

## <a name="__RefHeading___Toc148_3673232024"></a>Sample Functions for Pipe Fitting

These are simple templates for using Gambas functions as pipe elements

they can open network connections or a file anything you want to manipulate data.

An example might be

<font size="2" style="font-size: 10pt">DataAnalizer |< ExternThermometer1 |< ExternThermometer2 |< WindSpeedMonitor | > DataReporter | DataRecorder</font>

<font size="2" style="font-size: 10pt">This will feed ExternThermometer1, ExternThermometer2 and WindSpeedMonitor to DataAnalizer</font>

<font size="2" style="font-size: 10pt">The Output from DataAnalyzer is sent to both DataReporter, and Datarecorder.</font>

Each function is run as an independent process. When used with the Compile command a standalone Gambas scripts can be created.

###### <a name="__RefHeading___Toc306_3411073610"></a>Sub filter() ' this is a simple filter to do upper to lower case

<font size="2" style="font-size: 10pt">'' these functions just have to read from std input and write to</font>

<font size="2" style="font-size: 10pt">'' standard output until the std input is closed</font>

<font size="2" style="font-size: 10pt">dim buffer as string</font>

<font size="2" style="font-size: 10pt">while not eof()</font>

<font size="2" style="font-size: 10pt">try line input buffer</font>

<font size="2" style="font-size: 10pt">if error then break</font>

<font size="2" style="font-size: 10pt">print upper(buffer)</font>

<font size="2" style="font-size: 10pt">wend</font>

<font size="2" style="font-size: 10pt">print "done"</font>

<font size="2" style="font-size: 10pt">End</font>

###### <a name="__RefHeading___Toc308_3411073610"></a>Sub injector(num as integer) Simple Example of a Data Injector

<font size="2" style="font-size: 10pt">Brian Functions like this can be to inject data into a process stream. You just have to write to standard output.</font>

<font size="2" style="font-size: 10pt">for i as integer = 0 to num</font>

<font size="2" style="font-size: 10pt">print "Sub here";;i</font>

<font size="2" style="font-size: 10pt">next</font>

<font size="2" style="font-size: 10pt">quit 0</font>

<font size="2" style="font-size: 10pt">End</font>

###### <a name="__RefHeading___Toc310_3411073610"></a>Sub Sink() ' simple example of a data sink receiver

<font size="2" style="font-size: 10pt">'' Functions like this can be to sink/receive data from a process stream</font>

<font size="2" style="font-size: 10pt">'' Just have to read from stdin</font>

<font size="2" style="font-size: 10pt">dim buffer as string</font>

<font size="2" style="font-size: 10pt">while not eof()</font>

<font size="2" style="font-size: 10pt">line input a</font>

<font size="2" style="font-size: 10pt">' do something with data</font>

<font size="2" style="font-size: 10pt">wend</font>

<font size="2" style="font-size: 10pt">quit 0</font>

<font size="2" style="font-size: 10pt">End</font>

## <a name="__RefHeading___Toc150_3673232024"></a>Sample Functions for Stream Redirection

Filter or Data Sink function both use the same interface. Filename is passed as a global variable.

###### <a name="__RefHeading___Toc152_3673232024"></a>Sub DataSink(Data as string) ‘ example output data redirection sink

<font size="2" style="font-size: 10pt">extern mopen(FileName as string, mode as integer) as integer in “libc:6” exec “open”</font>

<font size="2" style="font-size: 10pt">extern mwrite(filenum as integer,value as pointer, length as integer) as integer in “libc:6” exec “write”</font>

<font size="2" style="font-size: 10pt">If $OpenFileNum = -1 then</font>

<font size="2" style="font-size: 10pt">$OpenFileNum = mopen($filename,&x400 or 1 or &x0100)</font>

<font size="2" style="font-size: 10pt">endif</font>

<font size="2" style="font-size: 10pt">write($OpenFileNum,data,data.len)</font>

<font size="2" style="font-size: 10pt">end</font>

The function parameter is not required. The function must return a string as the data to be written to the process.

###### <a name="__RefHeading___Toc154_3673232024"></a>Sub DataSource(filename as string) as string ‘ example input redirection source

<font size="2" style="font-size: 10pt">dim a as string</font>

<font size="2" style="font-size: 10pt">a = file.load(filename)</font>

<font size="2" style="font-size: 10pt">return a</font>

<font size="2" style="font-size: 10pt">end</font>

<div title="footer">

May 2020 <sdfield type="PAGE" subtype="RANDOM" format="PAGE">49</sdfield> of <sdfield type="DOCSTAT" subtype="PAGE" format="ARABIC">49</sdfield>

</div>
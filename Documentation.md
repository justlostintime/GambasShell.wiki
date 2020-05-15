<div title="header">

Gambas Shell V1.2

</div>

<font face="Liberation Sans, Arial, sans-serif"><font size="4" style="font-size: 16pt">**Gambas Shell - gsh - 1.2 - Table of Contents**</font></font>

<div id="Table of Contents1" dir="ltr">

[Introduction 4](#__RefHeading___Toc209_2876409098)

[Requirements 5](#__RefHeading___Toc211_2876409098)

[Quick Overview 6](#__RefHeading___Toc354_2876409098)

[Getting started 6](#__RefHeading___Toc215_2876409098)

[Getting help interactively for gsh 6](#__RefHeading___Toc217_2876409098)

[Overview of Interactive and script syntax 7](#__RefHeading___Toc220_2876409098)

[GSH command Line parameters 9](#__RefHeading___Toc222_2876409098)

[Keyboard input and configuration 10](#__RefHeading___Toc224_2876409098)

[First Scripts an Example 11](#__RefHeading___Toc332_2876409098)

[Lets print hello world 11](#__RefHeading___Toc338_2876409098)

[Lets print hello world 10 time 11](#__RefHeading___Toc340_2876409098)

[Lets look at History 11](#__RefHeading___Toc342_2876409098)

[Lets define a Function/Sub/Procedure 12](#__RefHeading___Toc344_2876409098)

[Lets write a simple Gambas short program interactively 12](#__RefHeading___Toc346_2876409098)

[Lets look at the edit command 13](#__RefHeading___Toc348_2876409098)

[Summary Of what we learned so far 13](#__RefHeading___Toc350_2876409098)

[Lets look at the shell interface to Linux commands 14](#__RefHeading___Toc352_2876409098)

[Lets look at aliases and alias substitution 14](#__RefHeading___Toc334_2876409098)

[Lets look at Global variables 15](#__RefHeading___Toc356_2876409098)

[Lets look at input and output redirection 16](#__RefHeading___Toc336_2876409098)

[Lets look at pipes 17](#__RefHeading___Toc360_2876409098)

[Summary of | and |> output messaging 17](#__RefHeading___Toc22_820234672)

[Now lets look at using pipes to have multiple input streams to a single task! 18](#__RefHeading___Toc606_1004977946)

[Summary of Pipes and Pipe fitting or Tees as they are known in some shells 18](#__RefHeading___Toc26_820234672)

[Gambas Shell Reference 19](#__RefHeading___Toc29_820234672)

[gsh.image 19](#__RefHeading___Toc31_820234672)

[profile.gsh 19](#__RefHeading___Toc33_820234672)

[Onstartup() 19](#__RefHeading___Toc35_820234672)

[Global Variables 19](#__RefHeading___Toc37_820234672)

[$VarName = <value> 19](#__RefHeading___Toc39_820234672)

[$result 20](#__RefHeading___Toc41_820234672)

[$trace 20](#__RefHeading___Toc43_820234672)

[$prompt 20](#__RefHeading___Toc45_820234672)

[$editor 20](#__RefHeading___Toc47_820234672)

[$hexeditor 20](#__RefHeading___Toc49_820234672)

[$alias 20](#__RefHeading___Toc51_820234672)

[$profile 20](#__RefHeading___Toc53_820234672)

[$blockindent 20](#__RefHeading___Toc55_820234672)

[$maxhistory 20](#__RefHeading___Toc57_820234672)

[$historycurrent 20](#__RefHeading___Toc59_820234672)

[$history 20](#__RefHeading___Toc61_820234672)

[$pwd 20](#__RefHeading___Toc63_820234672)

[$env 21](#__RefHeading___Toc65_820234672)

[$helpdisplay 21](#__RefHeading___Toc67_820234672)

[$ 21](#__RefHeading___Toc608_1004977946)

[$UID 21](#__RefHeading___Toc610_1004977946)

[$GID 21](#__RefHeading___Toc612_1004977946)

[Shell operators 22](#__RefHeading___Toc45_3411073610)

[! or | 22](#__RefHeading___Toc614_1004977946)

[< 23](#__RefHeading___Toc49_3411073610)

[> >> 23](#__RefHeading___Toc51_3411073610)

[&> &>> 23](#__RefHeading___Toc53_3411073610)

[|< |> 23](#__RefHeading___Toc55_3411073610)

[HistoryEntryNumber! 23](#__RefHeading___Toc57_3411073610)

[[0]findpattern/replacepattern/ 24](#__RefHeading___Toc616_1004977946)

["#{expression}" 24](#__RefHeading___Toc618_1004977946)

[? 24](#__RefHeading___Toc63_3411073610)

[& 24](#__RefHeading___Toc65_3411073610)

[{ } or Lambda..end 25](#__RefHeading___Toc67_3411073610)

[Code Blocks Defined/Described 25](#__RefHeading___Toc620_1004977946)

[quit 25](#__RefHeading___Toc71_3411073610)

[Global Commands/Functions/Classes 26](#__RefHeading___Toc73_3411073610)

[get <Command> <Command> ... 26](#__RefHeading___Toc75_3411073610)

[edit class|function|variable 26](#__RefHeading___Toc77_3411073610)

[run "Scriptname" 26](#__RefHeading___Toc624_1004977946)

[alias text substitution of values before evaluation 27](#__RefHeading___Toc296_3411073610)

[compile <Script Name> 28](#__RefHeading___Toc298_3411073610)

[@GlobalVariableName(don't include $) 29](#__RefHeading___Toc300_3411073610)

[$parameters 29](#__RefHeading___Toc87_3411073610)

[Sub,function,procedure and class 29](#__RefHeading___Toc626_1004977946)

[Sample Functions for pipe fitting 30](#__RefHeading___Toc304_3411073610)

[Sub filter() ' this is a simple filter to do upper to lower case 30](#__RefHeading___Toc306_3411073610)

[Sub injector(num as integer) ' simple example of a data injector 30](#__RefHeading___Toc308_3411073610)

[Sub Sink() ' simple example of a data sink receiver 30](#__RefHeading___Toc310_3411073610)

[Commands 31](#__RefHeading___Toc93_3411073610)

[cd directorypath - change the current working directory 31](#__RefHeading___Toc95_3411073610)

[clear clear the screen 31](#__RefHeading___Toc97_3411073610)

[clearhist Clears the history of entered commands 31](#__RefHeading___Toc99_3411073610)

[fprint print to a file the content of arrays or collections 31](#__RefHeading___Toc101_3411073610)

[getfile loads a binary copy of the file into a global variable 31](#__RefHeading___Toc103_3411073610)

[hist print a list input lines to the stdout 31](#__RefHeading___Toc105_3411073610)

[jobs <pid> prints a list of current background jobs 31](#__RefHeading___Toc622_1004977946)

[lclass <GlobalClassname> - prints a list of global classes 32](#__RefHeading___Toc107_3411073610)

[lenv prints the current environment for exec 32](#__RefHeading___Toc109_3411073610)

[load <"ImageFileName"> - load an image from a file and make it current 32](#__RefHeading___Toc111_3411073610)

[lprint print the content of arrays or collections 32](#__RefHeading___Toc113_3411073610)

[lsclasses List all the classes in the current environment 32](#__RefHeading___Toc115_3411073610)

[lsubs <GlobalSubName> - prints a list of global functions, Subs, Procs 32](#__RefHeading___Toc117_3411073610)

[lvars <$GlobalVarName> - list all varables or specific variable with content 33](#__RefHeading___Toc119_3411073610)

[onstart() - Executed at startup of interactive session 33](#__RefHeading___Toc121_3411073610)

[readto(GlobalVar as string) For next command redirect output to variable 33](#__RefHeading___Toc123_3411073610)

[resetdefaults resets the system variables to their default value 33](#__RefHeading___Toc125_3411073610)

[resetenv Reset the current image to default 33](#__RefHeading___Toc127_3411073610)

[save <"ImageFileName"> - Save the current image to a file 33](#__RefHeading___Toc129_3411073610)

[traceoff Turns off shell command tracing 33](#__RefHeading___Toc131_3411073610)

[traceon Turns on shell command tracing 33](#__RefHeading___Toc133_3411073610)

[vardel $globalvar - Delete a global variable 34](#__RefHeading___Toc135_3411073610)

[varread $GlobalVarName <"filename"> - read a global variable value from a file 34](#__RefHeading___Toc137_3411073610)

[varstat varname display<true|false> - displays info about a variable 34](#__RefHeading___Toc139_3411073610)

[varwrite $GlobalVarName <"filename"> - write a global variable value to a file 34](#__RefHeading___Toc141_3411073610)

</div>

# <a name="__RefHeading___Toc209_2876409098"></a>Introduction

Gambas Shell(gsh) is a general purpose shell much like bash or sh which may be used for interactive terminal sessions or job control. The major difference being the use of complete Gambas3 Basic syntax with a few exceptions where required to be some what Posix compliant. Its real power is the ability to share data between running processes and to store the state and environment between invocations.

Interactively function can be created and tested individually. And later compiled into a single gambas script.

Gsh required Gambas 3.14 be installed as it’s base Gambas release. Requires apps gbs3, gbx3, gbc3.

Some of the differences are that redirection is to and from Global variable or functions. These variable work through an in memory database. Global variables may be loaded and saved to from files. The functions may open and feed data from a file for example.

The in memory database is utilized though out the shell to store persistent values and use the $varname notation through out scripts and interactive sessions. This is important to understand as gsh compiles and executes blocks of code as they are completed from the command line or read from a script file.

Code blocks are defined as any containing Gambas syntax block as examples for-next, if-endif etc.

To allow programs to be entered for one time use lambda-end notation has been added to the valid syntax.

The remainder of this document attempts to describe the Gambas shell interface and general usage.

The development of this shell started as a test program and fun project for the in memory database and sort of just grew. I enjoy using it now in the day to day operation at work and home.. enjoy!

# <a name="__RefHeading___Toc211_2876409098"></a>Requirements

Gsh has the a few important requirements.

Gambas3 version 3.14.90 or greater.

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

sharedmem library, included in the data section of gsh project files

An installable version of gsh and sharedmem are included the data section of project file

Optionally the fortune app. The onstart() default startup will try to run it….

# Installation

Add Repositories

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**sudo add-apt-repository -y ppa:gambas-team/gambas-daily && sudo apt-get update**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**Install shared memory library**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**gambas3-westwood-sharedmem_3.14.87-0ubuntu1_all.deb**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**Install Gambas shell gsh**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**gsh_1.2.30-0ubuntu1_all.deb**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**Sharedmem and gsh may be downloaded from**</font></font>

<font face="Ubuntu"><font size="2" style="font-size: 10pt">**[https://github.com/justlostintime/GambasShell](https://github.com/justlostintime/GambasShell)**</font></font>

# <a name="__RefHeading___Toc354_2876409098"></a>Quick Overview

### <a name="__RefHeading___Toc215_2876409098"></a>Getting started

Download and install gsh. The project is available from the Gambas farm. The data section of the contains an install .deb and .rpm file to install both the gsh shell and sharedmem lib required to run the Gambas shell. Each should install the other requirements as dependencies.

Once installed you may change your default shell in your login configuration file. After you play with gsh for a while and are happy with it.

Gsh uses two directories, ~/vars where all the files are stored, and ~/bin where created scripts are stored by default. On first startup of the gsh it will create these directories if the don’t exist.

A copy of the default profile called profile.gsh will be copied into the ~/vars directory and loaded into and executed by gsh. This file defines most of the shell builtin commands. These commands are loaded as plugins after being compiled.

Three files will be created by the startup these are

gsh.image – this is the default image used by the shell and will be updated as variable and functions and classes are added as well as when gsh exits. This is the environment used by gsh on all future startups. The state of all global objects are stores here.

_dev/_<span style="font-style: normal">shm/UserNamegsh – this is the storage are for the in memory database strings, arrays and objects</span>

dev/shm/UserNamegshCol – this is the Index/Storage area used to store simple variables and storage pointers.

These files are shared by all instances of the gsh shell for a single user. And may be used to communicate between tasks. It is possible to specify different shared memory databases at gsh start.

When the gsh shell enters interactive mode the onstart() function is executed. Commands and variables may be set here that are required by interactive sessions. The default startup tried to run fortune..

The default onstart() function is defined in the profile.gsh script.

Almost all editable functions and variables may be edited with the built in edit command.

### <a name="__RefHeading___Toc217_2876409098"></a>Getting help interactively for gsh

help – basically this document and functions defined in profile.gsh command summary

or

help <command name> - command name will print a more detailed description

of the external commands loaded from the profile.gsh

### <a name="__RefHeading___Toc220_2876409098"></a>Overview of Interactive and script syntax

You may use most Gambas language and variables definitions.

Regular Gambas variables will not persist between command blocks. Only global variables will denoted with a starting $. Global variables are created and type set on first use and may not change type during their lifetime. Global variables may be removed using ‘vardel $variablename’ then reassigned if data type changes.

Gsh compiles and runs code blocks as a Gambas scripts unless the function or command has been compiled and loaded as a plugin.

USE, INCLUDE and EXTERN may be used in each function definition.

All Subs and Classes are automatically PUBLIC and defined as global.

Example Sub or Command definition

<font size="2" style="font-size: 10pt">sub ex(parm1 as variant) as variant</font>

<font size="2" style="font-size: 10pt">USE gb.gui,mybiz.comp</font>

<font size="2" style="font-size: 10pt">extern malloc(size as integer, count as integer) as pointer in "libc:6"</font>

<font size="2" style="font-size: 10pt">Include xxx</font>

<font size="2" style="font-size: 10pt">while x=yy</font>

<font size="2" style="font-size: 10pt">......</font>

<font size="2" style="font-size: 10pt">......</font>

<font size="2" style="font-size: 10pt">wend</font>

<font size="2" style="font-size: 10pt">end</font>

GSH takes care of compiling the Gambas script correctly.

When a function or class compiles correctly. It is loaded into the shell as a plugin and may be directly executed from the command line in the context of the shell with access to all classes etc.

You may use a lambda expression as the syntax of a single simple inline function. This allows the definition of local variables etc within a script section. More on lambda later. Remember that script lines or block ie. (for-next or any Gambas language component with a begin – end structure) are executed as they are encountered.

For example

<font size="2" style="font-size: 10pt">lambda</font>

<font size="2" style="font-size: 10pt">dim a as string</font>

<font size="2" style="font-size: 10pt">a = “hello world”</font>

<font size="2" style="font-size: 10pt">print a</font>

<font size="2" style="font-size: 10pt">end</font>

Which is not possible normally as Gambas variable are not carried from line to line. This may also be expressed using global variables as follows. But remember that global variables are just that. Available to every copy of gsh running for the current user upon creation.

<font size="2" style="font-size: 10pt">$a = “Hello World”</font>

<font size="2" style="font-size: 10pt">? $a</font>

### <a name="__RefHeading___Toc222_2876409098"></a>GSH command Line parameters

--help Display the help pages

-a --about Display information about gsh

-v --version Display the version information

-s --shmname The name of the in memory database to use. Defaults to username

Two in memory files are created, data segment and Index/Collection segment

-n --noload Do Not load the image, Its already loaded. This is used mainly if

you are not using the default image. Mostly gsh will detect if the

image is already loaded.

-i –image Load a specific image from an image file upon start. The Image can be viewed

as the total environment. It is possible to have many project environments saved.

-D -dictSize Define the size of the space reserved for the in memory database dictionary

The default size is 1.5m.

-M -MemSize Defines the starting allocated variable memory size for in memory database

Defaults to 4.5m.

-m --manual Print the detailed extended help information.

-C --cleanup Force the close of the in memory database then reopen.

-c --command Used by the remote ssh or other access for Posix compliance, not used in other  
cases

-f --from Execute the content of a global variable. The global variable may contain any gsh  
script

-r --runline Execute the following command line

-V --version Same as v - version number

-h --help Get this information

### <a name="__RefHeading___Toc224_2876409098"></a>Keyboard input and configuration

GSH uses the C readline function and it is very configurable please see  
“http://man7.org/linux/man-pages/man3/readline.3.html”

for details on keyboard support and configuration.

The readline package must be installed for gsh to work correctly

# <a name="__RefHeading___Toc332_2876409098"></a>First Scripts an Example

The following is a simple example script. It attempts to include most of the syntax elements and may be entered from the interactive terminal. Follow the example … by entering it into the interactive shell

### <a name="__RefHeading___Toc338_2876409098"></a>Lets print hello world

**? “hello world”** ‘ gambas supports the use of ? To print a value . Hello world is displayed

### <a name="__RefHeading___Toc340_2876409098"></a>Lets print hello world 10 time

**for I as integer = 0 to 10**

**? “hello world”**

**next**

‘ this will print hello world ten times. If you made a mistake you need to start again! No!

‘ you may have noticed that the shell auto indents the code at the beginning of each block.

### <a name="__RefHeading___Toc342_2876409098"></a>Lets look at History

‘ you may execute this again from history by using the entrynumber! Expression

‘ enter:

**hist**

‘ list will display a list of everything we have entered so far

‘ look at the listing and find the line containing the start of the **for** loop

‘ the output should look something like this

**[ 2]for I as integer = 0 to 10**

**[ 3] ? “hello world”**

**[ 4] next**

‘ <span style="font-weight: normal">now enter the history number containing the</span> **for** <span style="font-weight: normal">keyword followed by a !</span>

**2!**

‘<span style="font-weight: normal">you should see hello world ten more times</span>

‘<span style="font-weight: normal">if you made an error when entering you can use the edit history expression to change and rerun it</span>

‘<span style="font-weight: normal">lets change hello world to goodbye world</span>

**[3]hello/goodbye/** <span style="font-weight: normal">‘ this will change the hello to goodbye uses regular expression syntax</span>

**hist** <span style="font-weight: normal">‘ we can see the change</span>

‘<span style="font-weight: normal">lets run it again</span>

**2!**

‘ <span style="font-weight: normal">prints ‘goodbye world’ 10 times</span>

### <a name="__RefHeading___Toc344_2876409098"></a>Lets define a Function/Sub/Procedure

‘All functions/sub/procedures as public so don’t use public keyword.

‘Type the following:

**Sub mytest(msg as string) as string**

**return upper(msg) & “ one more”**

**end**

‘Again you will notice that the shell auto indents as your typing the function

‘ don’t forget the end!

‘ lets run our new function

**? mytest(“this is a message”)** ‘ this will print the message in upper case to the console

### <a name="__RefHeading___Toc346_2876409098"></a>Lets write a simple Gambas short program interactively

‘ improper script code

**dim a as string = “this”** ‘ this will run but variable ’a’ goes away as soon as the line executes  
‘The line was executed immediately after the enter was pressed

**? a** ‘ prints an error it dumps the compiled script with an unknown var

‘correct script code you may use { and } rather than lambda but they are the same. It is possible to pass parameters into a lambda expression. Have a look at the lambda section of this document.

**lambda**

**dim a as string = “this”**

**? a**

**end** ‘ This will print the value of ‘a’ correctly

‘ we can add a call to our mytest in the lambda function by editing it

### <a name="__RefHeading___Toc348_2876409098"></a>Lets look at the edit command

**? $editor** ‘ this prints the editor defined as the default text editor

‘ you can change it now changing by setting the global variable $editor to your favorite editor

**$editor = “/bin/nano”** ‘ I am just setting it to the default again

**edit lambda** ‘ this opens the editor, defaults to nano

‘we can change the **? a** line to read **? mytest(a)**

‘save the file and it will execute as soon as you save it

‘you may only edit the most recent lambda expression

‘ lets change our mytest function to do something else

**edit mytest**

‘change the return line to ‘return upper(msg) & “one more”’

‘save it it will compile but not run the function

‘enter:

**? mytest(“this”)**

‘ you should see ‘**THIS one more**’ printed to the console

### <a name="__RefHeading___Toc350_2876409098"></a>Summary Of what we learned so far

So far we have learned that Subroutines, Functions and Procedures become global as soon as they are created and persist in the environment. These sub routines become immediately available to all other running gsh session upon creation.

We have also learned that each script line is executed as soon as the section of code is completed. And learned that the lambda expression allows us to group Gambas code into related block for execution.

### <a name="__RefHeading___Toc352_2876409098"></a>Lets look at the shell interface to Linux commands

‘To run a Linux command just enter it on the command line

**ls -l**

‘ this will produce the usual directory listing

‘gsh looks for Gambas subroutines/functions/procedures, followed by Linux commands when deciding  
‘how to execute a line. So be careful how you name your functions.

Passing parameters from Gambas variables to Linux commands is a little more complicated than just putting them onto the command line.

So special processing of string, and info starting with $ as follows

### <a name="__RefHeading___Toc334_2876409098"></a>Lets look at aliases and alias substitution

‘alias substitution is performed on the line before being passed to the shell parser

‘ls has an alias defined in the profile.gsh file

‘lets look at the aliases currently defined enter

**alias**

‘you should see a list of current aliases you may create or delete aliases using the alias command

**alias hello=’? “hello world”’**

‘notice the single quote around the definition . This is required

**alias**

‘you should see our new alias listed. Now enter

**hello**

‘ we should see hello world printed. Now lets delete our alias

**alias hello=**

‘ this deleted the definition, we can list them again and see its gone

**alias**

‘ Changing an alias is simple process of redefining it.

### <a name="__RefHeading___Toc356_2876409098"></a>Lets look at Global variables

Global variables persist across command blocks, restarts of gsh, and task and processing using the same in memory database. By default all invocation of gsh by a user accesses the same database.

By convention a $ starts a global variable and is seen by the preprocessor and converted to a database access. So be careful how you use the $. Global are typed at creation by the type of data assigned to them. This can not be changed after creation.

‘enter

**$a = “this is a string”** ‘ this will work well

**? $a** ‘ this will print $a

**$a = 2** ‘ this will print and error about change type

**vardel $a** ‘ this will delete the variable

**$a = 2** ‘ this works

**? $a** ‘prints 2

**vardel $a** ‘remove it again

**$a = “This string”** ‘define it as a string

**? mytest($a)** ‘prints the string in upper case and ‘one more’

And of course we can use

env[“myvalue”] = “this” ‘ to store linux environment values

### <a name="__RefHeading___Toc336_2876409098"></a>Lets look at input and output redirection

There are several forms of output redirection.

‘ output stdout to a global variable enter:

**ls > $a**

**? $a** ‘ displays the listing

‘ output stdout to end of global variable value(concatenated)

**ls >> $a**

**? $a** ‘displays the listing twice

‘input stdin from a global variable

**cat < $a** ‘ displays the listing again

‘output stderr to a variable

**ls nnnnvvvv &> $b** ‘ $b now contains the error file not found

**? $b** ‘ print the error message

‘output stderr to a variable concatenated

**ls nnnnvvvv &>> $b** ‘ $b now contains the error file not found

**? $b** ‘ will display both errors

‘Now lets define a data sink function to receive data

**sub echodata(data as string)**

**print data;**

**flush**

**end**

‘lets use this to display the output from ls … just a simple example

**ls > echodata** ‘ you should see the listing output like normal

‘lets define a null output function

**sub devnull(data as string)**

‘ **do nothing**

**end**

**ls > devnull** ‘ this will do nothing and throw away the data

‘lets define a data source function

**sub datasource() as string**

**return** **“this is the data to\noutput\nto\nthe\nterminal\n”**

**end**

**cat < datasource** <span style="font-weight: normal">‘ this will print the datasource data to the terminal</span>

‘<span style="font-weight: normal">lets use our functions to send and receive data thru cat</span>

**cat < datasource > echodata** <span style="font-weight: normal">‘ this should display the source data to the terminal</span>

‘<span style="font-weight: normal">lets define a filter function that changes data as it is passed through</span>

**sub filterdata(data as string) as string**

**print upper(data)**

**end**

**ls > filterdata ‘ this should display everything in upper case**

‘<span style="font-weight: normal">lets save the output to multiple variables</span>

**ls > $a > $b >> $c ‘** <span style="font-weight: normal">this will place the data into all of the variables and add it to the last</span>

**? $a, $b, $c** <span style="font-weight: normal">‘ this should display the data three times</span>

‘<span style="font-weight: normal">lets send multiple data sources to the command</span>

**cat < $a <$b < $c < datasource** <span style="font-weight: normal">‘ again it should display the data three times, and our source</span>

‘<span style="font-weight: normal">lets define a fileread function to source filedata</span>

**sub filesource(filename as string) as string**

**dim data as string**

**data = file.load(filename)**

**return** **data**

**end**

**cat > filterdata < filesource(user.home &/ “/vars/profile.gsh”)** <span style="font-weight: normal">‘displays file in uppercase</span>

### <a name="__RefHeading___Toc360_2876409098"></a>Lets look at pipes

Pipes allow data to be sent from process to process or many processes

‘<span style="font-weight: normal">lets do a simple pipe USING | OR ! BOTH WORK HERE</span>

**ls | less** <span style="font-weight: normal">‘ should see a list of files in less</span>

‘<span style="font-weight: normal">now lets send the data to a number of process for examples output to cat and less at the same time</span>

**ls |> cat > $b | less** <span style="font-weight: normal">‘ we can look at data with less</span>

**? $b** <span style="font-weight: normal">‘ cat outputs to $b this should print listing again</span>

‘<span style="font-weight: normal">lets add one more process and add our filter function we defined earlier</span>

**ls |> cat > $b |> cat > filterdata | less** <span style="font-weight: normal">‘ you will notice that the listing in uppercase was displayed</span>

‘<span style="font-weight: normal">if you press the up arrow in less the uppercase data will disappear</span>

#### <a name="__RefHeading___Toc22_820234672"></a>Summary of | and |> output messaging

We see here that we can send data to the next task using a | or !. We have also seen that we can send the same data to multiple tasks at the same time for processing.

##### <a name="__RefHeading___Toc606_1004977946"></a>Now lets look at using pipes to have multiple input streams to a single task!

‘lets do a simple multi input stream

**cat |< ls |< ls -l | sort** ‘ this should put out a sorted list of both ls commands

We have seen how we can do pipe fitting with |> and |< to pipe multiple processes into a single process or pipe the output from to many process.

‘ lets try something more complex

**ls -1 |> sort -r > $a | sort > $b** ‘ this will create two sorted lists

**? $a;”\n”;$b** <span style="font-weight: normal">‘We should see the two list one reverse order</span>

‘lets define a gambas function as a filter, we will call it dog and make it bark!

**Sub dog()**

**dim buffer as string**

**while not eof()**

**try line input buffer**

**if error then break**

**print "bark..";buffer**

**wend**

**print "Ruff Ruff!!"**

**end**

‘Don’t forget you can just edit it if there is an error with ‘edit dog’

‘lets try it out

**ls -1 | dog |> sort -r > $a | sort > $b**

**? $a;”\n”;$b** <span style="font-weight: normal">‘We should see the two list one reverse order</span>

‘lets try to bark twice

ls -1 | dog |> sort -r > $a | sort | dog > $b

**? $a;”\n”;$b** <span style="font-weight: normal">‘We should see the two list one reverse order</span>

‘the second list will be bark bark

#### <a name="__RefHeading___Toc26_820234672"></a>Summary of Pipes and Pipe fitting or Tees as they are known in some shells

So we have looked at creating pipes with filters and tees

It is very simple to write Gambas functions and mix them with existing Linux commands.

The |> and |< are unique to gsh and replace the tee used in other shells

# <a name="__RefHeading___Toc29_820234672"></a>Gambas Shell Reference

## <a name="__RefHeading___Toc31_820234672"></a>gsh.image

At Startup gsh loads the environment from the default image ~/vars/gsh.image if it is exists.

This any image may be loded explicitly with the --image startup parameter

The gsh.image file is created when ever the gsh shell exits or save is called with no parameters.

The gsh.image and ~/vars directory will be created if they do not exist upon first startup of GSH.

## <a name="__RefHeading___Toc33_820234672"></a>profile.gsh

This script is executed upon each startup and may be edited.

It defines most of the available commands.

Most of the commands defined here are loaded as plugins after being compiled.  
Therefore they execute in the context of the current shell.

If you edit of change them before restarting the shell then they will be executed as  
external functions in there own context until the next restart or gsh.

Sometimes it is better to quit the shell and restart it if major changes have been made to the

profile scripts. This is needed because GAMBAS runtime is not able to unload a loaded  
class/object.

## <a name="__RefHeading___Toc35_820234672"></a>Onstartup()

This function is executed at the beginning of every interactive session.

## <a name="__RefHeading___Toc37_820234672"></a>Global Variables

Global variables start with $ for example $history .. Case matters

These Variables are not dim'd. Data Type is assigned at first

Use And the type may not change after the first assignment.

Global variables persist and are saved at the time of closing the gsh shell.

Global variables may be used the same way regular variables are used except for iteration

not allowed: for $i = 0 to 100 .....

Global Variables can be referenced in any process or sub process of gsh. They are system wide.

Remember to vardel("varname") at the end of a session if you dont want it to appear when you next start gsh.

##### <a name="__RefHeading___Toc39_820234672"></a>$VarName = <value>

Global Variables Definition, value defines the type and must not change after first use

##### <a name="__RefHeading___Toc41_820234672"></a>$result

This reserved variable will have the returned value after each builtin function is called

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

This variable contains the name of the default text editor

##### <a name="__RefHeading___Toc49_820234672"></a>$hexeditor

This Variable contains the default binary editor for binary information

##### <a name="__RefHeading___Toc51_820234672"></a>$alias

The collection of aliases.

##### <a name="__RefHeading___Toc53_820234672"></a>$profile

set to true or false . Indicates if profile should be reloaded on next start

true means is loaded. False means to load/reload profile.gsh

##### <a name="__RefHeading___Toc55_820234672"></a>$blockindent

This is the characters used when indenting block levels during interactive sessions

set to “ “ 2 spaces by default

##### <a name="__RefHeading___Toc57_820234672"></a>$maxhistory

Maximum line entries to be kept as history

##### <a name="__RefHeading___Toc59_820234672"></a>$historycurrent

The current history entry, never roles over. Use clearhist to reset history

##### <a name="__RefHeading___Toc61_820234672"></a>$history

This is the collection of lines entered.

##### <a name="__RefHeading___Toc63_820234672"></a>$pwd

Current working directory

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

##### <a name="__RefHeading___Toc614_1004977946"></a>! or |

Is used at the beginning of a line to define an external command or force a function to be executed as a process.

In Many cases the shell will detect an external command but using ! forces it to execute as a command or functions as a command | may only be used between commands not at the beginning of a line.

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

##### <a name="__RefHeading___Toc49_3411073610"></a><

Direct content of global variable or source function into external command.

It is allowed to send multiple Variable contents to a command

You may also send variable input to a command in a pipe sequence

Example:

**cat < $f <$t | cat < $r | cat > $b | cat > $s**

##### <a name="__RefHeading___Toc51_3411073610"></a>> >>

Direct Output from an external command to a global variable or sink function

It is allowed to write the output to multiple variables and also pipe to next external command

Example:

**cat < $f < $t > $g > $d | cat < $u > $s | cat | cat > $z**

**>>** appends to variable content or calls a sink function

**>** clears variable first then sets caontent, or calls sink function

##### <a name="__RefHeading___Toc53_3411073610"></a>&> &>>

Direct stderr to a global variable. It is allowed to send it to many variables as needed

Example:

**cc "myprog.c" > $g &> MyFunc() &> $cerr &>> $cerrhist | cat | cat | cat > $z**

**&>>** appends to Variable content, Also may send data to a sink function

**&>** clears variable first then sets value. Also may send data to a sink function

##### <a name="__RefHeading___Toc55_3411073610"></a>|< |>

These allow more that one input/output function.task to feed a command or one command to feed many tasks like a tee in pipe fitting.

Example:

**NetMonitor |< NetConnect1() |< NetConnect2() |> netforward() | cat >> $logger**

In this example network traffic is received by NetMonitor from NetConnect 1 and 2, NetMonitor output goes to netforward and Cat and finally appended into $logger database entry.

**|<** send data to a process from a source function or another process

**|>** send data from a process to a sink function or another process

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

##### <a name="__RefHeading___Toc63_3411073610"></a>?

At the beginning of a line will print what ever follows this is a standard Gambas notation.

For example ? $a;$b,c,d -- will print the content of these variables

##### <a name="__RefHeading___Toc65_3411073610"></a>&

Place this after the last line of your command to execute the command as an independent process.

##### <a name="__RefHeading___Toc67_3411073610"></a>{ } or Lambda..end

Are used to create a block of executable code. Gsh will execute code as it is read.

Also any other block type command will start a block eg for .... next, while...do etc .

example:

<font size="2" style="font-size: 10pt">{ lambda(“this\nthat”) parm1 parm2 ...</font>

<font size="2" style="font-size: 10pt">Dim i As String Dim i As String as a use one function</font>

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

##### <a name="__RefHeading___Toc71_3411073610"></a>quit

End of execution or close gsh session. Gsh shells/scripts return values in global variables

## <a name="__RefHeading___Toc73_3411073610"></a>Global Commands/Functions/Classes

##### <a name="__RefHeading___Toc75_3411073610"></a>get <Command> <Command> ...

List of additional commands to be loaded these are complete modules having many functions only the provided command name may be called from the command line.

Command may be a file name or filename and path as a file "/usr/bin/mycommand" or CommandName which is loaded from ~/vars.

The interface entry point is the function with the same name as command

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

you will be prompted to create a variable,class or function

In summary you can edit just about everything!

##### <a name="__RefHeading___Toc624_1004977946"></a>run "Scriptname"

Execute an external gsh script immediately. Scripts should return information in global variables. This is a Gambas shell script not a Gambas script.

##### <a name="__RefHeading___Toc296_3411073610"></a>alias text substitution of values before evaluation

Alias replace a command at run time with the alias and are defined much the same as posix shell. The input is scanned and matching entries are replaced by the alias. The process is repeated after each substitution until all aliases have been checked ensuring that each is only applied once to the line. Currently aliases don’t support parameter substitution.

Examples from the profile.gsh defaults imported from .profile:

alias fgrep='fgrep --color=auto'

alias grep='grep --color=auto'

alias l='ls -CF --color=auto'

alias la='ls -A'

alias ll='ls -alF'

alias ls='ls --color=auto'

alias cls='clear'

alias home='cd ~'

Aliases must be enclosed in ' single quotes and are applied only to command lines not

program code.

Adding an alias:

The alias keyword followed by the alias name an equal sign and then a single quote substitution string.

alias xxx=’this’

Remove an alias:

Simply assign with no content

Example

alias home ' this will remove the home alias

List all aliases:

Just type the alias command by itself.

##### <a name="__RefHeading___Toc298_3411073610"></a>compile <Script Name>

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

now lets test our new sub enter:

_? asub1(“this”)_

it works!

Lets test it in a silly usage case

<font size="2" style="font-size: 10pt">**cat < asub1(“This message to all\nNot Done\nJoy and life job\nNot hello”) | tr [A-Z][a-z] | grep Not**</font>

<font size="3" style="font-size: 12pt">It works how we want. So now lets produce a standalone Gambas script.</font>

<font size="3" style="font-size: 12pt">**Compile nntest**</font>

<font size="3" style="font-size: 12pt">**for i as integer = 0 to 10**</font>

<font size="2" style="font-size: 10pt">**cat < asub1(“This message to all\nNot Done\nJoy and life job\nhello”) | tr [A-Z][a-z] | grep Not**</font>

<font size="2" style="font-size: 10pt">**next**</font>

<font size="2" style="font-size: 10pt">**end compile**</font>

<font size="3" style="font-size: 12pt">Lets run our standalone script:</font>

<font size="2" style="font-size: 10pt">**nntest**</font>

The script produced will be ready to execute stand alone Gambas Script gbs type.

##### <a name="__RefHeading___Toc300_3411073610"></a>@GlobalVariableName(don't include $)

This will execute the content of the variable as a program and place the text output into the current program line. Sort of self modifying code. It must return a string.

eg. $j = "Print \"\"hello\"\"" ‘this stores program"

? @j ‘this prints hello

###### <a name="__RefHeading___Toc87_3411073610"></a>$parameters

This will contain all the parameters passed to the @variable call

eg $j = "Print $parameters[0]" ‘ this sets the code

? @j("hello") ‘ prints hello that was passed at a parameter

##### <a name="__RefHeading___Toc626_1004977946"></a>  
Sub,function,procedure and class

Each are compiled immediately after creation. If used as a command then they are executed in the context of the current shell they are loaded as plugins to the shell. If used as functions then they execute in the context of the block or app executed. Functions and classes may be edited with the edit command.

## <a name="__RefHeading___Toc304_3411073610"></a>Sample Functions for pipe fitting

These are simple templates for using gambas functions as pipe elements

they can open network connections or a file anything you want to manipulate data.

An example might be

<font size="2" style="font-size: 10pt">DataAnalizer |< ExternThermometer1 |< ExternThermometer2 |< WindSpeedMonitor | > DataReporter | DataRecorder</font>

<font size="2" style="font-size: 10pt">This will feed ExternThermometer1, ExternThermometer2 and WindSpeedMonitor to DataAnalizer</font>

<font size="2" style="font-size: 10pt">The Output from DataAnalyzer is sent to both DataReporter, and Datarecorder.</font>

<font size="2" style="font-size: 10pt">Each function is run as an independent process. When used with the Compile command a standalone Gambas script can be created.</font>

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

###### <a name="__RefHeading___Toc308_3411073610"></a>Sub injector(num as integer) ' simple example of a data injector

<font size="2" style="font-size: 10pt">'' Functions like this can be to inject data into a process stream</font>

<font size="2" style="font-size: 10pt">'' Just have to write to standard output</font>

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

## <a name="__RefHeading___Toc93_3411073610"></a>Commands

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

##### <a name="__RefHeading___Toc99_3411073610"></a>clearhist Clears the history of entered commands

Function clearhist()

Command clearhist()

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc101_3411073610"></a>fprint ... Print to a file the content of arrays or collections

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

##### <a name="__RefHeading___Toc622_1004977946"></a>jobs <pid> Prints a list of current background jobs

This lists all the jobs currently running for a user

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

##### <a name="__RefHeading___Toc111_3411073610"></a>load <"ImageFileName"> Loads a gsh memory image from a file and make it current

Images may be saved to a file and loaded as needed

Images may contain any application environment

Function load(<"filename">)

Command load <"filename">

the default path is ~/vars/filename

The default filename is gsh.image

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc113_3411073610"></a>lprint ... Print the content of arrays, collections, Object or Classes

Having a special _print or write function

function lprint(...) print the valiables

command lprint ..... prints the variables

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc115_3411073610"></a>lsclasses List all the classes in the current environment

This is the Gambas classes collection for the

Current Application

##### <a name="__RefHeading___Toc117_3411073610"></a>lsubs <GlobalSubName> - prints a list of global functions, Subs, Procs

prints the content of functuon if name is provided

function lsub(<subname>)

Command lsub <subname>

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc119_3411073610"></a>lvars <$GlobalVarName> - list all varables or specific variable with content

function lvars(<varname>)

command lvars <varname>

list all if no parameter, other wise varname passed

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc121_3411073610"></a>onstart() - Executed at startup of interactive session

##### <a name="__RefHeading___Toc123_3411073610"></a>readto(GlobalVar as string) For next command redirect output to variable

##### <a name="__RefHeading___Toc125_3411073610"></a>resetdefaults resets the system variables to their default value

this is not destructive and will change all gsh system variables to

their default values

##### <a name="__RefHeading___Toc127_3411073610"></a>resetenv Reset the current image to default

You must call save or quit to save this image to disk

function resetenv()

command resetenv

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc129_3411073610"></a>save <"ImageFileName"> - Save the current image to a file

Images may be saved to a file and loaded as needed

Images may contain any application environment

function save(<"filename">)

Command save <"filename">

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc131_3411073610"></a>traceoff Turns off shell command tracing

Will cause the prining of each input line with time stamp and required terminator

terminator is the current block termination string

command traceoff

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc133_3411073610"></a>traceon Turns on shell command tracing

Will cause the prining of each input line with time stamp and required terminator

terminator is the current block termination string

command traceon

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc135_3411073610"></a>vardel $globalvar - Delete a global variable

as function vardel("varname")

as command vardel "varname"

global functions have format "sub.sub"

global classes have format "class.classname"

returns true if found, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc137_3411073610"></a>varread $GlobalVarName <"filename"> - read a global variable value from a file

Default File name = ~/var/varname

as function - varread("varname <, "filename">)

as command - varread "varname" <"filename”>

returns true if read, false otherwise

$result contains the error text or "OK"

##### <a name="__RefHeading___Toc139_3411073610"></a>varstat varname display<true|false> - displays info about a variable

varname with display=yes defaults to display info other wise just returns Stat

Displays the var type, class etc

##### <a name="__RefHeading___Toc141_3411073610"></a>varwrite $GlobalVarName <"filename"> - write a global variable value to a file

default file name = ~/var/varname

as function - varwrite("varname <, "filename">)

as command - varwrite "varname" <"filename>

returns true if write, false otherwise

$result contains the error text or "OK"

<div title="footer">

May 2020 <sdfield type="PAGE" subtype="RANDOM" format="PAGE">34</sdfield> of <sdfield type="DOCSTAT" subtype="PAGE" format="ARABIC">34</sdfield>

</div>
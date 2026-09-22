# Gambas Shell Script Examples

## Videos

[Simple introduction](https://youtu.be/RBBnSzquVu8)

### Copy Pasting examples to gsh
In order to copy paste the examples below into gsh please add the following line to your ~/.inputrc or if the file is not found then create it and add : `set enable-bracketed-paste off`, 
gsh uses the c readline library for input and can be configured accordingly.

### Using experimental Highlighting on entry 
Interactive entry highlighting is in the experimental stage right now.<br>
`Right now it is not recommended for regular use.`<br>
It may be turned on and off by setting the system variable to:

```
$usehighlight=true
$usehighlight=false
```

## Calling a shell variable as if it were a function
Shell variables can be called as if they were functions with the use of the @ operator\
This allows any variable to be executed, any output from this call is returned in a string[] array.\
Parameters may be passed into the variable call by adding a (var1,.....).\
Parameters inside the variable function are referenced as $0...$n<br>

Defined as:
```
$a = "For i as integer = 0 to 2\nprint i, $0, $1\nnext"
?? @a("This message",34)    ' note the use of ?? which is able to print the content of most data types
```
output:<br>
   0 This Message 34<br>
   1 This Message 34<br>
   2 This Message 34<br>

## Passing Gambas values to a Linux CLI
```
For i as integer = 0 to 10
   echo This is a gambas variable i and the the value = {i}
next
```
Outputs:<br>
This is a gambas variable i and the the value = 0<br>
This is a gambas variable i and the the value = 1<br>
This is a gambas variable i and the the value = 2<br>
This is a gambas variable i and the the value = 3<br>
This is a gambas variable i and the the value = 4<br>
This is a gambas variable i and the the value = 5<br>
This is a gambas variable i and the the value = 6<br>
This is a gambas variable i and the the value = 7<br>
This is a gambas variable i and the the value = 8<br>
This is a gambas variable i and the the value = 9<br>
This is a gambas variable i and the the value = 10<br>

## Passing a Gambas Shell values to linux CLI
```
$a = "This Message"
echo this is the message : $a
```
Outputs:<br>
this is the message : This Message<br>

## Stdout StdIn StdErr redirection in Gambas Shell

Method for inputting data into a cli command from a gsh shell variable, note the new <<< operator is required < is now only for filename, or variable with a file name
```
$a = "this is an input string"
cat <<< $a           ' print the content of $a
```
```
$a = ".profile"
cat < $a             ' print the .profile, A is used as the file name in this case
```
Gambas Variable - the content of a variable may be passed in using {} which will causes the actual value of the variable to be passed.
```
for i as integer = 0 to 2
cat <<< {i}              ' inputs the value of the variable
next
```
```
do
dim a as string = ".profile"
cat < {a}                ' inputs the file name to redirect to cli
done
```
If you make a mistake while typing the above then just type edit at the prompt to fix the error

From a gsh function
```
Sub thisfunc(toprint As String) as string
  return  toprint
end

cat <<< ThisFunc "a message"    ' outputs the string ".profile"
cat <<< {thisfunc("A message")} ' does the same
cat < ThisFunc ".profile"       ' outputs the content of the .profile
cat < { ThisFunc(".profile") }  ' outputs the content of the .profile as well 
```
Redirected output and error output into a gsh shell variable
```
ls -l > $a &> $b
ls -l xxxx > $c &> $d
print $a
? "error output";;quote($b)
? "Output";;quote($c)
? "Error Output";;quote($d)

```
when using a gambas variable 
```
do
public a as string
public b as string
public c as string 
public d as string ' must be public as the write happens outside of the script
ls -l  > a &> b
ls -l xxxx > c &> d
print "a=";quote(a)
print "b=";quote(b)
print "c=";quote(c)
print "d=";quote(d)
done

```
To a file , the name must start with a ./ ~/ or /  or be enclosed in ".."
```
ls -l > ./thisfile
cat ./thisfile
ls -l > ~/thisfile
cat ~/thisfile
ls -l > "bin/thisfile"
cat "bin/thisfile"
```
Use a file as input, it must begin with a ./,  ~/ or / or be enclosed in quotes or it is assumed to be a Gambas variable
```
cat < ./thisfile
cat < ~/thisfile
cat < ../thisfile
cat < "thisfile"
```
Output to a file, notice we need to use a quotes string as the file name
```
ls -l > "myfile1"
cat myfile1
```
Output to a gsh function
This function will be called repeatedly for each write from the cli.<br>
Mostly the function will store data until the cli exits and then do something with the data.
We define the function and then redirect the output from a cli to it.
```
Sub myfunc(indata As Variant) As String
    print "indata : +++++++++++++++++++++++++++++++"
    print  upper(indata)
    print "end of data: +++++++++++++++++++++++++++"
end

ls -l > myfunc            
```
In all cases it is possible to use {(expression)} on the command line to cause the runtime evaluation of some value
```
$a = "saved"
ls -l > {($a&"stuff")}      ' dynamic file name
cat < {$a&"stuff"}          ' dynamic file name
```
## Pipe fitting in the Gambas Shell
Here are some examples of using the full features of the gsh cli interface
```
' Listing with all names uppercase and sent to less
ls -l | tr [a-z] [A-Z] | less
```
```
' Listing with all name uppercase and sent to a variable
ls -l | tr [a-z] [A-Z] > $a
? $a
```
```
' Listing using our own filter and output to less
' there is a test plugin called filter we will use here
' feel free to 'edit filter' to make it do what ever you want
' or copy it as a template. It is just a gsh script.
ls -l | filter | less
```
```
' now how to capture the result code of a cli command
' It is not possible to put a cli inline with gambas code yet so
' capturing and testing will have to do for now 
do
ls -l > "myfile1" !> $a
if $a = 0 then print "ok"
done
```
```
' of course we could write for ok
ls -l && echo ok || echo failed
```
```
' and failed
ls -l /wweww && echo ok || echo failed
```
' so the && and || operators are supported for cli interface statements
' it would be perfectly valid to put a gsh function into this line
' lets define some simple functions
```
sub mygood() :; print "good" :; end
sub mybad() :; print "no good" :; end
```
```
' lets run an example both good and bad
ls -l > /dev/null && mygood || mybad
ls -l /dfssdfhg &> /dev/null && mygood || mybad 
```
Those are some basics of the cli but we can do much more<br>
Pipe fitting is built into the cli interface
```
' lets create two pipelines for processing the data
' One result is uppercase and one is all lower case
ls -l |> tr [a-z] [A-Z] > $b |> tr [A-Z] [a-z] > $c
? $b
? $c
```
The |> and |< operators allow multiple sources and sinks for each pipeline
```
' this line will input both ls and ls / into cat which is piped to less
cat |< ls -l |< ls -l / | less
```
Of course we can use gsh subroutines in these pipelines as well.<br>
Lets define a simple example that outputs a list of numbers.
```
sub numgen() :; for i as integer = 0 to 10 :; print format(i,"00#") :; next :; end
' lets test it
numgen
```
It printed 1 to 10 so far so good<br>
So let's use it as a source in the pipe stream
```
cat |< numgen |< ls / | sort | less
```
You can of course mix and match all of the above into any combination of gambas functions and linux cli commands.<br>
<br>

## Using a gsh function as if it were a linux cli
It is also possible to use a gsh function as if it were a linux cli function by using the prefix `!'.<br>
In this example we will reuse the numgen function we created earlier as into to sort and less. To get the reverse order of the numgen output.
```
!numgen | sort -r | less
```
We can also use the expansion expressions as input to the pipeline
```
!?? $"x{000..100..2}" | sort -r | less
```
## Using Enumeration and Expansion in a gambas shell script
It is possible to use both expansion and enumeration in a gambas program line in script.
The following section detail the syntax of a enumeration or expansion. Here we outline how to
use it in gambas script. Quick reminder: scripts can use a :; combination to separate statements<br>
<br>
This is a simple enumeration, iterating over a set of numbers.
```
for each i as integer in $"0..10":;? i:;next
```
This is a textual enumeration, where text is included into the generated list.
```
for each s as string in $"Dname{1..3}ext{a..c}":;? s:;next
```
This is a simple file name expansion from current directory
```
For each s as string in $"*.*":;? s:;next 
```
This is an example of an enumerated file expansion
```
for each s as string in $"dir{a..c}/*.*":;? s:;next 
```
## Globstar recursive directory searches
globstar is a shell option that enables recursive directory searching using the `**` pattern. When it is enabled, `**` will match all files, directories, and nested subdirectories at any depth (including zero levels down). By default, this option is turned off.<br>
it functions in the same way that Bash globstar does.
To turn it off or on:<br>
on : $globstar = true<br>
off: $globstar = true<br>
Check if it is set : ? $globestar
This is a recursive file expansion when globstar is true. By default globstar is false.
```
$globstar = true
do
print "Be patient this could take some time depending upon your directory hierarchy!" 
For each s as string in $"**/*.*":;? s:;next 
done 
$globstar = false
```

## Examples of expansion in scripts

You must use ! with mkdir as it conflicts with gambas mkdir which does not respect current directory
So to force the use of the linux mkdir cli version we will prefix it with a `!`.<br>
Here we will create a sample directory and subdirectories to demonstrate the expansion and enumeration when used with file commands.
```
!mkdir -p  $"examples/m{0..5}testdir"
cd examples
ls
```
outputs should look like:<br>
m0testdir  m1testdir  m2testdir  m3testdir  m4testdir  m5testdir<br>
<br>
Now lets create a number of test files under each of the ones we just created.
```
touch $"m{0..5}testdir/s{0..5}testfile"
ls m*
```
Output should look like :<br>
m0testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
m1testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
m2testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
m3testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
m4testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
m5testdir/:<br>
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile<br>
<br>
Now let's list every file we created that starts with s2....
```
ls $"m*/*[2]*"
```
Output should look like:<br>
m0testdir/s2testfile  m1testdir/s2testfile  m2testdir/s2testfile  m3testdir/s2testfile  m4testdir/s2testfile  m5testdir/s2testfile<br>

## Complex Enumeration in scripts
The following are valid enumeration types
```
echo $"0..100" $"a..z" $"z..a" $"100..0"
```
Output should look like:<br>
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 a b c d e f g h i j k l m n o p q r s t u v w x y z z y x w v u t s r q p o n m l k j i h g f e d c b a 100 99 98 97 96 95 94 93 92 91 90 89 88 87 86 85 84 83 82 81 80 79 78 77 76 75 74 73 72 71 70 69 68 67 66 65 64 63 62 61 60 59 58 57 56 55 54 53 52 51 50 49 48 47 46 45 44 43 42 41 40 39 38 37 36 35 34 33 32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>
<br>
```
echo $"{a..c}{3..0}{z..x}"
```
Output should look like:<br>
a3z a3y a3x a2z a2y a2x a1z a1y a1x a0z a0y a0x b3z b3y b3x b2z b2y b2x b1z b1y b1x b0z b0y b0x c3z c3y c3x c2z c2y c2x c1z c1y c1x c0z c0y c0x<br>
<br>
The enumeration expression of format `$"enumeration,enumeration, etc.."` as seen above always returns a string[] that can be used anywhere a normal gambas shell expression is used.
Expressions enumeration can contain from to and step length notation is from..to..step, step is used as up or down depending on the values of the from and to, first is higher or lower than the second. values can both numeric and alphabetic. if there is more than one set then {} should be used to indicate nesting and accumulated sets.
```
for each i as integer in $"0..10..2"
   print i;;
next
```
outputs:<br>
0 2 4 6 8 10<br>
<br>
With Characters
```
for each i as variant in $"a..z..2"
   print i;;
next
```
outputs:<br>
a c e g i k m o q s u w y <br>
<br>

Nested enumeration.<br>
The following iterates through the letters and then adds the number 1 to 4 to each of the letters.
```
for each i as variant in $"{a..e..2}{1..4}"
   print i;;
next
```
outputs:<br>
a1 a2 a3 a4 c1 c2 c3 c4 e1 e2 e3 e4<br>
<br>

Expansion sets may be separated by commas, notice the space between the {} sets<br>
```
echo $"{0..5,ghk,fgh} {a..e}"
```
outputs:<br>
0 1 2 3 4 5 ghk fgh a b c d e<br>
<br>
Expansion sets may be separated by commas, notice no space between the {} sets<br>
```
echo $"{0..2,ghk,fgh}{a..e}"
```
outputs:<br>
0a 0b 0c 0d 0e 1a 1b 1c 1d 1e 2a 2b 2c 2d 2e ghka ghkb ghkc ghkd ghke fgha fghb fghc fghd fghe<br>
<br>

Expansion sets may be separated by commas, notice `!` between the {} sets<br>
```
echo $"{0..2,ghk,fgh}!{a..e}"
```
outputs:<br>
0!a 0!b 0!c 0!d 0!e 1!a 1!b 1!c 1!d 1!e 2!a 2!b 2!c 2!d 2!e ghk!a ghk!b ghk!c ghk!d ghk!e fgh!a fgh!b fgh!c fgh!d fgh!e<br>
<br>

## Alias Definitions

simple declaration:<br>
```
alias cls='clear()'
alias ls='ls --color=auto'
```
enter alias by itself to get a list of aliases
```
alias
```

#### To remove an alias

For this example we can create the xxx alias and then delete it.
```
alias xxx='ls -l'
xxx ' test the alias is working
alias xxx=
```
If you want to keep an alias it should be added to your:<br>
'~/.gshrc' file.

#### Parameterized alias

aliases may have any number of parameters, they work just like a gambas subst() function
```
alias jfor()='for j as integer = &1 to &2 :; &3 :; next'
```
notice that you can use :; combination to separate statements.
you would use this alias like
```
jfor(0,20,print j;;)
```
output:<br>
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19<br>


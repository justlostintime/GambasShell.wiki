## Statement Seperator changed 
Statement seperators have changed from : to :; as gambas now supports 
name spaces which use the : to separate namespace from contained variables.

## Change in Linux cli variable passing
$[GambasVarName] - pass a gambas variable to the CLI
$GshVariableName - pass gambas shell variable to the CLI

## Parameterized Alias format changed
```
defined as :
alias ifor()='for i as integer = 0 to &1:&2:next'
Used as:
ifor(20,'print "this is an alias use";;i:print i+1')
Max of 20 parameters are allowed
parameters may be enclosed in '..' for complex information and may contain other aliases
colon is recognized in alias as statement separators.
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
begin(parm1)
  dim a as string = "This Parm"&param[0]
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
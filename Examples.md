# Gambas Shell Script Examples

## Examples of expansion in scripts
```
' Must use ! with mkdir as conflict with gambas mkdir which does not respect current directory
'so force to use cli version with !
!mkdir examples
cd examples
!mkdir $"m{0..5}testdir"
ls
outputs:
m0testdir  m1testdir  m2testdir  m3testdir  m4testdir  m5testdir
touch $"m{0..5}testdir/s{0..5}testfile"
ls m*
Outputs:
m0testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
m1testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
m2testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
m3testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
m4testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
m5testdir/:
s0testfile  s1testfile  s2testfile  s3testfile  s4testfile  s5testfile
ls $"m*/*[2]*"
outputs:
m0testdir/s2testfile  m1testdir/s2testfile  m2testdir/s2testfile  m3testdir/s2testfile  m4testdir/s2testfile  m5testdir/s2testfile

.globstar can be set to allow recursive search for matches
.globstar = true
```

## Alias Definitions




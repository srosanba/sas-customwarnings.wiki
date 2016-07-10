Here is some minutiae related to custom WARNING messages.

### Minutiae 1
```
put 'WAR' 'NING: blah';
put 'WAR' 'NING- bleh';
```
Using a `-` after the word WARNING will result in text that is indented like a WARNING, and with the same color as a WARNING, but the word WARNING itself is not written to the log. The above code will result in:
```
WARNING: blah
         bleh
```
The same thing works in macro land.
```
%put %str(W)ARNING: blah;
%put %str(W)ARNING- bleh;
```

### Minutiae 2
```
put 'W' 'ARNING: blah' / usubjid= / aeseq= / ;
```
Using a `/` in a `put` statement will result in a line break in the log. The above code will result in:
```
WARNING: blah
USUBJID=867-5309
AESEQ=14
```
The `/` character will not produce a line break in a macro `%put` statement. You have to use multiple `%put` statements and the `-` technique (see Minutiae 1) to achieve the same effect in macro land.

### Minutiae 3
```
%if %nrbquote(&param1) eq %str() ...;
```
As a rule of thumb, it is advisable to use `%nrbqoute` and `%str` on either side of your operator in a maro `%if` expression. These are generally overkill with simple values of `&param1`, but the minute someone throws a special character at you (`-`, `%`, `&`, etc.) you'll wish you had put the `%nrbquote` in from the start. 

Next page: [Six of One...](https://github.com/srosanba/sas-customwarnings/wiki/Six%20of%20One...)
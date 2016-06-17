There are several different ways to break up the word WARNING in your data step.

```
data _null_;
   put 'W' 'ARNING: ...';
   put 'WAR' 'NING: ...';
   put 'WAR'"NING: ...";
run;
```

Likewise, there are several different ways to break up the word WARNING in macro land.

```
%put %str(W)ARNING: ...;

%put %sysfunc(cats(WAR,NING:)) ...;

%let myW=WARN;
%let myI=ING;
%put &myW.&myI.: ...;
```
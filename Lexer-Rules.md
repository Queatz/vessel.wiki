### Reserved Characters
```
{ }  logical scope block
[ ]  object
( )  expression grouping
,    statement separator
.    left accessor
..   right accessor
:    assign
::   const assign
?    true conditional
??   false conditional
!    break
!!   loop
'    string literal
#    comment
```

### Order of Operations

`#` > `( )` > `,` > `?` > `:`

## Allowed Syntax

### { }

Surrounding whitespace ignored.

* `{} named` Call `named` of `{}`.
* `named {}` Make a reference called `named` to `{}`.

### [ ]

Surrounding whitespace ignored.

* `[] named` Call `named` of `[]`.
* `named []` A class called `named`.

### ( )

Surrounding whitespace ignored.

### ,

Surrounding whitespace ignored.

### .

* ` .` Reference to `this`.
* ` .scope` Reference to `this.scope`.
* `scope.named` Reference to `named` of `scope`

### ..

* ` ..` Reference to `arg`.
* ` ..named` Reference to `arg.named`.

### :

* ` :scope` Implant a reference to `scope` called `scope`.
* `named: expression` Set `named` to `expression`.

### ::

Same as above.

### ?

* `expression1 ? expression2` Evaluate `expression2` if `expression1` is `true`.

### ??

* `expression1 ?? expression2` Evaluate `expression2` if `expression1` is `false`.


### !

* `!` Return with `null`.
* `! expression` Return with `expression`.


### !!

`!!` Loop to beginning of block.

### '

`'...'`

### *#*

`#`
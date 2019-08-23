Basic Example
# 1) Goal 
Create a simple parser for a simple programing language.
```
a = 3;
b = 1;
;
```

# 2) How to do it
```
@p maximum_input_line_length = infinity

@O@<basic.con@>==@{
    program
      : statement+
      .

    statement
      : identifier '=' integer ';'
      / ';'
      .
@}

@O@<basic.gla@>@{
    identifier: $[a-zA-Z]
    integer: $[0-9]+
@}
```
Create parser:
```
eli -> basic.fw:exe > .
```
```
# Goal 
We restrict our tinyC language as follows: 
* Only assignments are allowed 
* All identifiers are predefined using a single character letter
* We can only assign integer literals to variables
A valid program might be:
```
a = 3;
b = 1;
z = 7;
```
We want to create a Lexer/Parser using ELI for this restricted language.

# How to do it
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
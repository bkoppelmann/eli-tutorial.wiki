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

## FunnelWeb
Eli uses [FunnelWeb](http://ross.net/funnelweb/) to express [literate programming](https://en.wikipedia.org/wiki/Literate_programming). However, for our purposes you can see each file as a definition for many different files. For example if `top.fw` contains:
```
@O@<example.file>==@{
This is an example file.
}
@O@<other.txt>==@{
Other text.
}
```
then ELI will create two files called `example.file` with the content `"This is an example file".` and `other.txt` with the content `"Other text"`. 

## Used [file types](File-Types)
For our first ELI compiler we care about two file type `*.con` for the concrete grammar defining the parser and `*.gla` for the lexer. 

# Concrete Grammar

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
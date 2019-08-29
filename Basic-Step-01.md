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

## First Grammar Rule
Our first rule is called `program` and defines that our program contains any number of statements, but at least one. Eli uses a variant of the [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form) language to define this grammar rule:
```
@O@<basic.con@>==@{
    program
      : statement+
      .
@}
```
## Defining statement
If we look at the example statement `a = 3;` it is comprised of and identifier `a` the character `=` and integer number `3` and the character `;`. Our rule for `statement` reflects exactly that.
```
@O@<basic.con@>==@{
    program
      : statement+
      .

    statement
      : identifier '=' integer ';'
      / ';'
      .
@}
```
However, our language allows empty statements. For example `a=5;;b=6` contains three statements where the middle one is empty. To represent that in our rule, we use '/' to allow an alternative to `identifier '=' integer ';'`. So a statement is either in the form `identifier '=' integer ';'` or just an semicolon. Now the only thing left is to define the `identifier` and `integer`.

## Lexer
To specify `identifier` and `integer` we use [regular expressions](https://en.wikipedia.org/wiki/Regular_expression). An `identifier` in our language is only a single english character and
a integer is a sequence of digits. Note in the example that regular expression always have to start with a '$':
```
@O@<basic.gla@>@{
    identifier: $[a-z]
    integer: $[0-9]+
@}
```
Congratulations you have created your first grammar using Eli. Now the only thing left is to convert this into a parser program that recognizes our tiny language.

## Creating a parser
Assemble the code snippets into the file `basic.fw` and start Eli. Type in the Eli shell:
```
Eli Version 4.8.1 (? for help, ^D to exit)
-> basic.fw:exe > .
```
Now Eli creates a file `basic.fw.exe` in the same folder. Now lets feed a simple program to it:
```
echo 'a=5;' | ./basic.fw.exe
```
When we run it nothing happens. This means the program was successfully recognized. If you remove the ; and run it again, you will see a syntax error. 

## [Complete Code](https://github.com/bkoppelmann/eli-tutorial/blob/master/basic/01/basic.fw)
Note, the first line is a FunnelWeb macro that allows line in the file to have any length. Per default the length is 80 characters.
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
    identifier: $[a-z]
    integer: $[0-9]+
@}
```
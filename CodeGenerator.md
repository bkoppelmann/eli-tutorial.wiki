# 1) Goal
The stack frame layout is abstracted by using an explicitallocainstruction  to  allocate  stack  space  and  return  a(typed) pointer to it,  making all stack operations explicit.
```
a = 5;
b = 7;
```
```
define i32 @main() {
  %a = alloca i32
  store i32 5, i32* %a

  %b = alloca i32
  store i32 7, i32* %b

  ret i32 0
}
```
# 2) How to do it
```
@p maximum_input_line_length = infinity

@O@<codegen.con@>==@{
    program
      : statements
      .

    statements
      : statements statement
      | statement
      .

    statement
      : identifier '=' integer ';'
      / ';'
      .
@}

@O@<codegen.gla@>@{
    identifier: $[a-zA-Z]
    integer: $[0-9]+
@}


@O@<codegen.lido@>@{
    RULE: program ::= statements COMPUTE
        PTGOut(PTGProgram("empty"));
    END;
@}

@O@<codegen.ptg@>==@{

Program: "define i32 @@main() {\n"
            $1 string
         "\nret i32 0\n }"

@}
```
Introduction to Attributes (draw AST)
```
@O@<codegen.lido@>@{
    ATTR code: PTGNode;

    RULE: program ::= statements COMPUTE
        program.code = PTGProgram("empty");
        PTGOut(program.code);
    END;
@}
```
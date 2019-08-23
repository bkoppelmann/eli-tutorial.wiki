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
PTGOut for statements (Leave empty statement rule out for common error)
```
@O@<codegen.lido@>@{
    ATTR code: PTGNode;

    RULE: program ::= statements COMPUTE
        program.code = PTGProgram("empty");
        PTGOut(program.code);
    END;

    RULE: statement ::= identifier '=' integer ';' COMPUTE
        statement.code = PTGAssignment("a", 5);
        PTGOut(statement.code);
    END;

    RULE: statement ::= ';' COMPUTE
        statement.code = PTGEmpty();
        PTGOut(statement.code);
    END;

@}

@O@<codegen.ptg@>==@{

Program: "define i32 @@main() {\n"
            $1 string
         "\nret i32 0\n }"
Assignment: "%" $1 string " = alloca i32\n"
            "store i32 " $2 int "i32* %" $1 string "\n"
Empty: "\n"
@}
```
Use stringtable/integer values for codegen
```
@O@<codegen.gla@>@{
    identifier: $[a-zA-Z] [mkstr]
    integer: $[0-9]+ [mkint]
@}


@O@<codegen.lido@>@{
    ATTR code: PTGNode;

    RULE: program ::= statements COMPUTE
        program.code = PTGProgram("empty");
        PTGOut(program.code);
    END;

    RULE: statement ::= identifier '=' integer ';' COMPUTE
        statement.code = PTGAssignment(StringTable(identifier), integer);
        PTGOut(statement.code);
    END;

    RULE: statement ::= ';' COMPUTE
        statement.code = PTGEmpty();
        PTGOut(statement.code);
    END;

@}

@O@<codegen.specs@>==@{
$/Tech/Strings.specs
@}
```
CodeGen in correct order
```
@O@<codegen.lido@>@{
    ATTR code: PTGNode;

    RULE: program ::= statements COMPUTE
        program.code = PTGProgram(statements.code);
        PTGOut(program.code);
    END;

    RULE: statements ::= statements statement COMPUTE
        statements[1].code = PTGCodeUnion(statements[2].code, statement.code);
    END;

    RULE: statements ::= statement COMPUTE
        statements.code = statement.code;
    END;

    RULE: statement ::= identifier '=' integer ';' COMPUTE
        statement.code = PTGAssignment(StringTable(identifier), integer);
    END;

    RULE: statement ::= ';' COMPUTE
        statement.code = PTGEmpty();
    END;
@}
@O@<codegen.ptg@>==@{

Program: "define i32 @@main() {\n"
            $1
         "\nret i32 0\n}"
Assignment: "%" $1 string " = alloca i32\n"
            "store i32 " $2 int ", i32* %" $1 string "\n"
Empty: "\n"

CodeUnion: $1 $2
@}
```
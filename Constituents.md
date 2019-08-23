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
    identifier: $[a-zA-Z] [mkstr]
    integer: $[0-9]+ [mkint]
@}


@O@<codegen.lido@>@{
    ATTR statement_code: PTGNode;
    ATTR code: PTGNode;

    RULE: program ::= statements COMPUTE
        program.statement_code = CONSTITUENTS statement.code
          WITH (PTGNode, PTGCodeUnion, IDENTICAL, PTGNull);
        program.code = PTGProgram(program.statement_code);
        PTGOut(program.code);
    END;

    RULE: statement ::= identifier '=' integer ';' COMPUTE
        statement.code = PTGAssignment(StringTable(identifier), integer);
    END;

    RULE: statement ::= ';' COMPUTE
        statement.code = PTGNULL;
    END;
@}

@O@<codegen.specs@>==@{
$/Tech/Strings.specs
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
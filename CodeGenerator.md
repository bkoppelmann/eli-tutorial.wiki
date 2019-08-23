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
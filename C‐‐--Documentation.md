## General Structure
Codes of this language are written in files with ```.cmm``` file extension. these files consist of three main parts:
1. Struct Declarations
2. Function Declarations
3. Main Block
note that these parts must appear in that exact order.
### General Syntax Rules
C-- distinguishes lowercase and uppercase letters. "Space" and "Tab" characters do not affect the output.
### Comments
Comments are placed inside /*...*/ blocks and do not affect the program's execution. 

## Naming Rules
names chosen for variables, structs, and functions must follow these rules:
- They must only contain letters, digits, and underscores.
- They must not start with numbers.
- They must not be a [keyword](#keywords).
- All function names must be unique.
- All struct names must be unique.
- All variable names must be unique in their scope.

here is a simple code in this language:
```
struct A begin
    bool var1
    bool var2
end

/*this is a comment*/

bool B(struct A a)
    return a.var1

main() begin
    struct A a1
    display(B(a1))
end
```

### Keywords
There are 21 total keywords in this language, all of which are listed below.
- ```struct```
- ```main```
- ```int```
- ```bool```
- ```list```
- ```void```
- ```while```
- ```do```
- ```if```
- ```else```
- ```return```
- ```get```
- ```set```
- ```begin```
- ```end```
- ```display```
- ```append```
- ```size```
- ```true```
- ```false```
- ```fptr```




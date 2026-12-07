# EX-2: GENERATION OF LEXICAL TOKENS USING LEX/FLEX TOOL

**Name:** RISHI BALA KARTHICK K  
**Register Number:** 212225040337 <br>
**Department:** Computer Science and Engineering  
**Date:** 07-12-2026

---

## AIM

To write a LEX program to implement a lexical analyzer to recognize a few patterns.

## ALGORITHM

1. Start the program.
2. A LEX program consists of three parts:
   - Declaration section.
   - Translation rules section.
   - Auxiliary procedures section.
3. The declaration section includes the declaration of variables, manifest constants, and regular definitions.
4. The translation rules of a LEX program are statements of the following form:

```text
P1 {action}
P2 {action}
...
Pn {action}
```

5. Write a program in the text editor and save it with the `.l` extension.
6. Compile the LEX program using the LEX/FLEX compiler to generate the output file `lex.yy.c`.

   Example: `flex filename.l`

7. Compile the generated C file using the GCC compiler.
8. Execute the program with the input file and verify the recognized lexical tokens.
9. Stop the program.

---

## PROGRAM

### LEX PROGRAM

**File Name:** `exp_0337.l`

```c
%{
#include <stdio.h>
#include <stdlib.h>
int COMMENT=0;
%}

identifier [a-zA-Z][a-zA-Z0-9]*

%%

#.* { printf("\n%s is a PREPROCESSOR DIRECTIVE",yytext);}

int | float | char | double | while | for | do | if |
break | continue | void | switch | case | long | struct | const | typedef | return | else |
goto {if(!COMMENT)printf("\n\t%s is a KEYWORD",yytext);}

"/*" {COMMENT = 1;}
"*/" {COMMENT = 0;}

{identifier}\( {if(!COMMENT)printf("\n\nFUNCTION\n\t%s",yytext);}

\{ {if(!COMMENT) printf("\n BLOCK BEGINS");}

\} {if(!COMMENT) printf("\n BLOCK ENDS");}

{identifier}(\[[0-9]*\])? {if(!COMMENT) printf("\n %s IDENTIFIER",yytext);}

\".*\" {if(!COMMENT) printf("\n\t%s is a STRING",yytext);}

[0-9]+ {if(!COMMENT) printf("\n\t%s is a NUMBER",yytext);}

\)(\;)? {if(!COMMENT) printf("\n\t");ECHO;printf("\n");}

\( ECHO;

= {if(!COMMENT)printf("\n\t%s is an ASSIGNMENT OPERATOR",yytext);}

<= |
>= |
< |
== |
> {if(!COMMENT) printf("\n\t%s is a RELATIONAL OPERATOR",yytext);}

[+*/-] {if(!COMMENT)printf("\n\t%s is an ARITHMETIC OPERATOR",yytext);}

[ \t\n]+ ;

. ;

%%

int main(int argc,char **argv)
{
    if (argc > 1)
    {
        FILE *file;
        file = fopen(argv[1],"r");
        if(!file)
        {
            printf("could not open %s \n",argv[1]);
            exit(0);
        }
        yyin = file;
    }
    yylex();
    printf("\n\n");
    return 0;
}

int yywrap()
{
    return 1;
}
```

---

## INPUT

```c
a=b+c*e
```

---

## OUTPUT

### Lexical Token Recognition Output

<img width="1917" height="357" alt="image" src="https://github.com/user-attachments/assets/532e314e-ae80-4de7-9d9b-f2ed4fbe8d3e" />

---

## COMPILATION AND EXECUTION

Execute the following commands in PowerShell.

### Step 1: Generate the lexical analyzer

```powershell
flex exp_0337.l
```

### Step 2: Compile the generated C file

```powershell
gcc lex.yy.c -o exp_0337.exe
```

### Step 3: Execute the program

```powershell
.\exp_0337.exe input.txt
```

**Note:** The `input.txt` file should contain the input program:

```c
a=b+c*e
```

---

## RESULT

Thus, the lexical analyzer was implemented using the LEX/FLEX tool to recognize different patterns, and the output was successfully verified.

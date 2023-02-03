```

Suppose that we want to describe Java style class declarations like these using a grammar: 
One such grammar for this is 

(1) C → P F class identifier X Y 
(2) P → public  
(3) P → ε 
(4) F → final 
(5) F → ε 
(6) X → extends  identifier
(7) X → ε 
(8) Y → implements I 
(9) Y → ε 
(10) I → identifier J 
(11) J → , I            (note the comma before the I) 
(12) J → ε 
```

Prepare a file named "input.data" which contains the following some Java style class declaration statements:
```

class Car extends Vehicle 
public class JavaIsCrazy implements Factory, Builder, Listener 
class 24Test
public final class President extends Person implements Official 
class Car extends Vehicle, Bus
```



### LEX
```
%option noyywrap
%{
	#include<stdio.h>
	#include "y.tab.h"
%}

%%

"public" {return public;}
"final"  {return final;}
"class"  {return class;}
"extends"  {return extends;}
"implements" {return implements;}

[a-zA-Z_][a-zA-Z0-9_]* {return identifier;}
","  {return comma;}

[ \t]  ;
.|\n  {return yytext[0];}

%%

```


### Yacc
```
%{
	#include<stdio.h>
	extern FILE *yyin;
	void yyerror(char *s);
%}

%token public final class extends implements identifier comma

%% 

line: line C '\n'  {printf("Compilation Successful \n");}
	| line '\n'
	|
	| error '\n'  {yyerrok;} 
	;

C: P F class identifier X Y 
   ;

P: public
    | 
    ;

F: final
    |
    ;

X: extends identifier
    | 
    ;

Y: implements I
    |
    ;

I: identifier J
    ;
	
J: comma I
   | 
    ;

%%

int main()
{
	FILE *myfile = fopen("E:\\Documents\\Compiler\\Lex and Yac\\yacc\\Task2.data", "r");
	if(!myfile)
	{
		printf("I cant locate file\n");
	}
	else
	{
		printf("Scanning from file\n");
		yyin = myfile;
		yyparse();
		fclose(myfile);
	}
	getchar();
	return 0;
}

void yyerror(char *s)
{
	printf("error: %s \n",s);
}

```

### LEX

```
%option noyywrap
%{
	#include<stdio.h>
	#include "y.tab.h"
%}

%%
[a-z] {yylval = *yytext - 'a'; return variables;}
[0-9]+  {yylval = atoi(yytext); return digits;}

[ \t]  ;
.|\n  {return yytext[0];}

%%
```



### YACC
```
%{
	#include<stdio.h>
	void yyerror(char *s);
	int symbol[26];
%}

%token variables digits
%left '+' '-'
%left '*' '/'

%% 

line:
	line stmt '\n'	
	| line expr '\n'   {printf("%d \n", $2);}
	| line '\n'
	|
	| error '\n'	{yyerrok;}
	;

stmt:
	variables '=' digits   {symbol[$1] = $3;}
	| variables '=' expr	{symbol[$1] = $3;}
	;

expr: 
	expr '+' expr   {$$ = $1 + $3;}
	| expr '-' expr {$$ = $1 - $3;}
	| expr '*' expr  {$$ = $1 * $3;}
	| expr '/' expr  { if($3 == 0)
			{printf("Divided 0 error\n");}
			
			else{
			   $$ = $1 / $3;
			}

			}
	| digits 
	| variables	{$$ = symbol[$1];}
	| '(' expr ')'  { $$ = $2;}
	| '-' expr	{ $$ = -$2;}
	;


%%

void yyerror(char *s)
{
	printf("error: %s \n",s);
}

int main()
{
	yyparse();

	getchar();
	return 0;
}

```


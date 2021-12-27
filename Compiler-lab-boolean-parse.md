
## Expressoion
Write a Yacc program that takes Boolean expressions as input [as given by the following grammar] and 
produces the truth value of the expressions.

	bexpr --> bexpr or bterm | bterm 
	bterm --> bterm and bfactor | bfactor 
	bfactor --> not bfactor | ( bexpr ) | true | false

### lex

		%option noyywrap
		%{
			#include<stdio.h>
			#include "y.tab.h"
		%}

		%%

		"true"	{yylval = 1; return true;}
		"false"	{yylval = 0; return false;}
		"and"	{return and;}
		"or"	{return or;}	
		"not"	{return not;}
		[ \t]	;	
		\n	{return '\n';}
		.	{return yytext[0];}

		%%


### yacc

		%{
			#include<stdio.h>
			void yyerror(char *s);
		%}

		%token true false and or not

		%%

		rules:
			 rules bexpr '\n'	{ if($2 == 0)
							printf("false\n");
						  else if ($2 == 1)
							printf("true\n");
						}
			
			|error	'\n'	{yyerror("compilation error \n");}
			|
			;
		bexpr:
			  bexpr or bterm	{$$ = $1 || $3;}
			| bterm		
			;

		bterm:
			bterm and bfactor	{$$ = $1 && $3;}
			| bfactor
			;

		bfactor:
			true		   {$$ = $1;}
			| false		   {$$ = $1;}
			| not bfactor	   {$$ = !$2;}
			| '(' bexpr ')'	   {$$ = $2;}
			;

		%%




		void yyerror(char *s)
		{
			printf("Error occured: %s \n",s);
		}

		int main()
		{
			
			yyparse();
			return 0;	
		}

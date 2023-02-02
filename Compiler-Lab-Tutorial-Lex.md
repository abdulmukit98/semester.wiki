i) Write a LEX program which will take input from the file “input.data” and list the tokens.

```

%option noyywrap
%{
	#include<stdio.h>
	#include<iostream>
	using namespace std;
	
	#include<string>
	#include<vector>
	vector<string> keyword;
	vector<string> ID;
	vector<string> Invalid;
%}

keyword "public"|"final"|"extends"|"class"|"implements"
identifier [a-zA-Z_][a-zA-Z0-9_]*

%%

{keyword} {keyword.push_back(yytext);}
{identifier} {ID.push_back(yytext);}
"," ;
[ \t] ;

. {Invalid.push_back(yytext);}

%%
int main()
{
	FILE *myfile = fopen("E:\\Documents\\Compiler\\Lex and Yac\\Task1.data", "r");
	if(!myfile)
	{
		cout<<"I cant open file";
	}
	else
	{
		yyin = myfile;
		yylex();
		fclose(myfile);
	}
	
	printf("\nkeywords: ");
	for(int i=0; i<keyword.size(); i++)
	{
		cout<< keyword[i] << " ";
	}

	printf("\nIdentifier: ");
	for(int i=0; i<ID.size(); i++)
	{
		cout<< ID[i] << " ";
	}

	printf("\nInvalid input: ");
	for(int i=0; i<Invalid.size(); i++)
	{
		cout<< Invalid[i]<< " ";
	}

	getchar();
	return 0;
}

```
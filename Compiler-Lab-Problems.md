### Problem1
In this assignment, your job is to program a simple lexical analyzer which recognizes the following
keywords (int, float, if, then, else, for, printf, switch, case, return) and integers, floating point numbers <br>

    
    %option noyywrap
    %{
	    #include<stdio.h>
    %}

    keyword "int"|"float"|"if"|"then"|"else"|"for"|"printf"|"switch"|"case"|"return"
    digit [0-9]

    %%

    {keyword}  {printf("Keyword found: %s\n",yytext);}
    {digit}+   {printf("Integer found: %d\n", atoi(yytext));}
    {digit}+"."{digit}+   {printf("Floating point number: %s\n", yytext);}
    .   {printf("Not a valid token: %s\n", yytext)}

    %%
    int main()    
    {
	    yylex();

	    getchar();
	    return 0;
    }



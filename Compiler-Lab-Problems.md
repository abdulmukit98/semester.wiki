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
    .   {printf("Not a valid token: %s\n", yytext);}

    %%
    int main()    
    {
	    yylex();

	    getchar();
	    return 0;
    }


### Problem2
In this assignment, your job is to program a simple lexical analyzer which recognizes all Arithmetic
Operators, Relational Operators, and Logical Operators. <br>

    %option noyywrap
    %{
	    #include<stdio.h>
    %}

    arithmetic "+"|"-"|"*"|"/"|"%"
    relational "<"|">"|"<="|">="|"=="|"!="
    logical "&&"|"||"|"!"|"^"

    %%

    {arithmetic} {printf("Arithmetic: %s\n", yytext);}
    {relational} {printf("Relational: %s\n", yytext);}
    {logical}    {printf("Logical: %s\n", yytext);}
    .  {printf("Not a valid token: %s\n", yytext);}

    %%
    int main()
    {
	    yylex();

	    getchar();
	    return 0;
    }



### Problem3
In this assignment, your job is to program a simple lexical analyzer which recognizes all special
characters and count number of uppercase and lowercase characters. <br>

    %option noyywrap
    %{
	    #include<stdio.h>
	    int countUpper = 0;
	    int countLower = 0;	
    %}

    special "~"|"`"|"@"|"#"|"$"|"("|")"|"_"|"{"|"}"|"["|"]"|";"|":"|"'"|","|"."|"?"
    upper [A-Z]
    lower [a-z]

    %%

    {special} {printf("Special Character: %s\n", yytext);}
    {upper} {countUpper++;}
    {lower} {countLower++;}
    . {printf("not a valid token: %s\n", yytext);}

    %%
    int main()
    {
	    yylex();
	
	    printf("Total UpperCase: %d\n", countUpper);
	    printf("Total LowerCase: %d\n", countLower);

	    getchar();
	    return 0;
    }


### Problem-4
In this assignment, your job is to program a simple lexical analyzer which recognizes decimal and
hexadecimal numbers.   <br>

    %option noyywrap
    %{
	    #include<stdio.h>

    %}

    decimal [0-9]
    hexa   [0-9ABCDEFabcdef]

    %%

    {decimal}+ {printf("Decimal: %s\n", yytext);}
    {hexa}+   {printf("Hexa-Decimal: %s\n", yytext);}
    .   {printf("Not a valid token: %s\n", yytext);}

    %%
    int main()
    {
	    yylex();
	

	    getchar();
	    return 0;
    }



### Problem-5
In this assignment, your job is to program a simple lexical analyzer which recognizes characters, words
and lines. Then print the number of characters, number of lines and the number of words in the input.  <br>

    %option noyywrap
    %{
	    #include<stdio.h>
	    int noCharacter = 0;
	    int noWord = 0;
	    int noLine = 0;
    %}

    character [a-zA-Z]
    word [a-zA-Z]+ 
    line [\n]+



    %%

    {character} {noCharacter++;}	
    {word} {noWord++; noCharacter = noCharacter + yyleng;}
    {line} {noLine++;}

    %%
    int main()
    {
	    yylex();
	
	    printf("Characters: %d\n", noCharacter);
	    printf("Word: %d\n", noWord);
	    printf("Line: %d\n", noLine);	
		
	    getchar();
	    return 0;
    }



### Problem-6
List out all C-like comments (both single line and multiline comments) from a text file.  <br>


    %option noyywrap
    %{
	    #include<stdio.h>

    %}

    line [a-zA-Z0-9 ]+

    multiline [a-zA-Z0-9 \n\t]+


    %%

    "//"{line}"\n"  {printf("Single Line  comment: %s\n", yytext); }

    "/*"{multiline}"*/"   {printf("Block Comment found: %s\n", yytext);}

    .  ;

    %%
    int main()
    {
	
	    // File 
	    FILE *myfile = fopen("E:\\Desktop\\Compiler Lab\\a.file", "r");
	
	    if(!myfile)
	    {
		    printf("I cant locate a file\n");	
	    }

	    else
	    {
		    printf("File Found\n");
		    yyin = myfile;

		    yylex();

		    fclose(myfile);
	    }


	    getchar();
	    return 0;
    }



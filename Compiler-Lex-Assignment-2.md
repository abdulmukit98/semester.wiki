### Problem Description:
In this assignment, your job is to program a simple lexical analyzer that will build a symbol table from
given stream of chars. You will need to read a file named "input.txt" to collect all chars. For simplicity,
input file will be a C program without headers and methods. Then you will identify all the numerical
values, identifiers, keywords, math operators, logical operators and others [distinct]. See the example for
more details. You can assume that, there will be a space after each keywords. But, removal of space will
add bonus point.

### Input:

    int a, b, c;
    float d, e;
    a = b = 5;
    c = 6;
    if ( a > b)
    {
        c = a - b;
        e = d - 2.0;
        for(int f=5; f<=0; f++)
        {
            printf(“%d”,f);
        }
    }
    else
    {
        d = e + 6.0;
        b = a + c;
    }


### Output:

    Keywords: int, float, if, else, for, printf
    Identifiers: a, b, c, d, e, f
    Math Operators: +, -, =, ++
    Logical Operators: >,<=
    Numerical Values: 5, 6, 2.0, 6.0, 5, 0
    Others: , ; ( ) { } % “ “



### Code

    %option noyywrap
    %{
	    #include<stdio.h>
	    #include<iostream>
	    #include<iterator>
	    #include<set>
	    using namespace std;
	
	    set<string>::iterator it;
	    set<string> keyword;
	    set<string> identifier;
	    set<string> numeric;
	    set<string> mop;
	    set<string> lop;
	    set<string> ot;

    %}

    keyword "int"|"float"|"double"|"if"|"then"|"else"|"for"|"do"|"while"|"printf"|"scanf"
    letter_ [a-zA-Z_]
    digit [0-9]

    mathop "+"|"-"|"*"|"/"|"%"|"++"
    logicop ">"|"<"|">="|"<="|"=="|"!="|"&&"|"||"|"!"

    other "("|")"|"{"|"}"|"$"|"@"|";"|"\""|":"|"?"|"."|","

    delim [ \t\n]
    ws {delim}+


    %%
    {ws} ;
    {keyword} {keyword.insert(yytext);}
    {letter_}({letter_}|{digit})* {identifier.insert(yytext);}
    {digit}+ {numeric.insert(yytext);}
    {digit}+"."{digit}+ {numeric.insert(yytext);}
    {mathop}   {mop.insert(yytext);}
    {logicop}  {lop.insert(yytext);}
    {other}    {ot.insert(yytext);}
    . ;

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
	

	    ///////////////////////////////////////////////
	    printf("Keyword: ");
	    for(it = keyword.begin(); it != keyword.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;
	    ////////////////////////////////////////////////
	    printf("Identifier: ");
	    for(it = identifier.begin(); it != identifier.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;
	    ////////////////////////////////////////////////
	    printf("Math Operators: ");
	    for(it = mop.begin(); it != mop.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;
	    /////////////////////////////////////////////////
	    printf("Logical Operators: ");
	    for(it = lop.begin(); it != lop.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;
	    /////////////////////////////////////////////////
	    printf("Numerical Values: ");
	    for(it = numeric.begin(); it != numeric.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;
	    /////////////////////////////////////////////////
	    printf("Others: ");
	    for(it = ot.begin(); it != ot.end(); it++)
	    {
		    cout<<*it<<", ";
	    }
	    cout<<endl;

	    getchar();
	    return 0;
    }
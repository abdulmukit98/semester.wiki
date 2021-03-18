### Structure

     defination
     %%
     transition rules
     %% 
     user subroutine


### file

     printf("Going to input from a.file");
	
	//open a file handel to a particular file
	FILE *myfile = fopen("E:\\Desktop\\Compiler Lab\\a.file", "r");

	//make sure its valid
	if(!myfile)
	{
		printf("I cant locate a file\n");
	}	
	else
	{
		// read from file in stead of default STDIN
		yyin = myfile;

		yylex();

		fclose(myfile);

		printf("finish reading a.file \n");

	}

### definition
  
     digit [0-9]+
     letter_ [a-zA-Z_]
     keyword "if"|"else"|"then"|"main"|"return"|"while"
     relop "<"|">"|"<="|">="|"=="|"!="

### transition rules

     {keyword} {printf("This is a valid keyword: %s\n",yytext);}
     {relop} {printf("Relational operator found: %s\n",yytext);}
     
     {digit}+   {printf("This is an integer number: %d\n", atoi(yytext));}
     {digit}+"."{digit}+   {printf("Floating point number: %s\n",yytext);}

     {letter_}({letter_}|{digit})*   {printf("Valid Identifier: %s, length of lexeme %d\n", yytext, yyleng);}

     //any character except newline except listed above rule
     . {printf("this is not a valid token: %s\n",yytext);}

 
### user subroutine 
  
     int main()
     { 
	     yylex();

	     getchar();
	     return 0;
     }

### functions

     %option noyywrap
     %{
	     #include<stdio.h>
	     void updateSymbolTable();

     %}

     %%

     %%

     int main()
     {
	     yylex();
	

	     getchar();
	     return 0;
     }
     void updateSymbolTable()
     {
	     printf("Updating the symbol table");	
     }
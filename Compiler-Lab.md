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
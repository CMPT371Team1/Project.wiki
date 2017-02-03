### General
Tab size of 4 spaces  
Every statement should end with a semi-colon
    
### Defining variables
All variables should be given a type.  
Use camel case when needed.  
Do not use the "var" keyword (use "let" or "const")  

    const pi: number = 3.14;
    let varName: string = "myVar";
    
### Statements
No line break before the opening brace.  
Line break after the opening brace.  
Line break before the closing brace.  
Line break after the closing brace if that brace terminates a statement, function, class or method.  

    if(conditionalStatement()){
        doSomething();
    } else if(anotherConditionalStatement){
        doSomethingElse();
    } else {
        blah();
    }

### Method Headers
Type all parameters  
Include a return type

    myMethod(param1: string, param2: number): void{
        // this method has a void return type
    }

### Commenting
    /**
     * Example doc comment
     *
     * @param param1 description of param1
     * @param param2 description of param2
     * @return description of what is returned
     */
    myMethod(param1: string, param2: number){
        if(param2 > 10){
            // inline comment
        } else {
            /*
             * inline block comment
             * inline block comment
             */
        }
    }
0. Create a new branch called "binary-semantic-tests". Merge the semantic-analysis branch and master into it.
1. These files will go in test/semantic-errors. Figure out the file name. The name of the file that should semantically error out MUST be named after the error you are checking for. In in ast/binary-expression.js check the `mustHave${insertTypeHere}Operands`.
Note the errorMessage, as that is what the name of the file will be called. 
- For example, there is a file called ```+-must-have-integer-operands.jen```. That was created by figuring out the name through the string interpolation of the error message. 
2. Make the file using the appropriate file name. Message @jtorre39 if we are using an invalid character for filenames that we need to test. 
3. The contents of the file should be something that causes the specified error to throw.


Sidenote: If the name of the file uses a symbol that JavaScript's regexes also use (+ for example) it is necessary to add it to the regex on line 25 of test/test-semantic-analysis. The last .replace basically adds a backslash to the character so it parses fine in JavaScript's regex. Try adding the character there as it has been done for "+" and "^".

Questions can be directed to @jtorre39.
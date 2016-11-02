To be able to run JGolf programs, you need to be able to run Java and shell files.

1. Download `compile.java` and `jgolf.sh`
2. Execute `javac compile.java` to compile `compile.java`
3. Create your JGolf program in the **SAME** directory as the other two files
4. Save the JGolf file as `filename.jgolf` where `filename` is the name of your file
5. In the same directory, execute `sh jgolf.sh filename arg1 arg2 arg3` where `filename` is the name of your JGolf file **WITHOUT** extensions and `arg1`, `arg2`, ... are the command-line arguments to the JGolf program.
6. Program executed!

Example for executing `cat_program.jgolf` program

    $ sh jgolf.sh cat_program arg1 arg2 arg3
    compile.java: Read file cat_program.jgolf
    compile.java: Transpiled JGolf code to Java
    compile.java: Finished writing cat_program.java
    jgolf.sh: Finished converting code to Java
    jgolf.sh: Finished compiling the Java code
    jgolf.sh: There may have been errors above ^
    
    jgolf.sh: Executing JGolf program...
    arg1 arg2 arg3
    jgolf.sh: Execution done


FIRST of all, to execute a JGolf program with command-line arguments, you need to use the general format

    $ sh jgolf.sh filename 

Now you may be wondering, "WHAT is all this clutter?" Well, all of these are debug messages from `jgolf.sh` and `compile.java`. The first 3 lines

    compile.java: Read file cat_program.jgolf
    compile.java: Transpiled JGolf code to Java
    compile.java: Finished writing cat_program.java
 
are from `compile.java`, obviously. The first line tells us that `compile.java` has read `cat_program.jgolf` successfully. The second line tells us that the JGolf code has been transpiled into Java code. The last line of the three tells us that the Java code has been successfully written to `cat_program.java`. To understand the magic behind `compile.java` click [here](https://github.com/kritixilithos/JGolf/wiki/Running-Your-First-Program-%28with-ALL-technical-details%29/_edit#inside-compilejava).

After that, the next lines are from `jgolf.sh`

    jgolf.sh: Finished converting code to Java
    jgolf.sh: Finished compiling the Java code
    jgolf.sh: There may have been errors above ^

The first line is displayed after `compile.java` has finished executing. Then, after executing `javac $FILENAME`, where `$FILENAME` is `cat_program.java`, `jgolf.sh` displays the second line. If there are errors while executing `javac $FILENAME`, they will be shown, but that will **not** stop the program's execution. `jgolf.sh` will continue and execute the Java program. If there are errors and the `javac` command was a fail, then the program will continue and execute the last recorded version of `cat_program.class`. That is why I have included the third line and included a `sleep(1)` after that so that YOU can see if there are errors in your program. And again, if there are errors, disregard the later display messages as they will apply to the last correct version of `cat_program.class`. However, if there were no errors, then you may disregard the third line.

After a newline, we get these three messages.

    jgolf.sh: Executing JGolf program...
    arg1 arg2 arg3
    jgolf.sh: Execution done

Right after the first message, `java $1 "${@:2}"`, in other words, execute `cat_program` with its respective arguments. The `cat_program` prints its arguments to `STDOUT`. So the output is shown in the next line. After the program finished executing, `jgolf.sh` prints its final line and the execution is finally over.

#Inside `compile.java`

To use this language to its limits, you have to understand how it works... inside the compiler, or rather transpiler, I know I have to change the name of the file, don't judge me.

Everything happens inside the `public static void main(String[] args) {}` function. Variable declarations, regex matching, reading and writing files, you name it, it is here (except for the `import` statements, obviously). This is going to get real messy soon.

The first line of code

    String code = ""; //THE JGolf code

initialises the variable that is going to hold the JGolf code.

Then

    String[]statements;//Contains individual statements in the code

initialises the variable (an array) that is going to hold all the statements. A `statement` is basically a piece of code ending with a semi-colon `;`. `System.out.println("STATEMENT");` is a statement.

After that we have

    String filename = "A"; //The default filename if none present in args

which holds the default filename for the JGolf file so that in the case that the filename is not specified when calling `jgolf.sh`, `compile.java` will assume it is `A.jgolf` and can write the transpiled code to `A.java`.

But we need to capture the filename if it is present, so we have

    if(args.length > 0) filename = args[0]; //get filename (without extension)

that captures the filename from the args passed to `compile.java` from `jgolf.sh`, *only* if any args are present.

After all of that, we are going to start the transpilation

    String verbose = 
        "import java.io.*;\n"
        +"import java.lang.*;\n"
        +"import java.util.*;\n\n"
        +"public class "+filename+" {\n"
        +"\tpublic static void main(String[]a) {\n"; //default stuff for java

The String `verbose` contains the imports and the `public class` and `public static void main` for the transpilation (is that even a word?) of the JGolf code. All of this clutter are present here so that they would not need to be in the JGolf file, but instead in their respective Java file, after transpilation.


**MORE INFORMATION COMING SOON!**
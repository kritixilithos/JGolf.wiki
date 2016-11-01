#Running your first program... and second and third, well you get the idea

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
 
are from `compile.java`, obviously. The first line tells us that `compile.java` has read `cat_program.jgolf` successfully. The second line tells us that the JGolf code has been transpiled into Java code. The last line of the three tells us that the Java code has been successfully written to `cat_program.java`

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
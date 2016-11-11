JGolf is basically golfed-down Java. The part of the syntax that is golfed by JGolf is shown here.

###STDOUT
*feature added 2016-10-29*


Here are the functions for outputting to the standard output stream (at least that's how I *think* it's called)

`p(` is substituted with `System.out.print(` and `P(` is substituted with `System.out.println(`

    p("Hello, ");P("World!");
    /*<==>*/
    System.out.print("Hello, ");System.out.println("World!");

> Tip: The last statement of your program does not need to have a semi-colon `;` as it will be added automatically, but for **only** the last statement.

###Command-line arguments
*feature added 2016-10-30*

**NOTE:** Read the `README.md`'s [Command-Line Arguments Usage](https://github.com/kritixilithos/JGolf/blob/master/README.md#command-line-arguments-usage) section to learn how to use command-line args with your JGolf program.

There are 6 pre-initialised variables that are used to hold data for the command line arguments. These may be used as normal variables in JGolf programs.

| Variable | Type | Value | Default Value |
| -------- | ---- | ----- | ------------- |
| `a` | Array | the arguments | |
| `A` | `int` | the length of the arguments | `1` |
| `r` | `int` | Integer value of the first argument | `0` |
| `R` | `double` | Double value of the first argument | `0.0` |
| `g` | `char` | Char value of the first argument's first character | `' '` |
| `G` | `char` Array | Char Array of the first argument | `null` |
| `s` | `String` | String value of the first argument | `""` |
| `S` | `String` | String value of the the arguments put together by a space `" "` | `" "` |


###For-loops
*feature added 2016-11-02*

For loops in JGolf are slightly shorter than in Java. They follow a different structure all together

    f(variable, start, end, increment){

**Note:** there is no whitespace between the final `)` and the `{` and these symbols are compulsory needed.

If `end` is smaller than `start`, then the JGolf for-loop transpiles

    for(int variable = start; variable >= end; variable+=increment){

else

    for(int variable = start; variable <= end; variable+=increment){

where `variable` is the incrementing variable, `start` is the value that you want to initialise `variable` with, `end` is the upper/lower limit (inclusive) and `increment` is the incrementing (or decrementing) variable.

###If-statements
*feature added 2016-11-08*

If-statements are basically the same in Java as in JGolf, except a bit shorter.

 - `if(` becomes `F(`
 - `else if(` becomes `eF`
 - `}else{` becomes `}e{`

Here's an `if-elseif-else` statement in Java:

    //JAVA
    if(1 < 0) {
      //do stuff
    }else if(1 < 1) {
      //do other stuff
    }else{
      //do other other stuff
    }

and here's its equivalent in JGolf:

    //JGolf
    F(1 < 0) {
      //do stuff
    }eF(1 < 1) {
      //do other stuff
    }e{
      //do other other stuff
    }
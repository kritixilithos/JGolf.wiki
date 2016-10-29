Welcome to the JGolf wiki!

Here is a short tutorial where you can learn JGolf, an esoteric programming language based on Java.

Since JGolf is basically golfed-down Java, here are some JGolf commands and their respective Java commands.

`p(` is substituted with `System.out.print(` and `P(` is substituted with `System.out.println(`

    p("Hello, ");P("World!");
    /*<==>*/
    System.out.print("Hello, ");System.out.println("World!");

Note: the `[Pp]` followed by a `|` means that the characters following after it are a part of a String.

    p|string|;P|also a string|
    /*<==>*/
    System.out.print("string");System.out.println("also a string");
STRINGS
In Java, a String is any sequence of characters – letters, digits, spaces, punctuation, and other “special characters”. Here are some examples of Strings defined in Java:

String	Explanation
"Hello, world"	You used this String in the previous section! It has 12 characters. The space between the comma and “w” is also counted as a character. The double quotes are not part of the String, they define where the String starts and where it ends.
"12234"	This is a String, not an integer number because it’s enclosed in double quotes.
"!"	This String is just a single character: an exclamation point.
"><}{_^$#@^"	This is a String with 10 special characters in it.
""	This is a special String: an “empty String” that contains NO characters at all. The two double quotes are right next to each other, without even a space between them.

Escape Sequences
What if you want to create a String that contains a double quote character? Tricky! If you wrote """, Java would be confused. The computer can't tell if """ is an empty String followed by a double quote, or a String consisting of a double quote character. Java includes a way for you to clarify this ambiguity with what is called an “escape sequence”. When Java sees a backslash in a String this tells Java to "escape" or skip the next character's function and simply add it to the String. Here are the escape sequences we’ll use in this course:

escape sequence	Name	Example	String as printed
"	Double quote	"John \"JJ\" Doe"	John "JJ" Doe
\	Backslash	"Use \\, not /"	Use \, not /
\t	Tab	"1\titem"	1    item
\n	New line	"line 1\nline 2"	
line 1

line 2

PRINTLNS
Computers wouldn’t be very useful if they couldn’t communicate with people and one of the simplest ways they do that is to “print out” text for us to read. To produce String based output we use the println statement. We've already used this when we wrote our “Hello, world!” program. This is a type of computer “output”. The place you look on your screen for text output from a Java program is called the “console” – a historical reference to the big desk-like things that the first generation of computers used.

Java prints text out to the console using a System.out.println statement. Here’s the one you used in your HelloWorld program:

System.out.println("Hello, world!");
It’s kind of wordy, but the words do make sense in a way:

System essentially refers to the computer as a whole
out refers to the standard output device: the console
println indicates that you want to “print” as a complete line (ln) of text
Our statement above will print Hello, world! to the console area on your screen. It also advances to the next line on the display, just as if you typed it and then hit the Enter (or Return) key.

You can also use the println statement to produce an empty line.

System.out.println();
PRINTS
Sometimes you may want to use several print statements and have all the output produced on the same line. For this, you can write print instead of println. For example, these statements:

System.out.print("Hello, ");
System.out.print("Joe");
System.out.print("! Hello, ");
System.out.print("Jane");
System.out.println("!");
…would print out:

Hello, Joe! Hello, Jane!
… and advance to a new line only after the last exclamation point. That is because you can see that the first 4 calls leave off the "ln" at the end of print. These are simply "prints" instead of "print lines" and do not add the carriage return or "Enter" at the end of a line of output.

Finally, you can also print multiple lines with a single println statement by using the new line escape sequence from above:

System.out.println("line 1\nline 2\nline3");
… prints out these three lines:

line 1
line 2
line 3
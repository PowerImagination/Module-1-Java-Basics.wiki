Comments are notes written in the source code by the programmer to describe or clarify the code. They are ignored by the Java compiler so they are intended only as messages to the humans that will read the code files.

LearningComments.java

/*
    multi line comments are placed between the slash and asterisk markers
 */
public class LearningComments {
    public static void main(String[] args) {
        // single line comments are placed after double forward slashes
        System.out.println("Hello World");
    }
}
It is recommended that you add comments...

at the top of any Java class to describe its overall function
at the top of a "method" or a small subsection of code to help explain its contribution to the overall solution
to explain what is happening when you have particularly complicated bits of code
to isolate lines of code when looking for issues without having to delete code
There are two different ways to add comments

Single line comments

// comment text, on one line
Multi line comments

/* comment text
You can have as many lines as you like
Between these two indicators */
KNOWLEDGE CHECK
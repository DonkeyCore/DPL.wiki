***This page is not finished yet!***

## Introduction
So, you want to get started with DPL? Awesome, because this language is very easy to use.

DPL is a language designed in Java (compiled with Java 8), packed in a JAR file. So as such, you will need Java to be able to use DPL.

## Back to the Basics

Let's say you want to print something on the screen. By using DPL, this is super easy. Simply use this statement:

    print "Hello, World!"

This will print out `Hello, World!` in console. If you're new to programming, you may be confused about the double quotes around the message. This is to denote a *string*, or basically a bunch of characters. In DPL, they are optional, and will be shown in this tutorial.

## Cool! How do I run this?

1) To run a DPL scripting file, you need to open `Terminal` for Unix systems or `Command Prompt` for Windows.

2) Use `cd` to navigate to the folder containing your DPL.jar.

3) Type `java -jar DPL.jar` to run DPL. An interface should appear.

4) Click `Add` to add a script, and type the full file This is


f name path to your script. For example, 
`~/Desktop/script.dpl` or `C:\Users\Bob\Desktop\script.dpl`. 

5) Make sure you select your script and proceed to hit the `Run` button to activate it.

Back in Terminal/CMD, you should see `Hello, World!` in console. Good job, you successfully created and ran your first DPL program!

## Moving On

Now, excited that you did something, you try to see if you can have multiple `print` statements. You type in this code:

    print "Hello, World!"
    print "How are you?"
    print "I am doing well, thank you very much."

But you get this result in console: `Hello, World!How are you?I am doing well, thank you very much.` This is because the `print` statement does not automatically go to new lines. You have 2 options here. You can either use the escape code for a new line, `\n`, or you can substitute your `print` statements for `println` statements. `println` statements automatically add newline characters at the end of your message. By substituting all your `print` statements for `println` statements, you get this result:

    Hello, World!
    How are you?
    I am doing well, thank you very much.
    

## Variables

Variables are easy to use in DPL. Modeled after C/Java variable declarations, you declare a variable like this:

    type name = value

There are three types of variables in DPL, `string`, `integer`, and `double`. A string would be similar to what we have been covering with our `print` and `println` statements, an integer can be any *non-decimal* value from -2^31 to 2^31-1, and a double can be any *non-decimal or decimal* value. Let's make an example. We take 2 numbers, and add them together. First, we must make 2 variables:

    integer a = 21
    integer b = 42

Next, we can use the `+` operator to do addition. We can make another variable with the combined value.

    integer c = `a` + `b`

Now `c` has the value `63`. You might be curious to what the \` (grave) symbols are for. This is used to tell DPL that you want to substitute that for the variable with that name. Without it, `c` would hold the *string* value `a + b`, which would throw an error. As you would think, you are able to print this variable on the screen, using the same method we used earlier using the \` symbols:

    print "`a` + `b` = `c`"

## User Input

Any programming language wouldn't be complete without user input! The way we do this in DPL is with a statement called `@input`. Here is how we can set it up:

    println "Hello! My name is WelcomeBot, how are you today?"
    string response = @input
    print "You said you are `response`. I am also `response`!"

The bot will ask you how you are feeling today, and will tell you how you felt and say that it feels the same way.

## Conditionals

With your WelcomeBot script, you realize if you input `bad`, your robot will also say it feels bad. You don't want this to happen because you want your robot to be happy! To do this, you use the `if` statement, which can compare things and if it is true, run a block of code. Let's see this in action:

    println "Hello! My name is WelcomeBot, how are you today?"
    string response = @input
    if(`response` == "upset") {
        print "Aww :( That's unfortunate, I am feeling happy though!"
        stop 0
    }
    print "You said you are `response`. I am also `response`!"

This will check to see if the user feels upset, and if so, it will print a different phrase. Instead of continuing with the script, it will reach the `stop` keyword, which will literally stop the script right there, with an error code of `0`. An error code of 0 means the program ran successfully, and is implied at the end of your script even if you don't put `stop 0` at the end.

Conditionals can also be used with numbers. Look at the following example:

    integer x = 30
    integer y = 15
    integer z = x / y
    if(z != 2) {
        print "Math is broken!"
        stop 1
    }
    print "The universe is safe"

Will print out `The universe is safe` because `30` divided by `15` is indeed `2`, so the if statement is false. Had the answer not been `2`, the program would have printed out `Math is broken!` and stop the program with an exit code of `1`, which means the program did not exit successfully.
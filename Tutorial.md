***This page is not finished yet!***

## Introduction
So, you want to get started with DPL? Awesome, because this language is very easy to use.

DPL is a language designed in Java (compiled with Java 8), packed in a JAR file. So as such, you will need Java to be able to use DPL.

## Back to the Basics

Let's say you want to print something on the screen. By using DPL, this is super easy. Simply use this statement:

`print "Hello, World!"`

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
    

Awesome!

# Step 7 - Redirecting Input to a Python Program

In the final step of Lab 5 we are going to introduce a completely new way to have Python process text files line by line.

It will truly make a Python program act and operate like a Linux command-line command.

## Make Python Act Like an "Executable"

In Steps 6 and 7 you explored how to modify a Python program so that it could be run in a manner similar to a compiled executable.

Instead of this:

```
python3 user-processing.py
```

You did this;

```
./user-processing.py
```

## Let the User Decide

The file to be processed by the user-processing.py file is "hardcoded" in the file itself.  What if we wanted to be able to process other line-by-line files?

On your Virtual Machine (we're doing everything here on the Ubuntu Virtual Machine) make a copy of the user-processing.py file and name it user-processing-input.py

Update the code so that the user can specify which file.

Use the Python "input" statement to create a prompt asking the user to input which file to process.

Implement the prompt with the following text:

**Please enter the file to process: **

## LAB 5 - STEP 8 - SUBMISSION ITEM #11

TWO Screenshots:  one of your code listing and one of the program working

## Another Way

While the above process works to allow Python to process other files, there is another way.  One that make the Python work more like other Linux commands.

Please review the code in this file:

user-processing2.py

Now run this code by doing this:

```
./user-processing2.py < user-list.txt
```

## LAB 5 - STEP 8 - SUBMISSION ITEM #12

Screenshot showing you ran the program and it worked.

Write a paragraph in which you explain how the above program works.

Research the following:

What is the does the "<" do in Linux.

What is the purpose of the "import sys" import in the program.

How do those two things work together to allow us to "pass" the file to the Python program rather than hard coding it or asking the user to input it.
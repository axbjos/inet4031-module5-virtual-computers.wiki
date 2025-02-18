## Step 5 - Write a BASH Shell Script

The BASH shell is more than just a command line environment.  The BASH shell can be used in a manner similar to a programming language.  The BASH can create variables, print text to the command line, create arrays, has looping structures and more.

When creating a program using the BASH environment, these programs are commonly called “scripts” and the act of writing such programs is “scripting.”

## Create the script file using your preferred text editor:
Make sure you are still in the lab5_code directory on the VM. Then:

```
vi hello.sh
```

OR

```
nano hello.sh
``` 

Linux does not require the use of file extensions like .sh.  We use .sh here for our benefit.  So we know this file is a "shell script."  

Programs implemented in an extremely high-level language like Python and BASH - especially when used to do stuff on the command line are often called "scripts."

Enter these lines into the hello.sh file:

```
#!/bin/bash

a=2
b=2
c=$((a + b))

echo "Bash says: Hello, World!"
echo "$a + $b = $c"
``` 

The script above is really just a series of BASH shell commands that could be typed in independently on the command line (try it).

By being put into a file, these commands can be made to run like a program.  Each command interpreted by BASH one-by-one automatically.

The “#” at the start of the first line of the script is NOT A COMMENT. 

***The   #!    has specific meaning here."

The #! will be used to instruct the BASH shell to treat the file like an **executable program.**  

/bin/bash is the “interpreter” the shell will use to execute each line of the script.

## Make the script executable by changing its file permissions.  

We've talked a little bit about file permissions in prior modules.  Since the BASH script is just a text file it won't be executable by default.  Let's change the "mode" of these file using the chmod command.

Again, what we are trying to do here is take a text file containing interpreted source code and make it "executable" in a manner similar to a compile program executable like C.

Use the "chmod" command.

```
chmod a+x hello.sh
```

The above command “chmod” changes the "mode" of the file.  We are are (a)dding E(x)ecutable permissions.  “x” means make the file “executable.”  

## Run the script:

$ ./hello.sh
Bash says: Hello, World!
2 + 2 = 4

## LAB 5 - STEP 5 - SUBMISSION #8

TWO Screenshots: 

Add screenshot of the BASH code working successfully and a screenshot of the code listing in an open editor.
# Step 5 - Write Some C Code

In this step you will create and run three "Hello World" programs:

- C
- Python
- BASH Shell

You will use a Command Line Editor to create the source code files.  In Lab 4 you used the "nano" editor.  You may continue to do that in this lab or explore using the "vi" editory.

Example VI editor guide: [TutorialsPoint VI GuideLinks to an external site.](https://www.tutorialspoint.com/unix/unix-vi-editor.htm)
Example Nano editor guide: [TutorialsPoint Nano GuideLinks to an external site.](https://www.tutorialspoint.com/how-to-use-nano-text-editor)

Feel free to try both editors.  VI's learning curve is steep, but once you know it, it is more efficient than Nano.  The less adventurous should stick with **Nano** for right now.

## Open up an Editor

```
vi hello.c
```

OR

```
$ nano hello.c
```

Enter these lines into the file (type them in, do not copy/paste):

```
#include <stdio.h>

int main() { 

  int a = 2;
  int b = 2;
  int c = a + b;

  printf("C says: Hello, World!\n");
  printf("%d + %d = %d\n",a,b,c);

  return 0;

}
``` 

## LAB 5 - STEP 4 - SUBMISSION ITEM #5

Add a screenshot that shows your open editor (vi or nano) and that shows a listing of the code above.

 
## Compile the C Code

Compile the source file into a binary executable:

```
gcc hello.c -o hello
```

You probably get an error.  The C compiler isn’t installed by default on a server - no different than it isn't installed on your laptop.

Fix this situation by doing the following. Your server is a command line only system so everything will be done via the command line.

Here is our first opportunity to use the Ubuntu “apt” package manager tools to install software from the online Ubuntu software repo’s.  Software packages are literally being downloaded from Ubuntu’s online repositories to the server using the apt-get install command.

Remember using the npm and pip package managers for NodeJS and Python back in Lab 2?  Same concept here.  Only APT is the package manager for the Ubuntu Operating System itself.

- First run a package repository "update" on the server so it has the most up to date information about available software.
- Then install the "gcc" (GNU C Compile) compiler.

```
sudo apt-get update
sudo apt-get install gcc
```

gcc will be downloaded from the Ubuntu package library from the Internet and installed. Doing an “update” ensures the system has the latest software dependencies updated.  Update doesn’t do anything to the server except for checking to see if packages have updates available.

**OPTIONAL**

For a more “complete” installation of development tools the following can be done (optional)

```
sudo apt-get install build-essential     
```

Compile the code:

With gcc installed, try the gcc command again.

```
gcc hello.c -o hello
```

The code should compile without error unless you did something wrong. 

Now run the program:

```
./hello
```

Did it work? Do you know what the significance of the ./ is?  Try typing in "hello" by itself.  Does it run?

## LAB 5 - STEP 4 - SUBMISSION ITEM #6 

Research why ./ is necessary to run the compiled executable. Add your answer to your document.
 
Also research what a computers “PATH” is.  Add this answer to your document as well.

Run the following command:

```
echo $PATH
```

Explain what you see after running the "echo $PATH" command.

 
## LAB 5 - STEP 4 - SUBMISSION ITEM #7

Add a screenshot of the code working successfully.
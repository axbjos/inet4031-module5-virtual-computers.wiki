# Step 2 - Using Linux

Once logged into the VM via SSH, familiarize/refamiliarize yourself with some basic command line operating principles.

Again all steps below are done on the Ubuntu Virtual Machine.  You should be accessing the VM via SSH on your laptop's command line terminal. 

Please watch Module 5 videos if you are unsure.

## Use Command Line Shortcuts

Here are some common command line short-cuts.  

NOTE: CTL+KEY means the Control key plus the other KEY, simultaneously. CTL-C for example.  This means, press and hold the control key (if your computer has two - pick one) and then press c. 

Try each of these:

- UP/DOWN cycles through previously entered commands.
- LEFT/RIGHT moves the cursor on the command line.
- CTL+a moves the cursor to the beginning of the command line.
- CTL+e moves the cursor to the end of the command line.
- CTL+k deletes everything on the command line after the cursor.
- CTL+r, then start typing => searches previously entered commands.
- TAB auto-completes file and directory names on the command line.

## LAB 4 - STEP 2 - SUBMISSION ITEM #2

Using your computer's screen recording software.  Mac and Windows have built-in screen recorders or use a screen recorder of your choice (the Instructor uses OBS).

Record yourself using each of the above command line navigation short-cuts.

Start the video by introducing what you are doing: "Hello my name is <insert name here>.  This is for Lab 5 Step 2"

Then announce which shortcut you are demonstrating: "Here is using UP/DOWN to cycle through commands"

Upload the video to Google Drive or some other video hosting service.  

Put a URL Link to your video in your submission document. MAKE SURE you edit permissions so the Instructor can view the video.

## Simple Command Line Navigation:

As we discussed in prior modules, when using a **GUI**, the term “Folder” is often used to describe the hierarchical structure of where files are stored.

We can access these same folders using the command line as well, using command line navigation commands.   On the command line however, the term “Folder” is not used.  Instead the term “Directory” is used.   Folder (GUI) = Directory (Command Line)

Folders can have folders (sub-folders) and thus Directories can have directories (sub-directories) BELOW: "dir" == "directory" and "sub-dir" == "sub-directory"

**Command Line Navigation**

Command                                 Purpose

pwd	                                displays the absolute path of the current directory
ls	                                lists the files and directories in the current directory
ls <directory name>	                lists the items in the sub-dir of the current directory
cd <directory name>	                changes to a sub-directory of the current directory
cd <directory name>/<directory name>	changes to a sub-directory of a sub-directory of the current directory
cd ..	                                changes to the parent directory of the current directory
cd -	                                changes to the previous directory
cd	                                cd all by itself changes to the user's home directory

Create a directory structure in your home directory to use to practice the above commands.

For example, lets assume a user "jaxberg".  Their home directory should be:

/home/jaxberg

Verify you are in your home directory by using the "pwd" command above.  Example:

```
jaxberg@ub24test1:~$ pwd
/home/jaxberg
jaxberg@ub24test1:~$ 
```
Remember you are likely NOT user "jaxberg" on your Ubuntu Virtual Machine. 

Now create a new sub-directory and then type in ls:

```
jaxberg@ub24test1:~$ mkdir newdir1
jaxberg@ub24test1:~$ ls
newdir1
jaxberg@ub24test1:~$
```

Use "cd" to change into the new directory:

```
jaxberg@ub24test1:~$ cd newdir1
jaxberg@ub24test1:~/newdir1$ ls
jaxberg@ub24test1:~/newdir1$
```

And create another directory inside the newdir1 directory:

```
jaxberg@ub24test1:~/newdir1$ mkdir newdir2
jaxberg@ub24test1:~/newdir1$ ls
newdir2
jaxberg@ub24test1:~/newdir1$
```
Now go back to you home directory "level" by typing in:

```
cd
```

"cd" without any argument will take you to your home directory.

Using this directory structure practice each of the commands in the Command Line Navigation Table above.

Clearly demonstrate what the command does.

## LAB 5 - STEP 2 - SUBMISSION ITEM #3

In your terminal copy all of the output from all of the commands you ran and past them NEATLY into your submission document. 






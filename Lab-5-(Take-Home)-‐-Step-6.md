## Step 6 - Write Some Python Code

Similar to Steps 4 and 5 we write some more code.  This time in Python.

Python is a very popular scripting/programming language, not only for system administration, but also just about any area of computing. 

Python is an interpreted programming language. It is not compiled like C.  A Python file, like a BASH script, is just a text file. The text in the text file are commands that need to be ran by an **interpreter**.

For those wit prior Python programming experience you probably ran your code by passing the text file to the Python interpreter.  Your Python file name is an "argument" to the python interpreter program. (If you used Python on a Mac you typed in "python3")

```
python myprogram.py
```

Most Linux systems differentiate between the Python 2 and Python 3 interpreters.  To run a Python program with the Python 3 interpreter on Ubuntu one would do the following:

```
python3 myprogram.py
```

Python is meant to be easy to learn as well as easy to read/understand. Most Linux distributions come with Python 3 installed by default, even in minimal installs, because it is used by many base OS utilities.  

## Create the Python source code file using your preferred text editor:

Make sure you are still in your code directory lab5_code.

```
vi hello.py
```

OR

```
nano hello.py
```

Enter these lines into the file (don’t copy and paste):

```
#!/usr/bin/python3

a = 2
b = 2
c = a + b

print("Python says: Hello, World!")
print("%s + %s = %s" % (a,b,c))

``` 

Try running the Python program the way one normally would.

```
python3 hello.py
```

The program should've ran successfully.

Remember that on a Linux system both Python 2 and Python 3 could be installed. Python 2 and 3 are not 100% compatible.  The Python 2 interpreter is run using the command “python” and Python 3 by “python3”. Make sure you are using "python3"

**However**

Notice the first line in the file. We saw something similar in the BASH Script.

#!/usr/bin/python3

Similar to what we did with the BASH Script, we want to make the Python file "work" in a fashion similar to running any other program or command on the system.

We don't want to type in "python3 hello.py" all the time.  

Shouldn't there be a way in which to indicate to the Operating System, in our Python code, which interpreter to use automatically when running the program?

Yes there is!  That is what the #!/usr/bin/python3 does.

Ubuntu will look inside the file and automatically run the code through the python3 interpreter.  We use the "full path" of where python3 is installed on the system.

By doing the above we can treat an interpreted Python program like an executable program.  We can run the program without needing to specify which interpreter to use, because the interpreter to use is specified in the source file.

So…

Similar to the BASH script, make the script executable by changing it's file permissions:

```
chmod a+x hello.py
```

Now run the script in the “Unix Way”:

```
./hello.py
Python says: Hello, World!
2 + 2 = 4
```

## LAB 5 - STEP 6 - SUBMISSION ITEM #9

Add screenshot of the Python code working successfully and a screenshot of the code list in an open editor.
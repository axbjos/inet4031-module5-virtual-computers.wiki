## Step 7 - Modify the Python Code from Lab 1

In this Step we are going to modify Python code similar to that in Lab 1.

Navigate to your home directory ("cd")

Clone the repository associated with this Wiki:

```
git clone https://github.com/axbjos/inet4031-module5-virtual-computers.git
```

Inside this repo are three files:

**user-list.txt**

Contains a list of users we need to add to the system.

**user-processing.py**

Similar to the program in Lab 1 - No Errors in this one though!  It has also been simplified to distill it down to it's essence.  The Try/Catch was removed and the user prompt was removed.  The program now just reads the text file and prints out each line.

**user-processing.py**

Does the same thing as user-processing.py, just in a VERY different way.


## Run the user-processing.py command

Verify that user-processing.py works by running it how you have done it before:

```
python3 user-processing.py
```

Again it should work without any issues

## LAB 5 - STEP 7 - SUBMISSION ITEM #10

Modify this program so it can run similar to the Python code in Step 6.

You will need to add the "directive" to specify the interpreter to use.

You will need to change the permissions of the file.

Take a screenshot that shows you running it like this:

```
./user-processing.py
```

The expected output should be:

```
dwash1:abc123:Washington:Denzel:administrators

brpit2:abc123:Pitt:Brad:users

tcook1:abc123:Tim:Cook:managers

byonce:abc123:Knowles-Carter:Beyonce:administrators,queens
```



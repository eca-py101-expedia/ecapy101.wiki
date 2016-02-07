## :wolf: Step 5: Can manipulate text input based on parameters.

###### Determine a use case for text manipulation.
> One of the first really helpful features of programming is the ability to manipulate otherwise unmanageable amounts of text. Already with the help of word processors, text editors, email clients, and ultimately browsers and most of the internet infrastructure we interact with text parsing. You are most likely comfortable with the find/replace pattern available in most editors. Wouldn't it be nice to find and replace text in several files? Even if this does not entirely intrigue you it will allow us to practice our basic tools and introduce a new tool! **File I/O.**

> Before laying out a new script you need to learn the basics of **reading** and **writing to a file.

###### Layout the script.
* Navigate to the system variables editor.
    1. start menu
    2. right-click **my computer**
    3. *properties*
    4. *advanced system properties*
    5. *Environment Variables*
* Add the directory to the path for the local user.
    1. Create a new user variable 'SCRIPTS_HOME' value: C:\<path>\<to>\<yourclass>\scripts (<--- **paste**)
    2. Append to the users %PATH% variable: *%PYTHON27_HOME%;%PYTHON27_HOME%\Scripts***;%SCRIPTS_HOME%**

###### Implement the steps.
* Create a new module.
    1. Back to the new `scripts` directory in your class folder.
    2. Make a `hello_world.py` and implement it.
    3. Navigate to the `scripts` directory from terminal and test the `hello_world.py`
* Test run it.
    1. [readthedocs](https://docs.python.org/2/faq/windows.html) about running python scripts on windows.
    2. Navigate to C:\

       `cd \`
    3. `hello_world.py`

***
[[ Prev | week04_topic05 ]] | [[ Next | week04_topic07 ]]

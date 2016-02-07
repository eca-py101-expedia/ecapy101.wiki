## :wolf: Step 3: Runs from anywhere in the cmd prompt

###### Add a directory to the path that my scripts can be saved.
* Create a scripts directory.
    1. Navigate to your class directory.
    2. Create a new folder `scripts`.
    3. Copy the full path from the address bar.

###### Need to edit the system variables to include the new directory.
* Navigate to the system variables editor.
    1. start menu
    2. right-click **my computer**
    3. *properties*
    4. *advanced system properties*
    5. *Environment Variables*
* Add the directory to the path for the local user.
    1. Create a new user variable 'SCRIPTS_HOME' value: C:\<path>\<to>\<yourclass>\scripts (<--- **paste**)
    2. Append to the users %PATH% variable: *%PYTHON27_HOME%;%PYTHON27_HOME%\Scripts***;%SCRIPTS_HOME%**

###### Add a python module to the directory with a hello world in it.
    1. Back to the new `scripts` directory in your class folder.
    2. Make a `hello_world.py` and implement it.
    3. Navigate to the `scripts` directory from terminal and test the `hello_world.py`
    4. [readthedocs](https://docs.python.org/2/faq/windows.html) about running python scripts on windows.
    5. Navigate to C:\

    ```cmd
    cd \
    ```

###### Lets create a python program that...
* Runs from anywhere in the cmd prompt.
    * Add a directory to the path that my scripts can be saved.
    * Need to edit the system variables to include the new directory.
    * Add a python module to the directory with a hello world in it.
    * Test run the new setup.
* Has a shortcut on the desktop.
    * Need to create a new shortcut.
    * Link the shortcut to the new script.
    * Test run the shortcut.
* Can manipulate text input based on parameters.
    * Determine a use case for text manipulation.
    * Layout the script.
    * Implement the steps.
* While exist in computer:
    * Try it out!
    * Make enhancements.
    * Try it out!
    * ...

***
[[ Prev | week04_topic03 ]] | [[ Next | week04_topic05 ]]

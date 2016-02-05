# Week 1 - Lecture

### MAC - install specific steps
* Python should be good to go.

### WINDOWS - install specific steps
1. [Windows MSI Installer (2.7.10)](https://www.python.org/downloads/release/python-2710/) - Python 2.7
    * Need to check the install for all users box.
    * Use 64 bit if you have it.
    * If you use the 32 bit follow the instructions for getting pip on MAC.
3. Set the environment variable
    1. win key -> <search 'thispc'> right click -> properties -> advanced system settings -> Environment Variables
    2. Create a new user variable 'PYTHON27_HOME' value: C:\Python27
    3. Create a new user variable 'PATH' value: %PYTHON27_HOME%;%PYTHON27_HOME%\Scripts
    4. win key -> cmd -> python -V

> Note: For both 64bit installs and 32bit installs there is a way to include ‘add python to the system path’ in the install steps. For the 64bit install it is a check box. In the older 32bit installer when you are on the screen that allows you to select packages and what not, scroll down to the bottom of the list. In there you’ll see ‘add to system path’ and it is x’ed out. Add it!

***

[[ Home | week01 ]]

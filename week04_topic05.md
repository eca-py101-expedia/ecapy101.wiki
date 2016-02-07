## :wolf: Step 4: Has a shortcut on the desktop.

###### Need to create a new shortcut.
* Create a new shortcut.
    1. Right-click the desktop.
    2. *New*
    3. *Shortcut*
    4. *Type the location of the item:* -> `hello_world.py`
    5. *Type a name for this shortcut:* -> `hello_world`

###### Link the shortcut to the new script.
* Open the shortcut properties.
    1. right-click the shortcut.
    2. *properties*
    3. In the *Shortcut* tab.
    4. In the *Target:* append a string -> --test_string
    
        `C:\Users\<you>\classes\scripts\hello_world.py --test_string`

###### Test run the shortcut.
* Running it.
    1. double-click the shortcut.
    2. What happened?
    3. A script closes the session once it exits.
    4. The trick is to wait for the user to decide to exit.
    5. Add a wait for user wrapper to the hello world and the system arguments.

```python
import time, sys

if __name__ == '__main__':
    print "Hello World!\n", sys.argv
    raw_input("Press enter to quit...")
```

* Try it again.


***
[[ Prev | week04_topic04 ]] | [[ Next | week04_topic06 ]]

## :ram: File I/O

###### Reading from a file in python.
* Python is designed to work closely with the operating system and files.
    1. Navigate to your class directory in a windowed explorer.
    2. Right click -> new text file -> example_read.txt
    3. Open the `example_read.txt` and save 5 short sentences in it.
    4. Now navigate to the class directory in a terminal.
    5. Start a python interactive shell with `python`

* There are no imports necessary to read a file in python.
* It has two defaults when reading text from a file.
* Reading the whole file as a stream.

```python
with open('example_read.txt', 'r') as the_file:
    print the_file.read()
```

* Or as a list of lines.

```python
with open('example_read.txt', 'r') as the_file:
   print the_file.readlines()
```

* Try both now and note the difference between the two.


###### Writing to a file in python.
* Writing to a file is very similar to reading.
* The `'w'` flag needs to specified for write permissions.
* If the files doesn't exist it will create it.

```python
lines_to_write = '''
This is a sample sentence.
It is used for reading from a fil in python.
A couple of sentences will do.
See spot run.
'''
with open('example_write.txt', 'w') as the_file:
    the_file.write(lines_to_write)
```

* You can also write a list of lines as well.

```python
lines = []
lines.append('See spot run')
lines.append('Run spot run')
lines.append('See spot jump')
lines.append('You get the picture')
print lines

with open('example_write.txt', 'w') as the_file:
    the_file.writelines(lines)
```

###### Appending to a file.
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
[[ Prev | week05_topic01 ]] | [[ Next | week05_topic03 ]]
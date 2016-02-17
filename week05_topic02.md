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

* Try fixing the output to be prettier for the `writelines` example.

###### Appending to a file.
* What about telling the rest of the spot story?
* Appending to a file is easy by switching the `'w'` to an append flag `'a'`.

```python
lines_to_write = '''
See spot foam from the mouth.
Run from spot run!
See spot bite.
Cry cry die.
'''
with open('example_write.txt', 'a') as the_file:
    the_file.write(lines_to_write)
```

* This is File I/O 101.
* Its basic and there is way more to know but, it will suffice for now.

***
[[ Prev | week05_topic01 ]] | [[ Next | week05_topic03 ]]
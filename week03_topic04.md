### about_none

* `None` is a difficult topic. 
* In other languages it is often called `null`.
* Nonetheless it is important to understand how to handle *empty* or non-existent.
* These exercises will walk you through it.

* On this step, do as the comment recommends.

```python
test_what_exception_do_you_get_when_calling_nonexistent_methods
```

```python
""".
What is the Exception that is thrown when you call a method that does
not exist?

Hint: launch python command console and try the code in the 
block below.

Don't worry about what 'try' and 'except' do, we'll talk about
this later
"""
try:
    None.some_method_none_does_not_know_about()
except Exception as ex:
    print ex
```

* Starting on this koan

```python
test_use_single_quotes_to_create_string_with_double_quotes
```

* The objective is to type out the string to see in action how string escaping works.
* So type it!
* *Don't* cheat on the typing with cp/paste. :smile: 

* For this one

```python
test_use_backslash_at_the_end_of_a_line_to_continue_onto_the_next_line
```

* Start an interactive python interpretive shell.
* Create the string variable.
* Run the len method on it to see what happens.

```bash
python
```

* Guess how many characters there are, then run it.

```python
string = "abc\n\
def"
len(string)
```

* If you calculated correctly, pat yourself on the back.
* If not, lets break it down.
    * 3 for "abc"
    * 1 for "\n"
    * 3 for "def"
    * 0 for "\"



[[ Prev | week03_topic03 ]] | [[ Next | week03_topic05 ]]
### :vertical_traffic_light: about_control_statements  
 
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

* At least None is short.

[[ Prev | week03_topic04 ]] | [[ Next | week03_topic06 ]]
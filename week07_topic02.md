## :ram: Step 7: Using python to slice and dice text
> The objective for this text manipulation is to produce a csv that can be imported by another email program.

###### A header row.
* The schema of the file in this case is straight forward.

`First name | Last name | email`

* To achieve this part just write the first row as a header.
* Take a stab at using File I/O to create a file and write a header row.
* You should use the `'w'` flag to create a file if it does not exist.

###### Single entry per line.
* In this step the long string needs to be split into individual lines.
* If you are thinking in terms of functions what is the input and what is the output?

```python
def convert_string_of_emails_to_list_of_emails(outlook_dl_string):
    """
    Converts incoming string of emails into a list by splitting semi-colons into new lines.
    """
    
    return list_of_name_mail_combinations
```

###### Split on firstname / lastname.

| First Name    | Last name     | Email                 |
| ------------- | ------------- |-----------------------|
| Fistname      | Lastname      | fastname@expedia.com  |
| Fistname2     | Lastname2     | fastname2@expedia.com |

* We are missing...
   1. A header row.
   2. Single entry per line.
   3. Split on firstname / lastname.
   4. Extract email from <>.

###### Extract email from <>.

***
[[ Prev | week06_topic02 ]] | [[ Next | week06_topic03 ]]
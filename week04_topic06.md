## :wolf: Step 5: Can manipulate text input based on parameters.

###### Determine a use case for text manipulation.
> One of the first really helpful features of programming is the ability to manipulate otherwise unmanageable amounts of text. Already with the help of word processors, text editors, email clients, and ultimately browsers and most of the internet infrastructure we interact with text parsing. You are most likely comfortable with the find/replace pattern available in most editors. Wouldn't it be nice to find and replace text in several files? Even if this does not entirely intrigue you it will allow us to practice our basic tools and introduce a new tool! **File I/O.**

> Before laying out a new script you need to learn the basics of **reading** and **writing to a file.

###### Parsing expedia DL email lists.
* Navigate to your class directory in cmd prompt / terminal.
    1. start
    2. cmd
    3. `cd c:\<path>\<to>\<your>\class`
* Copy the email objects from outlook.
    1. Start outlook.
    2. Create a new email.
    3. Put `ECA Instructors` in the **To:** field.
    4. Roll over the DL.
    5. Carefully single click the double down arrows. This expands the DL to all its emails.
    6. Select all the new email objects and copy.
* Create a new file in the class dir.
    8. Paste all the emails as text.
    9. It should be in the form `Fistname Lastname <fastname@expedia.com>; Firstname2 Lastname2 <fastname2@expedia.com>`

###### Transforming the emails to tabular form.

| First Name    | Last name     | Email                 |
| ------------- | ------------- |-----------------------|
| Fistname      | Lastname      | fastname@expedia.com  |
| Fistname2     | Lastname2     | fastname2@expedia.com |

* We are missing...
   1. A header row.
   2. Single entry per line.
   3. Split on firstname / lastname.
   4. Extract email from <>.

***
[[ Prev | week04_topic05 ]] | [[ Next | week04_topic07 ]]

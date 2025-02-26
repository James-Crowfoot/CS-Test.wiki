# Format of questions
This is the format of the questions in the questions.txt file and how they work.
***
## How does it work
Example:
2,What are 2 storage devices,HDD,SSD,CD,FLASH DRIVE,34070

2 --> **How many answers need to be given**, must be less than or equal to the number of answers you provide.

What are 2 storage devices --> this is the **question** which will be printed out.

,HDD,SSD,CD,FLASH DRIVE, --> these are the possible **answers** that it will accept. This must be in all uppercase otherwise it will not be able to mark the user's inputs.

34070 --> it requires an extra value at the end and this was just the value that I picked. You can replace this with something else, but there must always be a **placeholder** value at the end.

## CRITICAL CHANGES
Each of these sections must be separated with a comma, and you may not use a comma for any purpose other than for separating the sections.

Each of these questions that you add must be one line only. 

Once Adding new questions, you must update the number at the top of the page to how many questions there are.
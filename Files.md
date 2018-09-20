# How to use files
String Manipulator lets you load contents of files, change it and save afterwards.

Here you can learn how to do so.

# Loading a file
First you will need to create a file outside of this program and write some text in it.

**Next type this:**

**showfile(string)** - where string is filename of your file

Example: **showfile(file.txt)** -> shows you contents of file 'file.txt'
# Using files
You can use contents of files in commands:

**multiplychar(file.txt,10)-fin** -> multiplies contents of file 'file.txt' by 10

Let's analyze this command:
* **multiplychar** - your standard command

* **(file.txt** - filename instead of usual text, it can be only the first argument

* **,10)** - times 10

* **-fin** - it is one of the flags you can use on commands

You can learn more about them below.

### Don't forget to erase any spaces in your commands!

# Flags
There are multiple flags available in String Manipulator:

* **-fin** - loads a file and uses its contents

* **-fout"file.txt"** - prints results of a command to file 'file.txt'(not yet available)

* **-finout"file.txt"** - loads a file, uses its contents and then prints results to file 'file.txt'(not yet available)

# Saving to file
If you want to save your string to file you currently have two options:

* **'-fout"file.txt"' or '-finout"file.txt"'** - immediately after running the command saves to file 'file.txt'
* **using 'savefile(file.txt,!)'** - saves last result to file 'file.txt' 
# Final Exam Study Guide

## 1a. How to clone a GitHub repository:

* Use `git clone git@github.com:YourGitHubUsername/YourRepositoryName.git` to retrieve a repository.

## 1b. How to use the git commands:

* Normally, you would do:
1. `git pull`
2. `git add .`
3. `git commit -m "write something here"`
4. `git push`

* IF you are going to push something to a new repository you created (like this file), do these commands:
1. `git branch -M main`
2. `git add .`
3. `git commit -m "write something here"`
4. `git push -u origin main`

## 1c. How to write a Markdown file that contains images and proper formatting:

* For headings: `#` (Note, the more `#` you use, it will create sub headings)
* For images: `![img](put either the link or the image name here that's saved locally)`
* For bold: `**` before and after the word
* For italics: `*` before and after the word
* For bullets: You'd just put `*` and press space when on a new line
* For numbered list: Same rule used in bullets `1.`

## 1d. How to convert a Markdown file to PDF:

* Just simply right click on what you're working on and click "Markdown PDF: export (PDF)"
* NOTE: Have the extension installed in VScode if you don't already

## 2. How to compress (zip) a directory/folder in Debian

* Using the GUI, just write click on a folder, and press "compress"
* Using CLI, type `zip -r [archive_name.zip] [folder_name]

## 3. What are Absolute paths and relative paths?

* **Absolute path** is the full path to a file or directory starting from the root directory (/). It always begins from the top of the filesystem and does not depend on your current location. 

Example: /home/kevin/Documents/file.txt

* **Relative path** is the path to a file or directory based on your current working directory. It depends on where you are in the filesystem.

Example: Documents/file.txt

## 4. How to work with the manual pages (man command):

* With `man [command]`, just type `man` into the CLI and type what you're trying to look up (For example, `man ls` or `man cat`). You can also use `grep` if you pipe it (For example, `man cat | grep "lines"`), the command options will pop up without you needing to go into the manual at all.
* Once you're in the man's terminal, you can see the settings to the bottom of what you can do. 
* To quit, just hit q.

## 5. How to parse (search) for specific words in the manual page:

* To search for specific words, type the `/` key and just search for what you're looking for. You can move through the options by pressing `n` (next result) or `N` (previous result).

## 6. How to redirect output (>, >>, and |):

* To use `>` (basically saving/overwriting something to the output), do this: echo "text" `>` file.txt

Example: echo "Hello World" `>` hello.txt (This creates hello.txt with that text)

* To use `>>` (basically appends(adds) something to the output), do this: echo "text" `>>` hello.txt

Example: echo "Second line" `>>` hello.txt (Appends (adds) "second line" text to the hello.txt file instead of overwriting what was already there)

* To use `|` (basically, you're making one command feed into another command), do this: cat file.txt `|` grep "Hello World"

Example: cat file.txt `|` grep "Hello" > hello.txt

## 7. How to append the output of a command to a file:

* To append (add) the output of a command to a file, first you'd have to use `>>`. For example: commands `>>` file

Example: echo "Hello" `>>` notes.txt (If notes.txt has Line 1 and Line 2 written into it, it will now be Line 1, Line 2, and Hello.)

## 8. How and when to redirect the output of a command to another (pipes):

* **How**: command `|` command 2 (command 1 gets fed into command 2)

Example: cat file.txt `|` grep "hello" (It reads the file, pass everything to grep, and then only shows lines that contain "hello")

* **When**: You'd pipe when you'd want to:

1. Filter output (Ex: cat internet.csv `|` grep "firefox")
What it does: Find a specific process inside a huge list

2. Transform data step by step (Ex: cat file.txt `|` tr 'a-z' 'A-Z')
What it does: Convert text to uppercase

3. You want to chain multiple operations: (Ex: cat file.txt `|` grep "error" `|` sort)
What it does: Gets file content, finds lines with "error", and sorts them

## 9. ​How to use echo and output redirection to create a new file that contains some text:

* If you were to type:
echo "Yooo, what's up dawg" `>` dawg.txt

That would make what I typed for echo to be saved into dawg.txt.

## 10. How to use wildcards (For copying and moving multiple files at the same time):

* Wildcards are patterns that match multiple files at once. `*` means any number of characters. To copy files using wild card:

Example: cp `*`.txt backup/ (This copies every file that has .txt (`*` is used to signify that it doesn't matter what came before the .txt) to backup/)

* To move files using wild card:

Example: mv `*`.jpg images/ (Moves all .jpg files into /images)

## 11. How to use brace expansion (For creating entire directory structures in a single command):

* To use brace expansion, use `mkdir -p directory/{docs,images,code}`. You use `mkdir -p` (-p creates parent folders if they don't exist)

* To make a nested structure, do `mkdir -p directory/{css,js,images/{icons,backgrounds}}`


## 12. How to create a simple “hello world” shell script:

1. Open a text editor
2. Name and save the file to make sure it ends in .sh
3. At the beginning of the document, add a shebang (`#!/bin/bash`)
4. After the she bang, write your commands
5. Save your file and exit text editor.
6. Run Script by going to the saved file's directory (CLI), and then typing `bash [file_NAME]`.

## 13. How to use variables in a shell script:

1. To use variables in a script, first open/create your script file (text editor)
2. Then, add she bang (#!/bin/bash)
3. To create a value, simple equate a word with what you want the word to mean. For example, name="Kevin" or course="Linux Fundamentals". Both course and name are the variables and whatever you equal them to assigns their value.
4. To use a variable, make sure to make the variable equate something in the above lines first, then just do $[variablename].

## 14. Definitions, syntax/usage, and examples of these commands:

### a. `awk`

* **Definition:** 

A text-processing command used to search, filter, and manipulate columns and patterns in files.

* **Syntax/usage:** 

`awk` 'pattern {action}' file

* **Examples:**

`awk` '{print $1}' data.txt (Prints the first column of every line.)

`awk` -F "," '{print $2}' data.csv (Uses , as a delimiter and prints column 2.)

### b. `cat`

* **Definition:** 

Displays, combines, and creates file contents (but mostly use for displaying whats in the file).

* **Syntax/usage:**

`cat` [file]

* **Examples:**

`cat` notes.txt (displays content of notes.txt)

`cat` file1.txt file2.txt (Combines and displays both files)

### c. `cp`

* **Definition:**

Copies files and directories.

* **Syntax/usage:**

`cp` source destination

* **Examples:**

`cp` file.txt backup.txt (copies file.txt into backup.txt)

`cp` *.txt backup/ (Copies all .txt files into backup/.)

### d. `cut`

* **Definition:**

Extracts specific columns or characters from files.

* **Syntax/usage:**

`cut` -d "delimiter" -f field file

* **Examples:**

`cut` -d "," -f 1 names.csv (Prints column 1 from a CSV file.)

`cut` -c 1-5 file.txt (Prints characters 1 through 5 from each line.)

### e. `grep`

* **Definition:**

Searches for matching text or patterns inside files.

* **Syntax/usage:**

`grep` "pattern" file

* **Examples:**

`grep` "error" log.txt (Finds lines containing "error")

cat file.txt | `grep` "hello" (Filters only lines containing "hello" in file.txt)

### f. `head`

* **Definition:**

Displays the beginning lines of a file.

* **Syntax/usage:**

`head` [file]

* **Examples:** 

`head` notes.txt (Shows the first 10 lines by default)

`head` -5 data.txt (Shows the first 5 lines.)

### g. `ls`

* **Definition:**

List files and directories.

* **Syntax/usage:**

`ls` [options]

* **Examples:**

`ls` (lists files in the current directory)

`ls` -la (Shows detailed information including hidden files.)

### h. `man`

* **Definition:**

Displays the manual/help page for commands.

* **Syntax/usage:**

`man` [command]

* **Examples:**

`man` ls (Opens the manual page for ls)

`man` grep (Opens the manual page for grep)

### i. `mkdir`

* **Definition:**

Creates directories/folders.

* **Syntax/usage:**

`mkdir` [directory]

* **Examples:**

`mkdir` projects (Creates a folder named projects.)

`mkdir` -p school/{math,science,history} (Creates multiple directories using brace expansion.)

### j. `mv`

* **Definition:** 

Moves or renames files and directories.

* **Syntax/usage**

`mv` source destination

* **Examples:** 

`mv` file.txt Documents/ (Moves file.txt into Documents)

`mv` oldname.txt newname.txt (Renames a file)

### k. `tac`

* **Definition:**

Displays file contents in reverse line order.

* **Syntax/usage:**

`tac` [file]

* **Examples:**

`tac` notes.txt (Displays the file from bottom to top)

cat file.txt | `tac` (Reverses piped output)

### l. `tail`

* **Definition:**

Displays the ending lines of a file.

* **Syntax/usage:**

`tail` [file]

* **Examples:**

`tail` log.txt (Shows the last 10 lines by default)

`tail` -5 notes.txt (Shows the last 5 lines)

### m. `touch`

* **Definition:**

Creates empty files or updates timestamps.

* **Syntax/usage:**

`touch` filename

* **Examples:**

`touch` notes.txt (Creates an empty file named notes.txt)

`touch` file1.txt file2.txt (Creates multiple files at once)

### n. `tr`

* **Definition:**

Translates or replaces characters from standard input.

* **Syntax/usage:**

command | `tr` 'old' 'new'

* **Examples:**

echo "hello" | `tr` 'a-z' 'A-Z' (Converts lowercase letters to uppercase.)

cat file.txt | `tr` ',' ':' (Replaces commas with colons.)

### o. `tree`

* **Definition:**

Displays directories and files in a tree-like structure.

* **Syntax/usage:**

`tree` [directory]

* **Examples:**

`tree` (Displays the current directory structure)

`tree` -a (Shows all files including hidden files)
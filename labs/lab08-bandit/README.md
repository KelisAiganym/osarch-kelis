Lab 8 — OverTheWire Bandit (Levels 0–12) and Bash Automation

Kelis Aiganym, Group 5

1. Bandit Level Solutions
Level	Commands Used	Explanation
0 → 1	ls -la followed by cat readme	First, I listed all files in the home directory. After finding readme, I opened it to retrieve the required password.
1 → 2	ls -la and cat ./-	Since the target file was called -, I used ./ to specify its location explicitly and prevent cat from interpreting it as standard input.
2 → 3	cat ./--spaces\ in\ this\ filename--	The filename contained spaces and began with hyphens. I escaped the spaces and added ./ so the terminal would recognize the entire string as one filename.
3 → 4	ls -la inhere, followed by cat inhere/...Hiding-From-You	I checked the contents of the inhere directory using the hidden-file listing option. This revealed the file that was not displayed by a regular directory listing.
4 → 5	file ./inhere/*, then cat ./inhere/-file07	I examined the file types to identify which one contained readable text. The command showed that -file07 was the appropriate file to open.
5 → 6	find inhere -type f -size 1033c ! -executable	I used several search conditions to locate a file with the required size that was not executable. This narrowed the results down to the target file.
6 → 7	find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null	Because the file could be located anywhere on the system, I searched from the root directory. I specified its owner, group and size while redirecting permission errors.
7 → 8	grep "millionth" data.txt	I searched the large text file for the keyword millionth. The matching line contained the information needed for the next level.
8 → 9	sort data.txt | uniq -u	I sorted the file before using uniq -u. Sorting was necessary because uniq identifies repeated lines only when they appear next to each other.
9 → 10	strings data.txt | grep "==="	Since the file contained binary information, I used strings to extract readable sequences and then filtered the output using grep.
10 → 11	base64 -d data.txt	The contents were encoded in Base64 format. I decoded them using the corresponding command to display the original message.
11 → 12	tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt	The text was encrypted using ROT13. I applied the character substitution with tr to restore the original letters.
12 → 13	cd "$(mktemp -d)" && cp ~/data.txt . && xxd -r data.txt > file.bin, followed by file identification, renaming and extraction with gzip, bzip2 and tar.	This task involved several layers of compressed data. I first reconstructed the binary file from its hexadecimal representation and then identified and extracted each compression layer until I obtained readable text.
2. Bash Script Implementation

For this laboratory assignment, I created a Bash script named scripts/bandit.sh. Its purpose is to simplify the process of connecting to different Bandit levels.

The script accepts a level number as a command-line argument and uses it to construct the SSH username.

Example:

bash
./scripts/bandit.sh 5


This executes the equivalent of:

bash
ssh bandit5@bandit.labs.overthewire.org -p 2220


Instead of manually entering the complete SSH command every time, I can simply provide the required level number.

The script performs three validation steps before establishing a connection:

1. Argument count validation

The variable $# checks how many arguments were provided. The script requires exactly one argument because it needs a single level number to continue.

2. Numeric input validation

The expression [[ $level =~ ^[0-9]+$ ]] verifies that the supplied value contains only digits. This prevents invalid usernames from being generated.

3. Level range verification

The script accepts values from 0 to 12. Any number outside this interval is rejected because these are the levels covered by my assignment.

If the input does not satisfy the requirements, the script displays an error message and usage instructions. Error messages are redirected to standard error using >&2, and the program terminates with exit status 1.

I also included two Bash configuration lines:

#!/usr/bin/env bash specifies the interpreter.
set -euo pipefail enables stricter error handling and helps prevent unexpected script behavior.

All variables are enclosed in quotation marks to avoid problems with argument interpretation.

The script does not contain any saved passwords. Authentication is handled directly by SSH when the connection is established.

3. Problems Encountered During the Lab

One of the difficulties I experienced occurred while completing level 2 → 3.

Initially, I tried opening the file using:

bash
cat "spaces in this filename"


However, the terminal returned a No such file or directory error. After checking the directory contents with ls -la, I discovered that I had not included the hyphens at the beginning and end of the actual filename.

My next attempt was:

bash
cat ./--spaces in this filename--


This also failed because the shell interpreted each word separated by spaces as a separate argument. Consequently, cat attempted to open several different files instead of one.

I corrected the command by escaping the spaces:

bash
cat ./--spaces\ in\ this\ filename--


After this modification, the command worked correctly.

I also encountered a similar issue in level 3 → 4. I initially assumed that the hidden file was named .hidden, but its actual name was ...Hiding-From-You. This showed me why checking directory contents before executing commands is important.

4. Verification and Evidence

The following files contain screenshots or terminal output demonstrating that the script works correctly:

evidence/script-run-level-5.txt — demonstrates a successful SSH connection using level 5.
evidence/script-run-no-argument.txt — shows how the program handles missing arguments and displays its exit status.
evidence/shellcheck-clean.txt — contains the ShellCheck results confirming that no issues were detected.
5. Conclusion

During this laboratory exercise, I practiced using Linux commands to search for files, inspect their contents, identify file formats and decode different types of data.

I also gained experience working with filenames containing special characters, hidden files, file permissions and compressed archives.

The Bash scripting part helped me understand how to accept command-line arguments, validate user input, use conditional statements and automate repetitive SSH connections.

Overall, this assignment improved my confidence in working with the Linux terminal and writing basic shell scripts.

Lab 8 — OverTheWire Bandit (Levels 0–12) and Bash Scripting

Kelis Aiganym, Group 5

Level Solutions and Explanations
Level	Commands Used	Explanation
0 → 1	ls -la, followed by cat readme	I started by listing all files in the home directory. The readme file was present, and opening it revealed the required password.
1 → 2	ls -la, followed by cat ./-	Since the target file has a single dash as its name, using cat - would make the command read from standard input. Adding ./ specifies that the dash represents a local file.
2 → 3	cat ./--spaces\ in\ this\ filename--	The filename contained multiple spaces and began with two dashes. I used a relative path and escaped the spaces to ensure the shell interpreted the entire name as one argument.
3 → 4	ls -la inhere, followed by cat inhere/...Hiding-From-You	I inspected the inhere directory, including hidden entries. The -a option was important because ordinary directory listings do not display hidden files.
4 → 5	file ./inhere/*, followed by cat ./inhere/-file07	I checked the contents of the directory by identifying each file's format. The file utility indicated that -file07 contained readable ASCII text, unlike the other files.
5 → 6	find inhere -type f -size 1033c ! -executable	I used find to narrow down the files according to the conditions provided: a size of exactly 1033 bytes and no executable permission. These filters identified the required file.
6 → 7	find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null	Because the target could be located anywhere in the filesystem, I searched from the root directory. I combined the ownership, group and file-size conditions, while redirecting permission errors away from the output.
7 → 8	grep "millionth" data.txt	I searched the large text file for the keyword millionth. The grep command returned the matching line, where the password was located.
8 → 9	sort data.txt | uniq -u	To identify the line appearing only once, I first sorted the file. This placed identical lines next to each other, allowing uniq -u to select the single non-repeated entry.
9 → 10	strings data.txt | grep "==="	Since the file contained binary information, I used strings to extract readable sequences. I then filtered the results for the distinctive sequence of equal signs mentioned in the task.
10 → 11	base64 -d data.txt	The contents were encoded using Base64. Applying the decoding option converted the encoded information back into readable text.
11 → 12	tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt	The text used the ROT13 substitution method. I applied tr to shift alphabetic characters by 13 positions, restoring the original message.
12 → 13	cd "$(mktemp -d)" && cp ~/data.txt . && xxd -r data.txt > file.bin followed by repeated identification and extraction using file, mv, gzip -d, bzip2 -d, and tar -xvf.	The provided data was a hexadecimal representation of a file containing several compression layers. I first reconstructed the binary file with xxd -r. After that, I identified each format with file and extracted it using the corresponding utility. Renaming files with suitable extensions helped the compression tools recognize their formats.

The extraction sequence was:

gzip → bzip2 → gzip → tar → tar → bzip2 → tar → gzip

After removing all compression layers, I obtained readable ASCII text.

Bash Script Implementation

For this laboratory assignment, I also created a Bash script called scripts/bandit.sh. Its purpose is to simplify connecting to different Bandit levels by accepting a level number as a command-line argument.

For example:

bash
./scripts/bandit.sh 5


This performs the same connection as:

bash
ssh bandit5@bandit.labs.overthewire.org -p 2220


Instead of manually entering a different SSH username for every level, the script constructs it automatically by combining the word bandit with the supplied number. It then launches the SSH connection using the required server address and port.

The script does not contain or save any passwords. Authentication is handled directly by SSH.

Input Validation

I included three validation rules to prevent incorrect script usage:

Argument count validation ($#)

The script accepts exactly one parameter. This prevents execution when the level number is missing or when unnecessary additional arguments are supplied.

Numeric input verification ([[ $level =~ ^[0-9]+$ ]])

The input must contain digits only. This prevents invalid usernames from being generated when someone enters text instead of a level number.

Level range verification

Only values from 0 through 12 are accepted because these are the levels covered in this assignment. Numbers outside this interval are rejected before attempting to establish an SSH connection.

If any validation condition fails, the script displays an appropriate error message together with the correct usage format. These messages are redirected to standard error using >&2, and the program terminates with exit status 1.

I also applied several Bash best practices:

#!/usr/bin/env bash specifies the interpreter.
set -euo pipefail enables stricter error handling.
Quotation marks around variables prevent unexpected word splitting and pathname expansion.
Problems Encountered During the Lab

One of the difficulties occurred while completing level 2 → 3.

Initially, I attempted to access the file using:

bash
cat "spaces in this filename"


However, the terminal returned a No such file or directory message. After inspecting the directory with ls -la, I discovered that the actual filename also included double dashes at the beginning and end.

My next attempt was:

bash
cat ./--spaces in this filename--


This produced multiple errors because the shell interpreted the spaces as separators between separate arguments. Consequently, cat received several incomplete filenames instead of one complete filename.

I resolved this by escaping the spaces:

bash
cat ./--spaces\ in\ this\ filename--


This allowed the shell to pass the complete filename as a single argument, and the command executed successfully.

I also encountered a small issue during level 3 → 4. I initially assumed that the hidden file was named .hidden and tried to open it directly. However, the actual filename was ...Hiding-From-You.

This experience showed me why it is important to inspect directory contents with ls -la rather than making assumptions about filenames.

Evidence and Verification

The following files contain evidence of the script's execution and validation:

evidence/script-run-level-5.txt — demonstrates a successful SSH connection attempt using the script with level 5.
evidence/script-run-no-argument.txt — shows how the script handles missing input and displays its exit status.
evidence/shellcheck-clean.txt — contains the ShellCheck verification output, confirming that no issues were reported.

Overall, this laboratory helped me improve my understanding of Linux file navigation, command-line utilities, file permissions, text processing, encoding, and compression formats. I also gained practical experience writing Bash scripts, validating user input, and automating repetitive SSH commands.

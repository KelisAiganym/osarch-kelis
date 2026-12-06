# Lab 7 — CLI dojo
Pair:Kelis Aiganym
Machine: Windows guest (10.0.26300) in VirtualBox, host name winda, user vboxuser · Date: 2026-12-06
Started: 01:00 PM · Finished: 01:49 PM

## What I did

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the current folder | `cd` | 01:03 PM |
| 2 | Create C:\dojo\a\b\c | `mkdir C:\dojo\a\b\c` | 01:34 PM |
| 3 | Write today's date into info.txt | `date /t > C:\dojo\info.txt` | 01:34 PM |
| 4 | Append computer name, print file | `hostname >> C:\dojo\info.txt`, `type C:\dojo\info.txt` | 01:34 PM |
| 5 | Home folder and computer name | `echo %USERPROFILE% %COMPUTERNAME%` | 01:34 PM |
| 6 | .exe files starting with "net" | `dir C:\Windows\System32\net*.exe` | 01:12 PM |
| 7 | Count .dll files in System32 | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` | 01:34 PM |
| 8 | IPv4 address and default gateway | `ipconfig \| findstr /c:"IPv4" /c:"Default Gateway" /c:"10.0.2.2"` | 01:34 PM |
| 9 | MAC address | `getmac` | 01:34 PM |
| 10 | Ping the gateway twice | `ping -n 2 10.0.2.2` | 01:34 PM |
| 11 | IP of ubuntu.com and the DNS server | `nslookup ubuntu.com` | 01:34 PM |
| 12 | Route to 8.8.8.8 without name lookups | `tracert -d 8.8.8.8` | 01:34 PM |
| 13 | PID listening on port 135 | `netstat -ano \| findstr :135` | 01:34 PM |
| 14 | PID to program name | `tasklist /fi "PID eq 1032"` | 01:34 PM |
| 15 | Start and end Notepad | `start notepad`, `taskkill /im notepad.exe` | 01:40 PM |
| 16 | svchost.exe with services | `tasklist /svc /fi "imagename eq svchost.exe"` | 01:40 PM |
| 17 | Files in C:\Windows\Logs changed in last 7 days | `forfiles /p C:\Windows\Logs /s /d +11/29/2026 /c "cmd /c echo @path @fdate"` | 01:40 PM |
| 18 | Last boot time (Administrator) | `systeminfo \| findstr /c:"System Boot Time"` | 01:41 PM |
| 19 | Mirror C:\dojo to C:\dojo-copy, skip *.txt, log | `robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:%USERPROFILE%\dojo-robocopy.log` | 01:49 PM |
| 20 | Check system files, no repair (Administrator) | `sfc /verifyonly` | 01:49 PM |

Output, trimmed:

```
C:\dojo>cd
C:\dojo
C:\dojo>dir C:\dojo\a\b
12/06/2026  01:05 PM    <DIR>          c
C:\dojo>type C:\dojo\info.txt
Sun 12/06/2026
winda
C:\dojo>echo %USERPROFILE% %COMPUTERNAME%
C:\Users\vboxuser WINDA
```

```
C:\dojo>dir C:\Windows\System32\net*.exe
09/13/2026  11:24 PM            81,920 net.exe
...
09/13/2026  11:24 PM            69,632 NETSTAT.EXE
              11 File(s)        929,792 bytes
C:\dojo>dir /b C:\Windows\System32\*.dll | find /c /v ""
3434
C:\dojo>ipconfig | findstr /c:"IPv4" /c:"Default Gateway" /c:"10.0.2.2"
   IPv4 Address. . . . . . . . . . . : 10.0.2.15
   Default Gateway . . . . . . . . . : fe80::2%6
                                       10.0.2.2
C:\dojo>getmac
08-00-27-36-A8-3A   \Device\Tcpip_{3A619208-3845-4F1B-BF5C-8B8D74EEE4A5}
C:\dojo>ping -n 2 10.0.2.2
Packets: Sent = 2, Received = 2, Lost = 0 (0% loss)
```

```
C:\dojo>nslookup ubuntu.com
Server:  UnKnown
Address:  192.168.0.1
Name:    ubuntu.com
Addresses:  ... 185.125.190.29, 185.125.190.21, 185.125.190.20
C:\dojo>tracert -d 8.8.8.8
  1    95 ms    95 ms   101 ms  8.8.8.8
Trace complete.
C:\dojo>netstat -ano | findstr :135
  TCP    0.0.0.0:135    0.0.0.0:0    LISTENING    1032
  TCP    [::]:135       [::]:0       LISTENING    1032
C:\dojo>tasklist /fi "PID eq 1032"
svchost.exe                   1032 Services                   0     17,396 K
```

```
C:\dojo>tasklist /fi "imagename eq notepad.exe"
Notepad.exe                  10196 Console                    1     17,180 K
Notepad.exe                   3504 Console                    1     76,944 K
C:\dojo>taskkill /im notepad.exe
ERROR: The process "Notepad.exe" with PID 10196 could not be terminated.
SUCCESS: Sent termination signal to the process "Notepad.exe" with PID 3504.
C:\dojo>tasklist /svc /fi "imagename eq svchost.exe"
svchost.exe                    572 BrokerInfrastructure, DcomLaunch, PlugPlay,
svchost.exe                   1032 RpcEptMapper, RpcSs
...
C:\dojo>forfiles /p C:\Windows\Logs /s /d +11/29/2026 /c "cmd /c echo @path @fdate"
"C:\Windows\Logs\CBS\CBS.log" 12/6/2026
...
ERROR: Access is denied for "C:\Windows\Logs\MeasuredBoot\".
ERROR: Access is denied for "C:\Windows\Logs\Telephony\".
```

```
C:\>systeminfo | findstr /c:"System Boot Time"      (Administrator)
System Boot Time:              12/6/2026, 12:47:49 PM
C:\dojo>robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:%USERPROFILE%\dojo-robocopy.log
    Dirs :         5         5         0         0         0         0
   Files :         2         0         2         0         0         0
C:\dojo>dir /s /b C:\dojo-copy\*.txt
File Not Found
C:\>sfc /verifyonly                                 (Administrator)
Windows Resource Protection did not find any integrity violations.
```

## Result
All 20 challenges ran and gave the expected output.
- 14: PID 1032 is svchost.exe, and challenge 16 shows that this svchost hosts RpcEptMapper and RpcSs, the RPC endpoint mapper that listens on port 135.
- 19: robocopy skipped both .txt files (Skipped 2) and `dir` finds no .txt in C:\dojo-copy, so the exclusion works. Exit code 0 means no files were copied (only the folder tree), not an error.
- 20: `sfc /verifyonly` only checks the protected system files and does not repair anything. "Did not find any integrity violations" means no protected system file is missing or modified, so the system files are in their expected state.

## Read the help
- 17: `forfiles /?` — the /D switch selects by date. `/D +MM/dd/yyyy` means last modified on or after that date (today minus 7 days = 11/29/2026); `-7` would mean 7 days old or older, which is the opposite. /S goes into subfolders, /C runs a command for every file.
- 19: `robocopy /?` — /MIR mirrors the whole directory tree, /XF excludes files matching a name pattern (*.txt), /LOG:file writes the output to a log file.

## Five hardest
evidence/output-for-five-hardest.txt — output of challenges 7, 13, 16, 17 and 19.

## What did not work the first time
- I forgot time /t after several challenges and twice typed it glued to the next command (time /tipconfig, time /tgetmac), so the clock showed the time before the command. I re-ran challenges 2-14 in one pasted block at 01:34 PM, which is why they share one time.
- Challenge 8: the first output showed only the IPv6 gateway (fe80::2%6). The IPv4 gateway is on the next line without a label, so I added the filter /c:"10.0.2.2".
- Challenge 20: my first window was not elevated, sfc said "You must be an administrator running a console session". I opened Windows Terminal with Run as administrator and ran 18 and 20 again there.
- Challenge 19: /LOG:C:\dojo-robocopy.log failed with "Access is denied" and "Invalid Parameter #6", because a normal user cannot write to the root of C:. I moved the log to %USERPROFILE%.
- Challenge 15: taskkill without /F ended one Notepad process, but PID 10196 could not be terminated. When I ran taskkill /f afterwards, no Notepad was left.
- Two windows wrote to the same session-log.txt, so its sections are out of order. It is included as raw evidence.

## Evidence
* [evidence/](https://github.com/KelisAiganym/osarch-kelis/blob/main/labs/lab07-cli-dojo/evidence) — output-for-five-hardest.txt: output of the five hardest challenges, made with `>>`, one header line per challenge.
* session-log.txt: raw log of the commands and clock times from the re-run, copied unchanged.

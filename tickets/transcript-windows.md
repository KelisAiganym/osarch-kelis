# Windows — CMD

The instructor tool ran in administrator PowerShell. All diagnostics and repairs ran in CMD. The elevated trial and repair batches (`cmd.exe /d /k C:\Users\bao\t3-trial.cmd` and `t3-repair.cmd`) are shown command by command. Each batch saved its combined output in the guest profile and displayed it with `type`. Run the listed commands directly in an elevated CMD to repeat the checks.

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `(ping 8.8.8.8 & ping google.com) > \\VBOXSVR\t3out\windows-before-fault.txt 2>&1` | Save both tests to the host | The system cannot find the path specified. | **Dead end.** CMD could not open the output path. This says nothing about connectivity. Save locally and use VirtualBox file transfer. |
| `ping 8.8.8.8` | Four replies before the fault | 4/4, mean 95 ms · [output](evidence/windows-before-fault.txt) | External IPv4 works. Check a name. |
| `ping google.com` | A resolved address and replies | 142.250.193.46, 4/4, mean 448 ms · [output](evidence/windows-before-fault.txt) | Both tests pass. Keep this baseline for comparison after the restart. |
| `type windows-before-fault.txt` | Both tests in the local file | Both summaries present | The local capture worked. |
| `dir t3-robert-windows.exe` | Check whether the file arrived | No response from the desktop | The guest stopped responding before setup. Recheck connectivity after recovery. |
| `ping 8.8.8.8` | Working baseline after the cold start | 4/4, mean 95 ms · [output](evidence/windows-recheck.txt) | IP works. Repeat the named test. |
| `ping google.com` | Public address and four replies | 172.217.26.46, 4/4 · [output](evidence/windows-recheck.txt) | The baseline still holds. |
| `whoami /groups \| findstr S-1-16-` | Check whether Guest Control runs elevated | Medium Mandatory Level · [output](evidence/windows-recheck.txt) | Open an administrator PowerShell in the VM for the instructor tool. |
| `cd C:\Users\bao; .\t3-robert-windows.exe` | Apply the assigned fault in administrator PowerShell | Done. The machine restarts in 5 seconds. | Setup finished. Return to CMD for diagnosis after restart. |
| `netsh interface show interface` | An active adapter after the tool reboot | Ethernet enabled and connected · [output](evidence/windows-interface.txt) | The link is up. Inspect the lease. |
| `ipconfig /all` | An address and gateway on 10.0.2.0/24 | 10.0.2.4/24, gateway 10.0.2.1, DNS 10.255.255.53 · [output](evidence/windows-interface.txt) | The DNS address stands out. Verify the network path before blaming the resolver. |
| `ping 10.0.2.1` | Four replies | Gateway replied 4/4 · [output](evidence/windows-path.txt) | Check its local address mapping. |
| `arp -a` | A dynamic gateway entry | 10.0.2.1 maps to 52-54-00-12-35-00 · [output](evidence/windows-path.txt) | Local address resolution works. Check the default route. |
| `route print -4` | A route for 0.0.0.0/0 | Default via 10.0.2.1, metric 25 · [output](evidence/windows-path.txt) | There is an exit route. Try an external IP. |
| `ping 8.8.8.8` | Four replies | External IPv4 replied 4/4 · [output](evidence/windows-path.txt) | Routing works for this address. Compare with a name. |
| `nslookup google.com` | A public address | 10.255.255.53 timed out repeatedly · [output](evidence/windows-dns.txt) | Check whether applications can still use a cached address. |
| `ping google.com` | A resolved destination | Could not find host google.com · [output](evidence/windows-dns.txt) | Check local mappings as on Ubuntu. |
| `type C:\Windows\System32\drivers\etc\hosts` | Possibly a bad local entry | Only comments · [output](evidence/windows-dns.txt) | **Dead end.** The Ubuntu explanation does not fit. Check how Ethernet got its DNS server. |
| `netsh interface ipv4 show dnsservers name=Ethernet` | DNS supplied by DHCP | Static DNS server 10.255.255.53 · [output](evidence/windows-dns.txt) | The IP lease is dynamic but the resolver is fixed. Try a known working server for this query only. |
| `nslookup google.com 1.1.1.1` | A public address from an alternate server | 172.217.26.46 and an IPv6 address · [output](evidence/windows-test.txt) | Only the server changed. Test the same fix for applications before reverting to automatic DNS. |
| `netsh interface ipv4 set dnsservers /?` | Check options for an active-only test | This version offers static or DHCP, with no store option · [output](evidence/windows-test.txt) | Use 1.1.1.1 briefly, repeat the failed tests, then explicitly replace the static setting with DHCP. |
| `netsh interface ipv4 show dnsservers name=Ethernet` | Check whether the extra update reboot changed DNS | Still static 10.255.255.53 · [output](evidence/windows-post-update.txt) | Repeat the named test on this boot. |
| `ping google.com` | Same failure if the override persists | Could not find host google.com · [output](evidence/windows-post-update.txt) | The update did not fix the problem. Test the alternate server on Ethernet. |
| `netsh interface ipv4 set dnsservers name=Ethernet source=static address=1.1.1.1` | Use the working server for the trial | No error · [output](evidence/windows-trial.txt) | This static setting would persist. Replace it with DHCP as soon as the test is complete. |
| `ipconfig /flushdns` | Clear old results | Cache flushed · [output](evidence/windows-trial.txt) | Retry without specifying a server. |
| `nslookup google.com` | An answer from the new default | 1.1.1.1 returned 142.250.193.46 and IPv6 · [output](evidence/windows-trial.txt) | Check normal application lookup. |
| `ping google.com` | Four replies | 142.250.193.46, 4/4 · [output](evidence/windows-trial.txt) | Changing only DNS restored the named test. Prefer automatic settings so future network changes are picked up. |
| `netsh interface ipv4 set dnsservers name=Ethernet source=dhcp` | Replace the manual override | No error · [output](evidence/windows-repair.txt) | Verify the resulting configuration. |
| `ipconfig /flushdns` | Clear trial results | Cache flushed · [output](evidence/windows-repair.txt) | Check the source of the server list. |
| `netsh interface ipv4 show dnsservers name=Ethernet` | Automatic DNS | DHCP supplied 1.1.1.1 and 1.0.0.1 · [output](evidence/windows-repair.txt) | Two servers are now supplied by the network. |
| `nslookup google.com` | A public address | 1.1.1.1 returned 142.250.193.46 and IPv6 · [output](evidence/windows-repair.txt) | Retry the same ping. |
| `ping google.com` | Four replies | 4/4, mean 444 ms · [output](evidence/windows-repair.txt) | The permanent configuration works now. Check after a restart. |
| `systeminfo \| findstr /C:"System Boot Time"` | Record current boot time | 01:55:01 AM, guest time · [output](evidence/windows-repair.txt) | Compare the next boot time. |
| `shutdown /r /t 0` | Restart this guest | Restart requested | Repeat the checks after startup. |
| `systeminfo \| findstr /C:"System Boot Time"` | New boot time | FINDSTR treated part of the search text as a filename · [output](evidence/windows-after-reboot.txt) | Quoting broke in the Guest Control call. Retry with a pattern without spaces. |
| `netsh interface ipv4 show dnsservers name=Ethernet` | Automatic DNS persists | DHCP supplied 1.1.1.1 and 1.0.0.1 · [output](evidence/windows-after-reboot.txt) | The manual override stayed gone. |
| `ping 10.0.2.1` | Four gateway replies | Gateway replied 4/4 · [output](evidence/windows-after-reboot.txt) | Local path works. |
| `ping 8.8.8.8` | Four replies | External IP replied 4/4 · [output](evidence/windows-after-reboot.txt) | Check the default resolver. |
| `nslookup google.com` | Public addresses | 1.1.1.1 returned 142.250.193.46 and IPv6 · [output](evidence/windows-after-reboot.txt) | The default lookup now succeeds. |
| `ping google.com` | Four replies | Named destination replied 4/4 · [output](evidence/windows-after-reboot.txt) | The original failure is gone. Check an application request. |
| `curl.exe -sS -I --max-time 15 -o NUL -w "%{http_code}" https://github.com/` | Successful HTTP status | GitHub returned HTTP 200 · [output](evidence/windows-after-reboot.txt) | A named HTTPS resource is accessible. |
| `systeminfo \| findstr /B /I System.Boot.Time` | A later boot time | 02:01:37 AM on the same guest date · [output](evidence/windows-boot-check.txt) | Later than 01:55:01 AM. The successful checks are from a new boot. |

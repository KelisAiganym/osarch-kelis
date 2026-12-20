# Ticket 3 — The intern cannot see the shared folder

Robert Mirdzhalilov · Individual work on both guests with OpenAI Codex assistance

## 1. What was asked

> From: Madina S. (Accounts)  
> Subject: internet not working on the new machines
>
> The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting.

## 2. What was actually needed

Accounts needs the intern to reach a network resource in time for reporting. The failed folder access is a symptom. It does not establish that the internet is down. Madina can still work, which makes a site-wide outage less likely. Her computer might use a different network. Friday gives us a last known working point, so I would ask what changed on the two computers since then.

I would ask for the folder path, the exact error, whether the same account works on Madina’s machine, and whether other sites open on each affected computer. The request gives no server name or credentials. Following the course guide, I treat the folder as a stand-in for a network resource. The acceptance test on each guest is to reach the gateway, reach an external address, resolve a name and reach a named resource after a restart. That test cannot prove access to a particular accounting folder.

I would check each guest separately. The same symptom can have different causes. Testing an address before a name separates a connectivity failure from a lookup failure. Starting with folder permissions could waste time if the computer cannot even reach its gateway.

## 3. What I did

The two faults were introduced on my own guests using the instructor’s prebuilt tools, under the arrangement confirmed for this ticket. OpenAI Codex assisted with network troubleshooting, VM testing and report preparation. The transcripts contain the actual guest output.

Both guests used one adapter on the same VirtualBox NAT network. Before introducing either fault, I checked an external IP and a name on both guests and took a `before-ticket3` snapshot of each. Live capture stalled on Ubuntu, so I switched to ordinary snapshots with a brief pause on both guests. Both snapshots remain available for recovery. All repairs were made inside the guests.

### Ubuntu · [bash transcript](transcript-linux.md)

The gateway and 8.8.8.8 answered, but google.com resolved to 10.255.255.1 and lost all four packets. Four lines in `/etc/hosts` gave ten public names the same private address. Changing the DNS servers would leave these local entries in place.

I backed up the file, reviewed the five-line difference and temporarily mounted the corrected copy over the original. The same ping got four replies. Unmounting the copy brought back the false address, so I installed the reviewed file permanently. The exact commands are in the transcript.

After reboot the boot ID changed, the bad entries were gone, and the gateway, external IP and named destination each replied four times. A second affected site, GitHub, returned HTTP 200 over HTTPS. Google returned different valid public addresses between runs.

### Windows · [CMD transcript](transcript-windows.md)

The first output redirection to a VirtualBox share failed. Saving to the guest profile and copying the text with Guest Additions worked. After the snapshot the desktop stopped responding. Guest file transfer and an ACPI shutdown request failed, so I reset the Windows guest before injecting the fault.

I resumed the stalled guest in a new VirtualBox process, then cold-started Windows when startup stopped progressing. Both baseline tests passed again before the instructor tool ran. Windows also installed pending updates during the tool restart. The bad setting and the failed named ping persisted across the extra update reboot.

The gateway and 8.8.8.8 answered, but queries to the configured DNS server timed out. The hosts file contained only comments. Ethernet had a DHCP address and a manually configured DNS server, `10.255.255.53`. A query sent directly to `1.1.1.1` succeeded. I briefly selected that server on Ethernet, cleared the cache and repeated the original tests. Both worked.

Leaving one fixed server would force the guest to keep using it even on a different network. I restored automatic DNS instead. DHCP supplied `1.1.1.1` and `1.0.0.1`. After the final reboot, the guest boot time changed from 01:55:01 to 02:01:37, both servers still came from DHCP, and all three ping tests returned four replies each. GitHub returned HTTP 200.

### Which shell helped more?

CMD made it easier to spot the difference between an automatic IP address and manual DNS. The output of `netsh interface ipv4 show dnsservers name=Ethernet` explicitly said “Statically Configured” before the repair and “configured through DHCP” afterwards. In bash, the local stub made the result of a second lookup ambiguous. Comparing the original and filtered files settled it.

[Three-sentence reply to Madina](explanation.md)

## 4. Evidence

The transcripts list the guest commands in execution order. VirtualBox Guest Control and SSH carried commands and text between the host and guests. The two elevated Windows CMD batches are expanded into individual rows. The Windows clock uses guest local time.

### Ubuntu

- [linux-before-fault.txt](evidence/linux-before-fault.txt) — 8.8.8.8 replied 4/4, mean 95.752 ms. 142.250.193.46, 4/4, mean 456.441 ms.
- [linux-link.txt](evidence/linux-link.txt) — enp0s3 UP, LOWER_UP.
- [linux-addr.txt](evidence/linux-addr.txt) — Dynamic 10.0.2.3/24.
- [linux-gateway.txt](evidence/linux-gateway.txt) — The gateway answered all four requests.
- [linux-neigh.txt](evidence/linux-neigh.txt) — 10.0.2.1 REACHABLE.
- [linux-route.txt](evidence/linux-route.txt) — default via 10.0.2.1 dev enp0s3.
- [linux-ip.txt](evidence/linux-ip.txt) — The external IP answered all four requests.
- [linux-resolver.txt](evidence/linux-resolver.txt) — The active interface had two upstream DNS servers.
- [linux-resolv-conf.txt](evidence/linux-resolv-conf.txt) — 127.0.0.53, managed stub.
- [linux-lookup.txt](evidence/linux-lookup.txt) — The system mapped Google to a private address.
- [linux-hosts.txt](evidence/linux-hosts.txt) — Four lines point unrelated public sites to 10.255.255.1.
- [linux-name.txt](evidence/linux-name.txt) — 10.255.255.1, 0/4.
- [linux-direct.txt](evidence/linux-direct.txt) — The DNS module still returned the false address.
- [linux-prefix.txt](evidence/linux-prefix.txt) — Local entries and IPv6 aliases.
- [linux-diff.txt](evidence/linux-diff.txt) — One comment and four mappings removed.
- [linux-temp.txt](evidence/linux-temp.txt) — Google replied four times at a public address.
- [linux-control.txt](evidence/linux-control.txt) — Removing the temporary mount brought back the false address.
- [linux-fixed.txt](evidence/linux-fixed.txt) — Local entries retained.
- [linux-fixed-name.txt](evidence/linux-fixed-name.txt) — Google replied four times at a public address.
- [linux-boot-before.txt](evidence/linux-boot-before.txt) — The kernel boot ID started with `acc79d2f`.
- [linux-boot-after.txt](evidence/linux-boot-after.txt) — The new kernel boot ID started with `485fdf3d`.
- [linux-after-hosts.txt](evidence/linux-after-hosts.txt) — No 10.255.255.1 entries.
- [linux-after-gateway.txt](evidence/linux-after-gateway.txt) — Gateway replied 4/4.
- [linux-after-ip.txt](evidence/linux-after-ip.txt) — Public IPv4 replied 4/4.
- [linux-after-lookup.txt](evidence/linux-after-lookup.txt) — Google resolved to a public IPv6 address after boot.
- [linux-after-name.txt](evidence/linux-after-name.txt) — Google replied four times after the restart.
- [linux-after-web.txt](evidence/linux-after-web.txt) — HTTP/2 200 followed by a write error.
- [linux-after-https.txt](evidence/linux-after-https.txt) — GitHub returned HTTP 200 without a write error.

### Windows

- [windows-before-fault.txt](evidence/windows-before-fault.txt) — 8.8.8.8 replied 4/4, mean 95 ms. 142.250.193.46, 4/4, mean 448 ms.
- [windows-recheck.txt](evidence/windows-recheck.txt) — 8.8.8.8 replied 4/4, mean 95 ms. 172.217.26.46, 4/4. Medium Mandatory Level.
- [windows-interface.txt](evidence/windows-interface.txt) — Ethernet enabled and connected. 10.0.2.4/24, gateway 10.0.2.1, DNS 10.255.255.53.
- [windows-path.txt](evidence/windows-path.txt) — Gateway replied 4/4. 10.0.2.1 maps to 52-54-00-12-35-00. Default via 10.0.2.1, metric 25. External IPv4 replied 4/4.
- [windows-dns.txt](evidence/windows-dns.txt) — 10.255.255.53 timed out repeatedly. Could not find host google.com. The hosts file contains only comments. Static DNS server 10.255.255.53.
- [windows-test.txt](evidence/windows-test.txt) — The alternate server returned IPv4 and IPv6 addresses. This version offers static or DHCP, with no store option.
- [windows-post-update.txt](evidence/windows-post-update.txt) — Still static 10.255.255.53. Could not find host google.com.
- [windows-trial.txt](evidence/windows-trial.txt) — No error. Cache flushed. 1.1.1.1 returned 142.250.193.46 and IPv6. 142.250.193.46, 4/4.
- [windows-repair.txt](evidence/windows-repair.txt) — No error. Cache flushed. DHCP supplied 1.1.1.1 and 1.0.0.1. 1.1.1.1 returned 142.250.193.46 and IPv6. 4/4, mean 444 ms. 01:55:01 AM, guest time.
- [windows-after-reboot.txt](evidence/windows-after-reboot.txt) — The boot-time filter failed. DHCP supplied 1.1.1.1 and 1.0.0.1. Gateway replied 4/4. External IP replied 4/4. 1.1.1.1 returned 142.250.193.46 and IPv6. Named destination replied 4/4. GitHub returned HTTP 200.
- [windows-boot-check.txt](evidence/windows-boot-check.txt) — 02:01:37 AM on the same guest date.

## 5. What I would do differently

On Ubuntu I tried `getent -s dns` to get an independent answer. It returned the same private address because the query still went through the local stub. Next time I would compare the local mapping with a query sent directly to the configured upstream server before spending time on another local lookup.

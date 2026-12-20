# Ubuntu — bash

Commands ran in bash over the existing SSH forwarding rule. The `sudo` rows show the interactive equivalent of the commands used through SSH. The host saved stdout and stderr as text. The backup and temporary copy were local to the guest.

| Command | Expected | Got | Concluded |
|---|---|---|---|
| `ping -c 4 8.8.8.8` | Four replies before the fault | 4/4, mean 95.752 ms · [output](evidence/linux-before-fault.txt) | External IPv4 works. Check a name. |
| `ping -c 4 google.com` | A resolved address and replies | 142.250.193.46, 4/4, mean 456.441 ms · [output](evidence/linux-before-fault.txt) | Both tests pass. Keep this baseline for comparison after the restart. |
| `chmod +x t3-robert-linux` | Allow the supplied Ubuntu file to run | No error | File transferred by SFTP and matched the download before execution. |
| `sudo ./t3-robert-linux` | Apply the assigned fault after the snapshot | Done. The machine restarts in 5 seconds. | Wait for the new boot and start with link state. |
| `ip link` | A live Ethernet link | enp0s3 UP, LOWER_UP · [output](evidence/linux-link.txt) | The guest sees a carrier. Check its address. |
| `ip addr` | An address on 10.0.2.0/24 | Dynamic 10.0.2.3/24 · [output](evidence/linux-addr.txt) | The address fits the lab subnet. Test its gateway. |
| `ping -c 4 10.0.2.1` | Four gateway replies | 4/4 · [output](evidence/linux-gateway.txt) | Local reachability works. Check the neighbour entry. |
| `ip neigh` | A resolved gateway MAC | 10.0.2.1 REACHABLE · [output](evidence/linux-neigh.txt) | No unresolved neighbour. Check the route out. |
| `ip route` | Default route via the gateway | default via 10.0.2.1 dev enp0s3 · [output](evidence/linux-route.txt) | The default route is present. Test external IPv4. |
| `ping -c 4 8.8.8.8` | Four replies | 4/4, 0% loss · [output](evidence/linux-ip.txt) | Internet by IP is working. Check name resolution. |
| `resolvectl status` | DNS servers on enp0s3 | 1.1.1.1 and 1.0.0.1 · [output](evidence/linux-resolver.txt) | Servers exist. Check what applications use. |
| `cat /etc/resolv.conf` | Local systemd resolver | 127.0.0.53, managed stub · [output](evidence/linux-resolv-conf.txt) | This is expected. Test an actual lookup before editing DNS. |
| `getent hosts google.com` | A public address | 10.255.255.1 · [output](evidence/linux-lookup.txt) | This is private. Look for a local override. |
| `cat /etc/hosts` | Local host entries only | Four lines point unrelated public sites to 10.255.255.1 · [output](evidence/linux-hosts.txt) | A local override could explain the wrong address. Reproduce the user-visible failure. |
| `ping -c 4 google.com` | Replies as in the baseline | 10.255.255.1, 0/4 · [output](evidence/linux-name.txt) | The named test fails. Compare with a DNS-only lookup and try a temporary clean hosts file. |
| `getent -s dns ahostsv4 google.com` | A result independent of the hosts file | Still 10.255.255.1 · [output](evidence/linux-direct.txt) | **Dead end.** The DNS module queried the local resolver stub, which still returned the override. A direct upstream query would be needed to isolate upstream DNS. |
| `sudo cp -p /etc/hosts /root/hosts.before-ticket3` | Preserve the original | No error | Keep a backup for comparison. |
| `sudo sed -n '1,/^# local cache$/p' /etc/hosts` | Review the prefix to retain | Local entries and IPv6 aliases · [output](evidence/linux-prefix.txt) | Keep those entries. Filter just the four bad mappings and their label. |
| `sed -e '/^# local cache$/d' -e '/^10[.]255[.]255[.]1 /d' /etc/hosts > ~/t3-hosts` | Build a candidate without the overrides | File written | Inspect the difference before using it. |
| `diff -u /etc/hosts ~/t3-hosts` | Only five lines removed | One comment and four mappings removed · [output](evidence/linux-diff.txt) | No other changes. Test without replacing the on-disk file. |
| `sudo mount --bind /home/bao/t3-hosts /etc/hosts` | Expose the candidate until unmounted | No error | Repeat the failed command. |
| `ping -c 4 google.com` | Public address and replies | 142.250.193.46, 4/4 · [output](evidence/linux-temp.txt) | The temporary change worked. Remove the mount to confirm the failure returns. |
| `sudo umount /etc/hosts` | Expose the original file | No error | Repeat the lookup. |
| `getent hosts google.com` | The private address returns | 10.255.255.1 again · [output](evidence/linux-control.txt) | The on-disk override reproduces the failure. |
| `sudo diff -u /root/hosts.before-ticket3 /etc/hosts` | No differences | No output | The original file is back. Apply the reviewed change permanently. |
| `sudo install -o root -g root -m 0644 /home/bao/t3-hosts /etc/hosts` | Write the tested file with normal ownership and permissions | No error | Check the actual file and retry. |
| `cat /etc/hosts` | No false mappings | Local entries retained · [output](evidence/linux-fixed.txt) | The change is now on disk. |
| `ping -c 4 google.com` | Four replies | 142.250.193.46, 4/4 · [output](evidence/linux-fixed-name.txt) | Verify persistence on a different boot. |
| `cat /proc/sys/kernel/random/boot_id` | Identifier for this boot | acc79d2f… · [output](evidence/linux-boot-before.txt) | Compare after restarting. |
| `sudo reboot` | A new boot | SSH session ended | Reconnect and check the boot ID. |
| `cat /proc/sys/kernel/random/boot_id` | Different ID | 485fdf3d… · [output](evidence/linux-boot-after.txt) | A new kernel boot is confirmed. |
| `cat /etc/hosts` | Overrides still absent | No 10.255.255.1 entries · [output](evidence/linux-after-hosts.txt) | The permanent file survived. |
| `ping -c 4 10.0.2.1` | Four replies | Gateway replied 4/4 · [output](evidence/linux-after-gateway.txt) | Local path works after restart. |
| `ping -c 4 8.8.8.8` | Four replies | Public IPv4 replied 4/4 · [output](evidence/linux-after-ip.txt) | External routing still works. |
| `getent hosts google.com` | A public address | 2404:6800:4002:828::200e · [output](evidence/linux-after-lookup.txt) | The resolver now returns a public IPv6 record. Test actual reachability separately. |
| `ping -c 4 google.com` | Four replies | 172.217.26.46, 4/4 · [output](evidence/linux-after-name.txt) | The named test works over IPv4. Test a second affected domain over HTTPS. |
| `curl -IsS --max-time 15 https://github.com/ \| head -n 1` | A successful HTTP status | HTTP/2 200 followed by a write error · [output](evidence/linux-after-web.txt) | The pipe closed early. Retry without head to separate an output problem from a connection problem. |
| `curl -sS -I --max-time 15 -o /dev/null -w '%{http_code}\n' https://github.com/` | Only the HTTP code | 200, no write error · [output](evidence/linux-after-https.txt) | A second affected name reaches a working HTTPS resource after reboot. |

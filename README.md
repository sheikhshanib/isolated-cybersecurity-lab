# # Isolated Cybersecurity Lab and Wireshark Traffic Analysis

I built a two-VM lab in VMware Workstation using Kali Linux and Ubuntu. I verified connectivity and checked default routes on both guests, captured ICMP traffic in Wireshark, and tested how Linux file permissions affect a separate user account.

## Objective and scope

The lab was limited to two VMs on the `192.168.77.0/24` subnet and a disposable test file on Ubuntu. I used the lab to verify guest-to-guest connectivity, document a baseline packet capture, and compare read access under file modes `600` and `644`. Snapshot recovery was an additional objective.

## Lab architecture

```mermaid
flowchart LR
    K["Kali Linux · 192.168.77.10/24"] --- L["VMware lab subnet · 192.168.77.0/24"]
    L --- U["Ubuntu · 192.168.77.20/24"]
```

| VM | Interface | IPv4 address | Role |
| --- | --- | --- | --- |
| Kali Linux | `eth0` | `192.168.77.10/24` | Network verification and packet capture |
| Ubuntu | `ens33` | `192.168.77.20/24` | Network verification and Linux permissions testing |

## 1. Network connectivity and routing

I used `ip -br addr show` to check interface addresses and state. I ran `ip -4 route show default` and `ip -6 route show default` on both guests, then sent four ping requests in each direction. I used `date -u` to record the terminal timestamps in UTC.

| Check | Observed result | Evidence |
| --- | --- | --- |
| Ubuntu to Kali | 4 of 4 replies, 0% packet loss | [Ubuntu network output](evidence/ubuntu-network.webp) |
| Kali to Ubuntu | 4 of 4 replies, 0% packet loss | [Kali network output](evidence/kali-network.webp) |
| Guest default routes | Both default-route commands returned empty output on both VMs | [Ubuntu output](evidence/ubuntu-network.webp), [Kali output](evidence/kali-network.webp) |

### Wireshark ICMP traffic analysis

**Test date:** 5 December 2026

I captured traffic on Kali's `eth0` interface while pinging Ubuntu. Wireshark recorded 13 packets in total. The `icmp` display filter showed eight packets: four Echo Requests from `192.168.77.10` to `192.168.77.20` and four Echo Replies in the opposite direction. Each request received a reply, confirming connectivity during the capture.

- [Filtered ICMP screenshot](evidence/wireshark-icmp.webp)
- [Unfiltered Wireshark screenshot](evidence/wireshark-unfiltered.webp)

## 2. Linux file permissions

On Ubuntu, I created `demo.txt`, changed its permissions with `chmod`, and verified the mode with `ls -l`. I ran `sudo -u cybertest -- cat demo.txt` under each mode to check whether a separate user could read the same file.

| Mode | Expected access | Observed result | Evidence |
| --- | --- | --- | --- |
| `600` (`-rw-------`) | The owner can read and write. Group and others have no access through the file mode. | The owner read the file. `cybertest` received `Permission denied`. | [Mode 600 test](evidence/ubuntu-permissions-600.webp) |
| `644` (`-rw-r--r--`) | The owner can read and write. Group and others can read. | `cybertest` successfully read `demo.txt`. | [Mode 644 test](evidence/ubuntu-permissions-644.webp) |

## 3. Snapshot recovery

On 5 December 2026, I restored Ubuntu to `Ubuntu - cyberlab baseline`.
After the restore, `snapshot-test-marker.txt` was absent. Ubuntu's
`ens33` interface retained `192.168.77.20/24`, and the IPv4 and IPv6
default-route checks returned no output.

The first ping attempt returned `Destination Host Unreachable`.
After starting Kali, I repeated the test at 09:02 UTC (14:32 IST).
Ubuntu received all four replies from `192.168.77.10`, with 0% packet loss.

[Post-restore verification](evidence/ubuntu-post-restore.webp)

## Limitations and improvements

- The default-route checks describe the guest routing state at the time of testing. Add screenshots of both VMware network adapter settings to document the connection type and any additional adapters.
- Add the snapshot name, restored VM, restore date, and dated network output from after the restore.

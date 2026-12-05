# Isolated Cybersecurity Lab

A two-VM lab built in VMware Workstation to practice private networking, Linux access control, and recovery from snapshots.

## Objective and scope

The goal was to let Kali Linux and Ubuntu communicate on a dedicated lab subnet and verify what a separate Linux user could read. The scope was limited to the two lab VMs and a disposable test file. The recovery objective was to restore a clean snapshot and repeat the network checks.

## Lab architecture

```mermaid
flowchart LR
    K["Kali Linux · 192.168.77.10/24"] --- L["VMware lab subnet · 192.168.77.0/24"]
    L --- U["Ubuntu · 192.168.77.20/24"]
```

| VM | Interface | IPv4 address | Role |
| --- | --- | --- | --- |
| Kali Linux | `eth0` | `192.168.77.10/24` | Network verification peer |
| Ubuntu | `ens33` | `192.168.77.20/24` | Network verification and Linux permissions testing |

## What I tested and why

### 1. Network connectivity and routing

I used `ip -br addr show` to check each guest's address and interface state. I ran `ip -4 route show default` and `ip -6 route show default` to look for default routes in each guest. I then sent four ICMP echo requests from each VM to the other to verify that the two guests could communicate on the lab subnet. I used `date -u` to record the terminal timestamps in UTC.

| Check | Observed result | Evidence |
| --- | --- | --- |
| Ubuntu to Kali | 4 of 4 replies, 0% packet loss | [Ubuntu network output](evidence/ubuntu-network.webp) |
| Kali to Ubuntu | 4 of 4 replies, 0% packet loss | [Kali network output](evidence/kali-network.webp) |
| Guest default routes | Both IPv4 and IPv6 default-route commands returned empty output on both VMs | [Ubuntu](evidence/ubuntu-network.webp) and [Kali](evidence/kali-network.webp) |

#### Wireshark ICMP traffic analysis

**Test date:** 5 December 2026

I captured traffic on Kali's `eth0` interface while pinging Ubuntu.
Wireshark captured 13 packets. The `icmp` display filter showed four
Echo Requests from Kali (`192.168.77.10`) to Ubuntu (`192.168.77.20`)
and four Echo Replies in the opposite direction. Every request
received a reply, confirming connectivity during the test.

- [Filtered ICMP screenshot](evidence/wireshark-icmp.webp)
- [Unfiltered Wireshark screenshot](evidence/wireshark-unfiltered.webp)
  
### 2. Linux file permissions

On Ubuntu, I created a test file named `demo.txt` and used a separate account named `cybertest` to verify read access. Testing with a second account demonstrates how the file mode affects an actual read attempt.

| Mode | Expected access | Observed result |
| --- | --- | --- |
| `600` | The owner can read and write. Group members and other users have no file permissions. | The owner read the file, and `cybertest` received `Permission denied`. |
| `644` | The owner can read and write. Group members and other users can read. | `cybertest` successfully read `demo.txt`. [View test output](evidence/ubuntu-permissions-644.webp) |

[Ubuntu permission test output for mode 600](evidence/ubuntu-permissions-600.webp)

### 3. Snapshot recovery

The recovery check consists of recording the baseline snapshots for both VMs, restoring one clean snapshot, and repeating the address, route, and ping checks. The current terminal captures show the network results. The snapshot name and restore sequence are still to be documented.

## Limitations and improvements

- The route output records what each guest reported at the time of testing. Capture both VMware adapter settings to verify how the lab network is attached and whether any additional adapters are enabled.
- Capture the Ubuntu read test under `644` to document the full permission comparison. Return the test file to `600` afterward.
- Add the snapshot names, the VM restored, and dated restore evidence. Record which network captures were taken after the restore.

# Network Reconnaissance Lab

> **Draft.** Items marked `TODO` are things the screenshots don't show. Fill them in or delete them.

## Overview

| | |
|---|---|
| Platform | TryHackMe (`TODO: room name`) |
| Attacker machine | Kali Linux, `192.168.64.5` |
| Target | Metasploitable, `192.168.64.4` |
| Tools | Nmap 7.99, Wireshark |
| Goal | Enumerate the target's open ports and services, then inspect the network traffic to see what an observer can read. |

## 1. Lab setup and connectivity troubleshooting

Both machines run as VMs in UTM on a Mac. At first Kali could not reach the target.

| Machine | Interface | Address at the time |
|---|---|---|
| Kali | `eth0` (`f6:e8:45:a0:2b:17`) | `192.168.65.2/24`, default gateway `192.168.65.1` |
| Metasploitable | `eth0` (`1e:de:d4:df:4d:30`) | `192.168.64.4/24` (no IPv4 address in one early `ifconfig`) |

The two VMs were on different subnets. What I tried:

- `ping -c 4 192.168.64.4` failed with 100% packet loss.
- `ip route` showed `192.168.64.0/24 via 192.168.65.1 dev eth0`. Pinging `192.168.64.0` (the network address, not a host) also failed.
- On Metasploitable, the DHCP client output shows a lease of `192.168.65.3` from `192.168.65.1` (DISCOVER, OFFER, REQUEST, ACK; renewal in 1588 seconds).
- From Kali, every probe to `192.168.65.3` failed:
  - `ping -c 5 192.168.65.3` got 100% loss.
  - `nmap -sn 192.168.65.3` (22:06 +0800) reported "Host seems down" with 0 hosts up.
  - `traceroute 192.168.65.3` printed `* * *` for all 30 hops.
- `sudo sysctl -w net.inet.ip.forwarding=1` on Kali failed with `cannot stat /proc/sys/net/inet/ip/forwarding`. That is the macOS/BSD sysctl name. On Linux the setting is `net.ipv4.ip_forward`.
- I also started adding a static route with `sudo ip route add 192.168.64.0/24 via 192.168.65.x`. The screenshot cuts off before the command finishes.

**Resolution:** `TODO: describe what finally made the VMs reachable (for example a UTM network-mode change).` Kali ended up at `192.168.64.5`, with the target at `192.168.64.4`. All the scans and captures below use those addresses.

## 2. Port and service scan with Nmap

### Default scan

```bash
nmap 192.168.64.4
```

Started at `2026-12-01 23:36 +0800`. The host is up (0.00060s latency). `Not shown: 977 closed tcp ports (reset)` means this scanned Nmap's default top 1000 ports, so 23 are open. The screenshot is cropped at port 3306, so I only list the ports it shows.

Without `-sV`, Nmap names each service from the port number alone. Some of those names are wrong:

| Port | Default scan says | `-sV` scan says |
|---|---|---|
| 445 | microsoft-ds | netbios-ssn (Samba smbd 3.X - 4.X) |
| 514 | shell | tcpwrapped |
| 1099 | rmiregistry | java-rmi (GNU Classpath grmiregistry) |
| 1524 | ingreslock | bindshell (Metasploitable root shell) |
| 2121 | ccproxy-ftp | ftp (ProFTPD 1.3.1) |

### Service-version scan

Started at `2026-12-02 00:33 +0800`.

```bash
# TODO: confirm the exact command you ran. Likely something like:
nmap -sV -p- 192.168.64.4
```

Evidence for a full-port scan: the output says `Not shown: 65505 closed tcp ports (reset)`, and several open ports are high-numbered (35127, 38898, 50860, 58299).

**Result:** the host is up (0.00039s latency). 30 ports are open, because 65535 minus 65505 closed is 30.

![Nmap output, ports 21–5432](images/nmap-results-upper-ports.png)

![Nmap output, ports 514–58299 and service info](images/nmap-results-lower-ports.png)

### Open ports

| Port | Service | Version / notes |
|---|---|---|
| 21/tcp | ftp | vsftpd 2.3.4 |
| 22/tcp | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 23/tcp | telnet | Linux telnetd |
| 25/tcp | smtp | Postfix smtpd |
| 53/tcp | domain | ISC BIND 9.4.2 |
| 80/tcp | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111/tcp | rpcbind | 2 (RPC #100000) |
| 139/tcp | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 445/tcp | netbios-ssn | Samba smbd 3.X - 4.X (workgroup: WORKGROUP) |
| 512/tcp | exec | netkit-rsh rexecd |
| 513/tcp | login | |
| 514/tcp | tcpwrapped | |
| 1099/tcp | java-rmi | GNU Classpath grmiregistry |
| 1524/tcp | bindshell | Metasploitable root shell |
| 2049/tcp | nfs | 2-4 (RPC #100003) |
| 2121/tcp | ftp | ProFTPD 1.3.1 |
| 3306/tcp | mysql | MySQL 5.0.51a-3ubuntu5 |
| 3632/tcp | distccd | distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4)) |
| 5432/tcp | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900/tcp | vnc | VNC (protocol 3.3) |
| 6000/tcp | X11 | (access denied) |
| 6667/tcp | irc | UnrealIRCd |
| 6697/tcp | irc | UnrealIRCd |
| 8009/tcp | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180/tcp | http | Apache Tomcat/Coyote JSP engine 1.1 |
| 8787/tcp | drb | Ruby DRb RMI (Ruby 1.8; path /usr/lib/ruby/1.8/drb) |
| 35127/tcp | status | 1 (RPC #100024) |
| 38898/tcp | java-rmi | GNU Classpath grmiregistry |
| 50860/tcp | mountd | 1-3 (RPC #100005) |
| 58299/tcp | nlockmgr | 1-4 (RPC #100021) |

### Host details

- MAC address: `1E:DE:D4:DF:4D:30` (vendor unknown to Nmap)
- Service Info: hosts `metasploitable.localdomain` and `irc.Metasploitable.LAN`; OS family Unix/Linux (`cpe:/o:linux:linux_kernel`)

### Observations

- The services and the `bindshell` entry on port 1524 identify the target as Metasploitable.
- Many of the services are cleartext or very old: telnet, FTP, rexec/rlogin, VNC 3.3, vsFTPd 2.3.4, UnrealIRCd, distccd.
- Port 1524 is labelled "Metasploitable root shell". This is a deliberately planted backdoor, so it is a lab-only finding.

## 3. Traffic analysis with Wireshark

While interacting with the FTP service on port 21, I captured traffic on `eth0` and filtered with:

```
ftp || telnet
```

The capture has 29 packets, and 12 match the filter (41.4%). Those 12 packets are all FTP, and none are Telnet.

![Wireshark filtered to ftp || telnet](images/wireshark-ftp-telnet-filter.png)

The FTP session between Kali (`192.168.64.5`) and the target (`192.168.64.4`):

| Direction | Packet | Content |
|---|---|---|
| Server → client | 8 | `220 (vsFTPd 2.3.4)` banner |
| Client → server | 12 | `USER msfadmin` |
| Server → client | 14 | `331 Please specify the password.` |
| Client → server | 16 | `PASS msfadmin` |
| Server → client | 18 | `230 Login successful.` |
| Client → server | 20 | `SYST` |
| Server → client | 22 | `215 UNIX Type: L8` |
| Client → server | 23 | `FEAT` |
| Server → client | 24 onward | `211-Features:` followed by EPRT, EPSV, MDTM, PASV, REST STREAM, SIZE, TVFS, UTF8, `211 End` |

### Credentials in cleartext

Packet 16 (source `192.168.64.5:46496`, destination port 21) holds the password. The FTP dissector shows `Request command: PASS` and `Request arg: msfadmin`. In the hex view the same bytes read `PASS msfadmin\r\n`.

![Packet 16 detail with hex bytes](images/wireshark-pass-packet-detail.webp)

Right-click → **Follow → TCP Stream** (`tcp.stream eq 0`) shows the whole login in one view. It covers 12 packets in 8 turns (4 client, 8 server), 225 bytes in total.

![Follow TCP Stream showing the full FTP login](images/wireshark-ftp-follow-stream.png)

## 4. Remote login with rlogin

The scan showed `512/exec`, `513/login` and `514/shell` open, which are the r-services. I tried `rlogin` as root:

```bash
rlogin -l root 192.168.64.4
```

- An earlier attempt against `192.168.99.131` (a wrong address) hung until I cancelled it with Ctrl-C.
- Against `192.168.64.4`, the login succeeded straight away. The banner reads `Linux metasploitable 2.6.24-16-server`, and the prompt is `root@metasploitable:~#`. No password prompt appears in the screenshot.
- This is probably a trust (`.rhosts` / `hosts.equiv`) misconfiguration on the target. I haven't confirmed that.

## Takeaways

- A version scan (`-sV`) reveals the exact software and version on each port. That is enough to look up known vulnerabilities for each service.
- FTP sends the username and password in plain text, so anyone who can capture the traffic can read them. Telnet has the same weakness. SFTP/SSH or FTPS avoids this.
- The banner (`220 (vsFTPd 2.3.4)`) is itself an information leak that tells an attacker which version to target.
- Wireshark display filters (`ftp || telnet`) and Follow TCP Stream quickly isolate a single session.
- Check that both machines are on the same subnet before scanning. A "host seems down" result can mean a routing problem rather than a firewall.
- The r-services (`rlogin`, `rsh`, `rexec`) trust source hosts instead of requiring passwords, so they should never be exposed.

## Notes

- All testing was done against a purpose-built vulnerable VM on an isolated lab network.
- The credentials `msfadmin:msfadmin` are the published defaults for Metasploitable, not real credentials.

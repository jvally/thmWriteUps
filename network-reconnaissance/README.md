# Network Reconnaissance Lab: Metasploitable 2

## Summary

I scanned and attacked a Metasploitable 2 VM from Kali Linux in a local, isolated lab. An Nmap scan found 30 open TCP ports, many running old or cleartext services. A Wireshark capture showed the FTP username and password in plain text. `rlogin` gave me a root shell on the target with no password prompt.

| Result | |
|---|---|
| Open TCP ports found | 30 |
| Credentials captured | `msfadmin:msfadmin` (FTP, cleartext) |
| Access gained | Root shell via `rlogin` |
| Findings | 6 (see [Findings](#findings)) |

## Scope and environment

| | |
|---|---|
| Target | Metasploitable 2, downloaded from the [Rapid7 documentation page](https://docs.rapid7.com/metasploit/metasploitable-2/), run as a VM in UTM on a Mac |
| Attacker | Kali Linux VM |
| Addresses | Kali `192.168.64.5`, target `192.168.64.4` |
| Tools | Nmap 7.99, Wireshark, rlogin |
| Scope | Authorized: a purpose-built vulnerable VM on an isolated lab network |

Getting the two VMs to talk to each other took some work. The details are in [Appendix A](#appendix-a-environment-troubleshooting).

## Methodology

1. **Service discovery:** a default Nmap scan, then a service-version scan.
2. **Traffic analysis:** capture an FTP login in Wireshark and inspect it.
3. **Access:** log in to the target over `rlogin`.

### 1. Service discovery with Nmap

#### Default scan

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

#### Service-version scan

Started at `2026-12-02 00:33 +0800`.

```bash
nmap -sV -p- -oN scan.txt 192.168.64.4
```

- `-sV` probes open ports to detect service names and versions.
- `-p-` scans all 65,535 ports instead of the default top 1000. The output confirms this: `Not shown: 65505 closed tcp ports (reset)`, and several open ports are high-numbered (35127, 38898, 50860, 58299).
- `-oN scan.txt` saves the results to `scan.txt` in normal text format.

The host is up (0.00039s latency). 30 ports are open, because 65535 minus 65505 closed is 30.

![Nmap output, ports 21–5432](images/nmap-results-upper-ports.png)

![Nmap output, ports 514–58299 and service info](images/nmap-results-lower-ports.png)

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

Host details:

- MAC address: `1E:DE:D4:DF:4D:30` (vendor unknown to Nmap)
- Service Info: hosts `metasploitable.localdomain` and `irc.Metasploitable.LAN`; OS family Unix/Linux (`cpe:/o:linux:linux_kernel`)

### 2. Traffic analysis with Wireshark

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

Packet 16 (source `192.168.64.5:46496`, destination port 21) holds the password. The FTP dissector shows `Request command: PASS` and `Request arg: msfadmin`. In the hex view the same bytes read `PASS msfadmin\r\n`.

![Packet 16 detail with hex bytes](images/wireshark-pass-packet-detail.webp)

Right-click → **Follow → TCP Stream** (`tcp.stream eq 0`) shows the whole login in one view. It covers 12 packets in 8 turns (4 client, 8 server), 225 bytes in total.

![Follow TCP Stream showing the full FTP login](images/wireshark-ftp-follow-stream.png)

### 3. Remote login with rlogin

The scan showed `512/exec`, `513/login` and `514/shell` open, which are the r-services. I tried `rlogin` as root:

```bash
rlogin -l root 192.168.64.4
```

- An earlier attempt against `192.168.99.131` (a wrong address) hung until I cancelled it with Ctrl-C.
- Against `192.168.64.4`, the login succeeded straight away. The banner reads `Linux metasploitable 2.6.24-16-server`, and the prompt is `root@metasploitable:~#`. No password prompt appears in the screenshot.
- This is probably a trust (`.rhosts` / `hosts.equiv`) misconfiguration on the target. I haven't confirmed that.

## Findings

Severity is my own assessment for a real-world host. In this lab the exposure is intentional.

| ID | Finding | Severity | Evidence |
|---|---|---|---|
| F1 | Root login over `rlogin` without a password | Critical | `rlogin -l root` gave a root prompt |
| F2 | Backdoor root shell service on port 1524 | Critical | Nmap `-sV` reports `bindshell: Metasploitable root shell`. I did not connect to it. |
| F3 | FTP credentials sent in cleartext | High | Packet 16 holds `PASS msfadmin` |
| F4 | Old software versions exposed | High | Nmap `-sV` versions, such as vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, MySQL 5.0.51a. I did not test them for vulnerabilities. |
| F5 | Cleartext remote-access services enabled | High | Telnet (23) and the r-services (512–514) are open |
| F6 | Large attack surface and banner disclosure | Medium | 30 open ports, including NFS, MySQL, PostgreSQL, VNC and X11. Service banners reveal exact versions. |

## Remediation

| ID | Fix |
|---|---|
| F1 | Disable `rlogin`/`rsh`/`rexec`. Remove `.rhosts` and `hosts.equiv` trust. Use SSH with key-based login. |
| F2 | Find the process listening on port 1524 and remove it. Rebuild the host if the cause is unclear. |
| F3 | Replace FTP with SFTP or FTPS. Never reuse a password that travels over a cleartext protocol. |
| F4 | Patch or upgrade each service, or retire it. Use supported OS and software versions. |
| F5 | Disable Telnet and the r-services. Use SSH. |
| F6 | Close ports that aren't needed. Restrict the rest with a firewall. Hide or shorten service banners. |

## Lessons learned

- A version scan (`-sV`) shows the exact software on each port, which is enough to look up known vulnerabilities for each service. A default scan only guesses the service from the port number.
- FTP and Telnet send credentials in plain text, so anyone who can capture the traffic can read them.
- Wireshark display filters (`ftp || telnet`) and Follow TCP Stream isolate a single session quickly.
- The r-services trust source hosts instead of requiring passwords, so they should never be exposed.
- Check that both machines are on the same subnet before scanning. A "host seems down" result can mean a routing problem rather than a firewall.

## Appendix A: Environment troubleshooting

I had trouble getting the VMs to reach each other. My original VM wasn't QEMU-enabled, and macOS by default put the two VMs on different subnets.

| Machine | Interface | Address at the time |
|---|---|---|
| Kali | `eth0` (`f6:e8:45:a0:2b:17`) | `192.168.65.2/24`, default gateway `192.168.65.1` |
| Metasploitable | `eth0` (`1e:de:d4:df:4d:30`) | `192.168.64.4/24` (no IPv4 address in one early `ifconfig`) |

### Attempt 1: routing and port forwarding

I expected port forwarding and a static route to bridge the two subnets. The screenshots show that it didn't work:

- `ping -c 4 192.168.64.4` failed with 100% packet loss.
- `ip route` showed `192.168.64.0/24 via 192.168.65.1 dev eth0`. Pinging `192.168.64.0` (the network address, not a host) also failed.
- On Metasploitable, the DHCP client output shows a lease of `192.168.65.3` from `192.168.65.1` (DISCOVER, OFFER, REQUEST, ACK; renewal in 1588 seconds).
- From Kali, every probe to `192.168.65.3` failed:
  - `ping -c 5 192.168.65.3` got 100% loss.
  - `nmap -sn 192.168.65.3` (22:06 +0800) reported "Host seems down" with 0 hosts up.
  - `traceroute 192.168.65.3` printed `* * *` for all 30 hops.
- `sudo sysctl -w net.inet.ip.forwarding=1` on Kali failed with `cannot stat /proc/sys/net/inet/ip/forwarding`. That is the macOS/BSD sysctl name. On Linux the setting is `net.ipv4.ip_forward`.
- I also started adding a static route with `sudo ip route add 192.168.64.0/24 via 192.168.65.x`. The screenshot cuts off before the command finishes.

### Why it failed

After some digging, I concluded that the most likely cause was rules that drop packets between the two subnets. I didn't confirm this.

### Attempt 2: copy the VM data into a new QEMU-enabled VM

Because of the dropped packets, I had to rebuild the target VM. The original wasn't QEMU-enabled, so I switched to QEMU:

1. I copied the original VM's data file (its disk) so my data would be kept.
2. I created a new UTM VM with QEMU enabled and used the copied disk for it.
3. The new VM had no IPv4 address. `ifconfig` showed only an IPv6 address on `eth0`.
4. I needed to renew the DHCP lease. `sudo dhclient eth0` didn't work on the old distro, so I used NetworkManager to disconnect and reconnect the interface instead:

   ```bash
   sudo nmcli device disconnect eth0
   sudo nmcli device connect eth0
   ```

   The DHCP output in the screenshot shows the full exchange (DISCOVER, OFFER, REQUEST, ACK) and a lease of `192.168.65.3` from `192.168.65.1`.

Rebuilding the VM also let me put my subnetting and port-forwarding knowledge into practice, even though that part didn't work.

### Attempt 3: other methods from the Rapid7 documentation

I also used the [Metasploitable 2 documentation](https://docs.rapid7.com/metasploit/metasploitable-2/) to try other approaches. One was the base `nmap` command, which I used for the scans above.

### Resolution

After I set up the new QEMU-enabled VM and ran the DHCP command, both VMs ended up on the same subnet: Kali at `192.168.64.5` and the target at `192.168.64.4`. All the scans and captures above use those addresses.

## References

- [Metasploitable 2, Rapid7 documentation](https://docs.rapid7.com/metasploit/metasploitable-2/)

## Notes

- The credentials `msfadmin:msfadmin` are the published defaults for Metasploitable, not real credentials.

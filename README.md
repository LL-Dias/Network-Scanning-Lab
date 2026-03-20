# Network Scanning Lab

## Description
This project demonstrates a network scanning lab using Kali Linux as the attacker machine and Metasploitable2 as the target.

The objective is to simulate the reconnaissance phase of a penetration test by identifying active hosts and enumerating services using Nmap.

---

## Environment

- Attacker: Kali Linux
- Target: Metasploitable2
- Virtualization: VirtualBox
- Network: Host-Only Adapter (vboxnet0)

---

## Network Configuration

Both virtual machines were configured using a Host-Only network:

- Network Mode: Host-Only Adapter
- Interface: vboxnet0

This setup allows communication between the machines in an isolated environment.

---

## Scanning Process

The following command was executed from the attacker machine: 

```bash
nmap -sV -sC 192.168.56.101
```

---

## Results

```bash
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu))
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn Samba smbd
445/tcp  open  netbios-ssn Samba smbd 3.0.20
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login       rlogind
514/tcp  open  shell       rshd
1099/tcp open  java-rmi
1524/tcp open  bindshell
2049/tcp open  nfs
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a
5432/tcp open  postgresql  PostgreSQL
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13
8180/tcp open  http        Apache Tomcat
```

---

## Analysis

The scan identified multiple open ports and services running on the target machine, indicating a highly vulnerable system.

Key findings:

- FTP (21) with vsftpd 2.3.4 → Known backdoor vulnerability
- Telnet (23) → Insecure remote access protocol
- SMB (139/445) → Potential for exploitation via Samba vulnerabilities
- HTTP (80) → Web server that may contain vulnerable applications
- MySQL (3306) → Database service exposed
- Tomcat (8180) → Java web server, often misconfigured
- Bindshell (1524) → Direct root shell access (critical vulnerability)

The presence of multiple outdated services increases the attack surface significantly.

---

## Objective

- Understand network scanning techniques
- Identify active services on a target
- Simulate reconnaissance phase of a pentest

---

## Next Steps

- Perform deeper enumeration on exposed services
- Identify known vulnerabilities (CVEs)
- Exploit services using tools like Metasploit
- Gain initial access to the system

---

## Tools Used

- Nmap
- Kali Linux
- Metasploitable2
- VirtualBox

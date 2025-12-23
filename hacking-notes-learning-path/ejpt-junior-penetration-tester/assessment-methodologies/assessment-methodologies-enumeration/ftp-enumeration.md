# FTP Enumeration

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine will be accessible at **demo.ine.local**.

**Objective:** Your task is to perform FTP enumeration with Metasploit.

## Tools

The best tools for this lab are:

* Metasploit Framework
* FTP client

## Writeup

```sh
ping -c 1 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (429).png" alt=""><figcaption></figcaption></figure>

```sh
nmap -p- -sSVC --min-rate 7000 -n -Pn demo.ine.local -vvv
```

<figure><img src="../../../../.gitbook/assets/image (430).png" alt=""><figcaption></figcaption></figure>

```sh
msfconsole
```

<figure><img src="../../../../.gitbook/assets/image (431).png" alt=""><figcaption></figcaption></figure>

```sh
search auxiliary/scanner/ftp/
```

<figure><img src="../../../../.gitbook/assets/image (432).png" alt=""><figcaption></figcaption></figure>

```sh
use auxiliary/scanner/ftp/ftp_version 
```

<figure><img src="../../../../.gitbook/assets/image (433).png" alt=""><figcaption></figcaption></figure>

```sh
set rhosts demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (434).png" alt=""><figcaption></figcaption></figure>

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (435).png" alt=""><figcaption></figcaption></figure>

```sh
use auxiliary/scanner/ftp/ftp_login
```

<figure><img src="../../../../.gitbook/assets/image (436).png" alt=""><figcaption></figcaption></figure>

```sh
set rhosts demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (437).png" alt=""><figcaption></figcaption></figure>

```sh
set USER_FILE /usr/share/wordlists/metasploit/common_users.txt
```

<figure><img src="../../../../.gitbook/assets/image (439).png" alt=""><figcaption></figcaption></figure>

```sh
set PASS_FILE /usr/share/wordlists/metasploit/unix_passwords.txt
```

<figure><img src="../../../../.gitbook/assets/image (441).png" alt=""><figcaption></figcaption></figure>

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (442).png" alt=""><figcaption></figcaption></figure>

```sh
ftp demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (444).png" alt=""><figcaption></figcaption></figure>

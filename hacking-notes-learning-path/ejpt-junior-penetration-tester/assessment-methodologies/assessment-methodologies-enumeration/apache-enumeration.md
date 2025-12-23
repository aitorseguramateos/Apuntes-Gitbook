# Apache Enumeration

## Lab Environment

In this lab environment, you will be provided with GUI access to a Kali machine. The target machine will be accessible at "victim-1".

**Objective:** Run the following auxiliary modules against the target (victim-1):

* auxiliary/scanner/http/apache\_userdir\_enum
* auxiliary/scanner/http/brute\_dirs
* auxiliary/scanner/http/dir\_scanner
* auxiliary/scanner/http/dir\_listing
* auxiliary/scanner/http/http\_put
* auxiliary/scanner/http/files\_dir
* auxiliary/scanner/http/http\_login
* auxiliary/scanner/http/http\_header
* auxiliary/scanner/http/http\_version
* auxiliary/scanner/http/robots\_txt

## Tools:

* Metasploit Framework

## Writeup

```sh
msfconsole
```

```sh
workspace -a HTTP_SCAN
```

```sh
set RHOSTS victim-1
```

### auxiliary/scanner/http/apache\_userdir\_enum

```sh
use auxiliary/scanner/http/apache_userdir_enum
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (155).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/brute\_dirs

```sh
use auxiliary/scanner/http/brute_dirs
```

```sh
set PATH /usr/share/wordlists/dirb/common.txt
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (157).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/dir\_scanner

```sh
use auxiliary/scanner/http/dir_scanner
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (158).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/dir\_listing

```sh
use auxiliary/scanner/http/dir_listing
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (159).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/http\_put

```sh
use auxiliary/scanner/http/http_put
```

```sh
set PATH /data/
```

```sh
set FILENAME test.txt
```

```sh
set DATA "test"
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (160).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/files\_dir

```sh
use auxiliary/scanner/http/files_dir
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (161).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/http\_login

```sh
use auxiliary/scanner/http/http_login
```

```sh
set AUTH_URI /secure/
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (162).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (163).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/http\_header

```sh
use auxiliary/scanner/http/http_header
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (164).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/http\_version

```sh
use auxiliary/scanner/http/http_version
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (165).png" alt=""><figcaption></figcaption></figure>

### auxiliary/scanner/http/robots\_txt

```sh
use auxiliary/scanner/http/robots_txt
```

```sh
run
```

<figure><img src="../../../../.gitbook/assets/image (445).png" alt=""><figcaption></figcaption></figure>

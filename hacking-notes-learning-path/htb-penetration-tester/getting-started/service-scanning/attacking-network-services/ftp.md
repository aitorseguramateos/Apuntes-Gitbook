# FTP

Este es un protocolo estándar y este servicio suele contener datos intersantes. Con un escaneo `Nmap` del puerto predeterminado para FTP (21) revela la instalación del la versión correspondiente. Además también informa si la autentificación anónima está habilitada o no.

```sh
sudo nmap -sV -sC -p 21 <host>
```

Para conectarse por FTP es tan sencillo como:

```sh
ftp <host>
```

Para moverse de directorios es como en linux y windows. Puedes hacerlo con `ls` o `dir`.

# Captura de banners

La captura de banners es una técnica útil para identificar rápidamente un servicio. A menudo, un servició intentará identificarse mostrando un banner al iniciarse una conexión.&#x20;

## Nmap

```sh
sudo nmap -sV --script=banner <host>
```

## Netcat

```sh
nc -nv <host> <port>
```

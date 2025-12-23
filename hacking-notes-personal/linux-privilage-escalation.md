# Linux Privilage Escalation

## Herramientas automatizadas para recolectar información

### LinPEASS

{% embed url="https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS" %}

### LinuxExploitSuggester

{% embed url="https://github.com/The-Z-Labs/linux-exploit-suggester" %}

## Permisos de Sudo

```sh
sudo -l
```

## Permisos de SUID

```sh
find / -perm -4000 2>/dev/null
```

## Permisos de Capabilities

```sh
getcap -r 2>/dev/null
```

## Vulnerabilidades comunes

## Pkexec (SUID) --> PwnKit (CVE-2021.4034)

{% embed url="https://github.com/ly4k/PwnKit" %}

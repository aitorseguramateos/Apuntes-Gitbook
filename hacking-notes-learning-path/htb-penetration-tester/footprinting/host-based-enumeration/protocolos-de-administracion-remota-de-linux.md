# Protocolos de administración remota de Linux

En el mundo de las distribuciones Linux, existen muchas maneras de administrar servidores de forma remota. Por ejemplo, imaginemos que estamos en una de varias ubicaciones y uno de nuestros empleados, que acaba de visitar a un cliente en otra ciudad, necesita nuestra ayuda debido a un error que no puede resolver. En la mayoría de los casos, solucionar problemas de forma eficiente parecerá difícil por teléfono, por lo que es beneficioso saber cómo acceder al sistema remoto para administrarlo.

Estas aplicaciones y servicios se encuentran en casi todos los servidores de la red pública. Esto ahorra tiempo, ya que no es necesario estar físicamente en el servidor y el entorno de trabajo se mantiene igual. Estos protocolos y aplicaciones para la gestión remota de sistemas son un objetivo prometedor por estas razones. Si la configuración es incorrecta, nosotros, como expertos en pruebas de penetración, podemos incluso acceder rápidamente al sistema remoto. Por lo tanto, es importante familiarizarse con los protocolos, servidores y aplicaciones más importantes para este fin.

## SSH

[Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell) ( `SSH`) permite que dos ordenadores establezcan una conexión cifrada y directa dentro de una red posiblemente insegura en el puerto estándar `TCP 22`. Esto es necesario para evitar que terceros intercepten el flujo de datos y, por lo tanto, datos confidenciales. El servidor SSH también puede configurarse para permitir conexiones únicamente de clientes específicos. Una ventaja de SSH es que el protocolo funciona en todos los sistemas operativos comunes. Al ser originalmente una aplicación Unix, también se implementa de forma nativa en todas las distribuciones de Linux y macOS. SSH también se puede usar en Windows, siempre que se instale un programa adecuado. El conocido servidor [OpenBSD SSH](https://www.openssh.com/) ( `OpenSSH`) en distribuciones de Linux es una bifurcación de código abierto del `SSH`servidor original y comercial de SSH Communication Security. Por consiguiente, existen dos protocolos en competencia: `SSH-1`y `SSH-2`.

`SSH-2`, también conocido como SSH versión 2, es un protocolo más avanzado que SSH versión 1 en cuanto a cifrado, velocidad, estabilidad y seguridad. Por ejemplo, `SSH-1`es vulnerable a `MITM`ataques, a diferencia de SSH-2.

Imaginemos que queremos administrar un host remoto. Esto se puede hacer mediante la línea de comandos o la interfaz gráfica de usuario. Además, también podemos usar el protocolo SSH para enviar comandos al sistema deseado, transferir archivos o realizar redireccionamiento de puertos. Por lo tanto, necesitamos conectarnos a él mediante el protocolo SSH y autenticarnos. En total, OpenSSH ofrece seis métodos de autenticación diferentes:

1. Autenticación de contraseña
2. Autenticación de clave pública
3. Autenticación basada en host
4. Autenticación del teclado
5. Autenticación de desafío-respuesta
6. Autenticación GSSAPI

Analizaremos con más detalle uno de los métodos de autenticación más utilizados. Además, [aquí](https://www.golinuxcloud.com/openssh-authentication-methods-sshd-config/) podemos aprender más sobre otros métodos de autenticación, entre otros.

### Autenticación de claves pública

En un primer paso, el servidor y el cliente SSH se autentican mutuamente. El servidor envía un certificado al cliente para verificar que es el servidor correcto. Solo al establecerse el contacto existe el riesgo de que un tercero se interponga entre ambos participantes e intercepte la conexión. Dado que el certificado también está cifrado, es infalible. Una vez que el cliente conoce el certificado correcto, nadie más puede intentar contactar a través del servidor correspondiente.

Tras la autenticación del servidor, el cliente también debe demostrar al servidor que tiene autorización de acceso. No obstante, el servidor SSH ya posee el valor hash cifrado de la contraseña establecida para el usuario deseado. Por lo tanto, los usuarios deben introducir la contraseña cada vez que inician sesión en otro servidor. Por este motivo, una alternativa para la autenticación del lado del cliente es el uso de un par de claves pública y privada.

La clave privada se crea individualmente para el ordenador del usuario y se protege con una frase de contraseña más larga que una contraseña convencional. La clave privada se almacena exclusivamente en nuestro ordenador y siempre permanece secreta. Si queremos establecer una conexión SSH, primero introducimos la frase de contraseña y, de este modo, accedemos a la clave privada.

Las claves públicas también se almacenan en el servidor. El servidor crea un problema criptográfico con la clave pública del cliente y se la envía. El cliente, a su vez, descifra el problema con su propia clave privada, envía la solución e informa al servidor de que puede establecer una conexión legítima. Durante una sesión, los usuarios solo necesitan introducir la contraseña una vez para conectarse a cualquier número de servidores. Al finalizar la sesión, los usuarios cierran sesión en sus equipos locales, lo que garantiza que ningún tercero que tenga acceso físico al equipo local pueda conectarse al servidor.

## Configuración predeterminada

A pesar de que el protocolo SSH es uno de los más seguros disponibles actualmente, algunas configuraciones incorrectas pueden hacer que el servidor SSH sea vulnerable a ataques fáciles de ejecutar. Analicemos las siguientes configuraciones:

<table data-header-hidden><thead><tr><th width="244.66668701171875"></th><th></th></tr></thead><tbody><tr><td><strong>Configuración</strong></td><td><strong>Descripción</strong></td></tr><tr><td>PasswordAuthentication yes</td><td>Permite la autenticación basada en contraseña.</td></tr><tr><td>PermitEmptyPasswords yes</td><td>Permite el uso de contraseñas vacías.</td></tr><tr><td>PermitRootLogin yes</td><td>Permite iniciar sesión como usuario root.</td></tr><tr><td>Protocol 1</td><td>Utiliza una versión obsoleta de cifrado.</td></tr><tr><td>X11Forwarding yes</td><td>Permite el reenvío X11 para aplicaciones GUI.</td></tr><tr><td>AllowTcpForwarding yes</td><td>Permite el reenvío de puertos TCP.</td></tr><tr><td>PermitTunnel</td><td>Permite la tunelización.</td></tr><tr><td>DebianBanner yes</td><td>Muestra un banner específico al iniciar sesión.</td></tr></tbody></table>

Permitir la autenticación de contraseñas nos permite forzar la búsqueda de posibles contraseñas en un nombre de usuario conocido. Existen diversos métodos para adivinar las contraseñas de los usuarios. Para ello, `patterns`se suelen emplear métodos específicos para mutar las contraseñas más comunes y, curiosamente, corregirlas. Esto se debe a que los humanos somos perezosos y no queremos recordar contraseñas complejas. Por lo tanto, creamos contraseñas fáciles de recordar, lo que lleva a que, por ejemplo, solo se añadan números o caracteres al final. Creyendo que la contraseña es segura, utilizamos los patrones mencionados para adivinar con precisión dichos ajustes. Sin embargo, existen algunas instrucciones y [guías de refuerzo para reforzar nuestros servidores SSH.](https://www.ssh-audit.com/hardening_guides.html)

## Footprinting del servicio

Una de las herramientas que podemos usar para identificar el servidor SSH es [ssh-audit](https://github.com/jtesta/ssh-audit) . Esta herramienta verifica la configuración del cliente y del servidor, y muestra información general, así como los algoritmos de cifrado que aún utilizan el cliente y el servidor. Por supuesto, esto podría explotarse posteriormente atacando el servidor o el cliente a nivel críptico.

### Auditoría SSH

```sh
git clone https://github.com/jtesta/ssh-audit.git && cd ssh-audit
```

```sh
./ssh-audit.py <ip>
```

Lo primero que vemos en las primeras líneas del resultado es el banner que revela la versión del servidor OpenSSH. Las versiones anteriores presentaban vulnerabilidades, como [CVE-2020-14145](https://www.cvedetails.com/cve/CVE-2020-14145/) , que permitían al atacante realizar una intervención de intermediario (Man-in-the-Middle) y atacar el intento de conexión inicial. El resultado detallado de la configuración de la conexión con el servidor OpenSSH también suele proporcionar información importante, como los métodos de autenticación que puede utilizar el servidor.

### Cambiar el método de autenticación

```sh
ssh -v <user>@<ip>
```

Para posibles ataques de fuerza bruta, podemos especificar el método de autenticación con la opción de cliente SSH `PreferredAuthentications`.

```sh
ssh -v <user>@<ip> -o PreferredAuthentications=password
```

Incluso con este servicio obvio y seguro, recomendamos configurar nuestro propio servidor OpenSSH en nuestra VM, experimentar con él y familiarizarnos con las diferentes configuraciones y opciones.

Durante nuestras pruebas de penetración, podemos encontrar varios banners para el servidor SSH. Por defecto, los banners empiezan con la versión del protocolo aplicable y luego con la versión del propio servidor. Por ejemplo, con \[nombre del servidor `SSH-1.99-OpenSSH_3.9p1`], sabemos que podemos usar las versiones de protocolo SSH-1 y SSH-2, y estamos trabajando con la versión 3.9p1 del servidor OpenSSH. Por otro lado, con un banner con \[nombre del servidor] `SSH-2.0-OpenSSH_8.2p1`, estamos trabajando con la versión 8.2p1 de OpenSSH, que solo acepta la versión SSH-2.

## Rsync

[Rsync](https://linux.die.net/man/1/rsync) es una herramienta rápida y eficiente para copiar archivos local y remotamente. Permite copiar archivos localmente en una máquina y desde/hacia hosts remotos. Es muy versátil y reconocido por su algoritmo de transferencia delta. Este algoritmo reduce la cantidad de datos transmitidos por la red cuando ya existe una versión del archivo en el host de destino. Esto se logra enviando únicamente las diferencias entre los archivos de origen y la versión anterior que reside en el servidor de destino. Se utiliza a menudo para copias de seguridad y duplicación. Encuentra los archivos que deben transferirse examinando los archivos que han cambiado de tamaño o la fecha de su última modificación. Por defecto, utiliza el puerto `873`y puede configurarse para usar SSH para transferencias seguras de archivos, apoyándose en una conexión de servidor SSH establecida.

Esta [guía](https://book.hacktricks.xyz/network-services-pentesting/873-pentesting-rsync) explica algunas de las formas en que se puede abusar de Rsync, especialmente al listar el contenido de una carpeta compartida en un servidor objetivo y recuperar archivos. Esto a veces puede hacerse sin autenticación. En otras ocasiones, necesitaremos credenciales. Si encuentra credenciales durante una prueba de penetración y se encuentra con Rsync en un host interno (o externo), siempre conviene comprobar si se reutilizan las contraseñas, ya que podría extraer archivos confidenciales que podrían utilizarse para obtener acceso remoto al objetivo.

Hagamos un breve análisis de huellas. Vemos que Rsync está en uso mediante el protocolo 31.

### Escaneando para Rsync

```sh
sudo nmap -sV -p 873 <ip>
```

### En busca de acciones accesibles

A continuación podemos probar un poco el servicio para ver a qué podemos acceder.

```sh
nc -nv <ip> 873
```

### Enumeración de una acción abierta

```sh
rsync -av --list-only rsync://<ip>/dev
```

En el resultado anterior, podemos ver algunos archivos interesantes que merece la pena descargar para investigar más a fondo. También podemos ver que se puede acceder a un directorio que probablemente contenga claves SSH. Desde aquí, podríamos sincronizar todos los archivos con nuestro host de ataque con el comando `rsync -av rsync://127.0.0.1/dev`. Si Rsync está configurado para usar SSH para transferir archivos, podríamos modificar nuestros comandos para incluir la `-e ssh`bandera, o `-e "ssh -p2222"`si se usa un puerto no estándar para SSH. Esta [guía](https://phoenixnap.com/kb/how-to-rsync-over-ssh) es útil para comprender la sintaxis para usar Rsync sobre SSH.

## Servicios R

Los R-Services son un conjunto de servicios alojados para permitir el acceso remoto o la emisión de comandos entre hosts Unix a través de TCP/IP. Inicialmente desarrollados por el Grupo de Investigación de Sistemas Informáticos ( `CSRG`) de la Universidad de California, Berkeley, `r-services`fueron el estándar de facto para el acceso remoto entre sistemas operativos Unix hasta que fueron reemplazados por los `SSH`protocolos y comandos Secure Shell ( ) debido a sus vulnerabilidades de seguridad inherentes. Al igual que `telnet`, los R-Services transmiten información del cliente al servidor (y viceversa) a través de la red sin cifrar, lo que permite a los atacantes interceptar el tráfico de red (contraseñas, información de inicio de sesión, etc.) mediante ataques de intermediario ( `MITM`).

`R-services`Abarcan los puertos `512`, `513`, y `514`y solo son accesibles mediante un conjunto de programas conocido como `r-commands`. Se utilizan con mayor frecuencia en sistemas operativos comerciales como Solaris, HP-UX y AIX. Aunque son menos comunes hoy en día, los encontramos ocasionalmente durante nuestras pruebas de penetración internas, por lo que conviene comprender cómo abordarlos.

La suite [de comandos R](https://en.wikipedia.org/wiki/Berkeley_r-commands) consta de los siguientes programas:

* rcp ( `remote copy`)
* rexec ( `remote execution`)
* rlogin ( `remote login`)
* rsh ( `remote shell`)
* rstat
* tiempo de interrupción
* rwho ( `remote who`)

Cada comando tiene su funcionalidad; sin embargo, solo cubriremos los más utilizados `r-commands`. La siguiente tabla ofrece un resumen rápido de los comandos más utilizados, incluyendo el daemon de servicio con el que interactúan, el puerto y el método de transporte a través del cual se puede acceder, y una breve descripción de cada uno.

<table data-header-hidden><thead><tr><th width="96"></th><th width="110.3333740234375"></th><th width="108"></th><th width="118.33331298828125"></th><th></th></tr></thead><tbody><tr><td><strong>Dominio</strong></td><td><strong>Demonio de servicio</strong></td><td><strong>Puerto</strong></td><td><strong>Protocolo de transporte</strong></td><td><strong>Descripción</strong></td></tr><tr><td>rcp</td><td>rshd</td><td>514</td><td>TCP</td><td>Copiar un archivo o directorio bidireccionalmente del sistema local al sistema remoto (o viceversa) o de un sistema remoto a otro. Funciona como el <code>cp</code>comando en Linux, pero proporciona <code>no warning to the user for overwriting existing files on a system</code>.</td></tr><tr><td>rsh</td><td>rshd</td><td>514</td><td>TCP</td><td>Abre un shell en una máquina remota sin iniciar sesión. La validación se basa en las entradas de confianza de los archivos <code>/etc/hosts.equiv</code>y .<code>.rhosts</code></td></tr><tr><td>rexec</td><td>rexecd</td><td>512</td><td>TCP</td><td>Permite al usuario ejecutar comandos de shell en una máquina remota. Requiere autenticación mediante <code>username</code>un <code>password</code>socket de red no cifrado. La autenticación se invalida mediante las entradas de confianza en los archivos <code>/etc/hosts.equiv</code>y <code>.rhosts</code>.</td></tr><tr><td>rlogin</td><td>rlogind</td><td>513</td><td>TCP</td><td>Permite a un usuario iniciar sesión en un host remoto a través de la red. Funciona de forma similar, <code>telnet</code>pero solo se puede conectar a hosts tipo Unix. La autenticación se invalida mediante las entradas de confianza en los archivos <code>/etc/hosts.equiv</code>y <code>.rhosts</code>.</td></tr></tbody></table>

El archivo /etc/hosts.equiv contiene una lista de hosts de confianza y se utiliza para otorgar acceso a otros sistemas de la red. Cuando los usuarios de uno de estos hosts intentan acceder al sistema, se les concede acceso automáticamente sin necesidad de autenticación adicional.

### /etc/hosts.equiv

```sh
cat /etc/hosts.equiv
```

Ahora que tenemos un conocimiento básico de `r-commands`, hagamos un seguimiento rápido utilizando `Nmap`para determinar si todos los puertos necesarios están abiertos.

### Escaneo de servicios R

```sh
sudo nmap -sV -p 512,513,514 <ip>
```

### Control de acceso y relaciones de confianza

La principal preocupación de `r-services`, y una de las principales razones por las que `SSH`se introdujo para reemplazarlo, son los problemas inherentes al control de acceso de estos protocolos. Los servicios R se basan en información confiable enviada desde el cliente remoto al equipo host en el que intentan autenticarse. De forma predeterminada, estos servicios utilizan [Módulos de Autenticación Conectables (PAM)](https://debathena.mit.edu/trac/wiki/PAM) para la autenticación de usuarios en un sistema remoto; sin embargo, también omiten esta autenticación mediante los archivos `/etc/hosts.equiv`y `.rhosts`del sistema. Los archivos `hosts.equiv`y `.rhosts`contienen una lista de hosts ( `IPs`o `Hostnames`) y usuarios que están `trusted`junto al host local cuando se intenta conectar mediante `r-commands`. Las entradas de cualquiera de los archivos pueden tener un aspecto similar al siguiente:

Nota: El `hosts.equiv`archivo se reconoce como la configuración global con respecto a todos los usuarios de un sistema, mientras que `.rhosts`proporciona una configuración por usuario.

### Archivo .rhosts de muestra

```sh
cat .rhosts
```

```bash

htb-student     10.0.17.5
+               10.0.17.10
+               +
```

Como podemos ver en este ejemplo, ambos archivos siguen la sintaxis específica de los pares `<username> <ip address>`\`or\` `<username> <hostname>`. Además, el `+`modificador puede usarse dentro de estos archivos como comodín para especificar cualquier cosa. En este ejemplo, el `+`modificador permite a cualquier usuario externo acceder a los comandos \`r\` desde la `htb-student`cuenta de usuario a través del host con la dirección IP \` `10.0.17.10`.

Las configuraciones incorrectas en cualquiera de estos archivos pueden permitir que un atacante se autentique como otro usuario sin credenciales, con el potencial de ejecutar código. Ahora que comprendemos cómo podemos abusar de las configuraciones incorrectas en estos archivos, intentemos iniciar sesión en un host objetivo usando `rlogin`.

### Iniciar sesión con Rlogin

```sh
rlogin <ip> -l <user>
```

Hemos iniciado sesión correctamente con la `htb-student`cuenta en el host remoto debido a las configuraciones incorrectas en el `.rhosts`archivo. Una vez iniciada la sesión, también podemos abusar del `rwho`comando para listar todas las sesiones interactivas en la red local enviando solicitudes al puerto UDP 513.

### Listado de usuarios autenticados mediante Rwho

```sh
rwho
```

A partir de esta información, podemos ver que el `htb-student`usuario está actualmente autenticado en el `workstn01`host, mientras que el `root`usuario está autenticado en el `web01`host. Podemos aprovechar esto al identificar posibles nombres de usuario para futuros ataques a hosts en la red. Sin embargo, el `rwho`demonio difunde periódicamente información sobre los usuarios conectados, por lo que podría ser útil supervisar el tráfico de red.

### Listado de usuarios autenticados mediante Rusers

Para proporcionar información adicional junto con \[nombre de usuario] `rwho`, podemos ejecutar el `rusers`comando. Esto nos proporcionará un registro más detallado de todos los usuarios conectados a la red, incluyendo información como el nombre de usuario, el nombre de host de la máquina a la que se accede, el TTY al que el usuario ha iniciado sesión, la fecha y hora de inicio de sesión, el tiempo transcurrido desde que el usuario escribió y el host remoto desde el que inició sesión (si corresponde).

```sh
rusers -al <ip>
```

Como podemos ver, los servicios R se usan con menos frecuencia hoy en día debido a sus vulnerabilidades de seguridad inherentes y a la disponibilidad de protocolos más seguros como SSH. Para ser un profesional integral en seguridad de la información, es necesario tener un conocimiento amplio y profundo de diversos sistemas, aplicaciones, protocolos, etc. Por lo tanto, guarde este conocimiento sobre los servicios R, ya que nunca se sabe cuándo puede encontrarse con ellos.

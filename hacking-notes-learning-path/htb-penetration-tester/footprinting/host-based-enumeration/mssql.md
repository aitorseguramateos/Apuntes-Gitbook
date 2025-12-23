# MSSQL

[Microsoft SQL](https://www.microsoft.com/en-us/sql-server/sql-server-2019) ( `MSSQL`) es el sistema de gestión de bases de datos relacionales de Microsoft basado en SQL. A diferencia de MySQL, que analizamos en la sección anterior, MSSQL es de código cerrado y se desarrolló inicialmente para ejecutarse en sistemas operativos Windows. Es popular entre administradores y desarrolladores de bases de datos al crear aplicaciones que se ejecutan en .NET Framework de Microsoft debido a su sólida compatibilidad nativa con .NET. Existen versiones de MSSQL compatibles con Linux y macOS, pero es más probable encontrar instancias de MSSQL en sistemas operativos Windows.

### Clientes MSSQL

[SQL Server Management Studio](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15) ( `SSMS`) se ofrece como una función que se puede instalar con el paquete de instalación de MSSQL o descargar e instalar por separado. Se suele instalar en el servidor para la configuración inicial y la gestión a largo plazo de las bases de datos por parte de los administradores. Tenga en cuenta que, al ser SSMS una aplicación del lado del cliente, puede instalarse y usarse en cualquier sistema desde el que un administrador o desarrollador planee administrar la base de datos. No solo existe en el servidor que aloja la base de datos. Esto significa que podríamos encontrarnos con un sistema vulnerable con SSMS y credenciales guardadas que nos permitan conectarnos a la base de datos. La imagen a continuación muestra SSMS en funcionamiento.

<figure><img src="../../../../.gitbook/assets/image (265).png" alt=""><figcaption></figcaption></figure>

Se pueden usar muchos otros clientes para acceder a una base de datos que se ejecuta en MSSQL. Entre ellos se incluyen:

|                                                                                         |                                                                                                                         |                                       |                                          |                                                                                                              |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [mssql-cli](https://docs.microsoft.com/en-us/sql/tools/mssql-cli?view=sql-server-ver15) | [PowerShell de SQL Server](https://docs.microsoft.com/en-us/sql/powershell/sql-server-powershell?view=sql-server-ver15) | [HeidiSQL](https://www.heidisql.com/) | [SQL Pro](https://www.macsqlclient.com/) | [mssqlclient.py de Impacket](https://github.com/SecureAuthCorp/impacket/blob/master/examples/mssqlclient.py) |

```sh
locate mssqlclient
```

### Bases de datos MSSQL

MSSQL cuenta con bases de datos de sistema predeterminadas que nos ayudan a comprender la estructura de todas las bases de datos que pueden estar alojadas en un servidor de destino. A continuación, se presentan las bases de datos predeterminadas y una breve descripción de cada una:

<table data-header-hidden><thead><tr><th width="195"></th><th></th></tr></thead><tbody><tr><td>Base de datos del sistema predeterminada</td><td>Descripción</td></tr><tr><td>master</td><td>Realiza un seguimiento de toda la información del sistema para una instancia del servidor SQL</td></tr><tr><td>model</td><td>Base de datos de plantilla que sirve de estructura para cada nueva base de datos creada. Cualquier cambio en la configuración de la base de datos modelo se reflejará en cualquier nueva base de datos creada después de realizar cambios en ella.</td></tr><tr><td>msdb</td><td>El Agente SQL Server utiliza esta base de datos para programar trabajos y alertas</td></tr><tr><td>tempdb</td><td>Almacena objetos temporales</td></tr><tr><td>resource</td><td>Base de datos de solo lectura que contiene objetos del sistema incluidos con el servidor SQL</td></tr></tbody></table>

Fuente de la tabla: [Bases de datos del sistema Microsoft Doc](https://docs.microsoft.com/en-us/sql/relational-databases/databases/system-databases?view=sql-server-ver15)

## Configuración predeterminada

Cuando un administrador instala y configura MSSQL inicialmente para que sea accesible desde la red, es probable que el servicio SQL se ejecute como `NT SERVICE\MSSQLSERVER`. La conexión desde el cliente es posible mediante la autenticación de Windows y, de forma predeterminada, no se aplica el cifrado al intentar conectarse.

<figure><img src="../../../../.gitbook/assets/image (266).png" alt=""><figcaption></figcaption></figure>

La autenticación activada `Windows Authentication`significa que el sistema operativo Windows procesará la solicitud de inicio de sesión y usará la base de datos SAM local o el controlador de dominio (que aloja Active Directory) antes de permitir la conectividad con el sistema de administración de bases de datos. Usar Active Directory puede ser ideal para auditar la actividad y controlar el acceso en un entorno Windows, pero si una cuenta se ve comprometida, podría provocar una escalada de privilegios y un movimiento lateral en un entorno de dominio Windows. Al igual que con cualquier sistema operativo, servicio, rol de servidor o aplicación, puede ser beneficioso configurarlo en una máquina virtual desde la instalación hasta la configuración para comprender todas las configuraciones predeterminadas y los posibles errores que el administrador podría cometer.

## Configuraciones peligrosas

Puede ser beneficioso ponernos en la perspectiva de un administrador de TI durante una misión. Esta mentalidad nos ayuda a recordar que debemos buscar diversas configuraciones que un administrador pueda haber configurado incorrectamente o de forma peligrosa. Una jornada laboral en TI puede ser bastante ajetreada, con muchos proyectos diferentes en marcha simultáneamente y la presión de trabajar con rapidez y precisión, una realidad en muchas organizaciones, por lo que es fácil cometer errores. Basta con una pequeña configuración incorrecta para comprometer un servidor o servicio crítico de la red. Esto aplica a prácticamente todos los servicios de red y roles de servidor configurables, incluido MSSQL.

Esta no es una lista exhaustiva, ya que existen innumerables maneras en que los administradores pueden configurar bases de datos MSSQL según las necesidades de sus respectivas organizaciones. Podría ser útil analizar lo siguiente:

* Clientes MSSQL que no utilizan cifrado para conectarse al servidor MSSQL
* El uso de certificados autofirmados durante el cifrado. Es posible falsificar certificados autofirmados.
* El uso de [tuberías con nombre](https://docs.microsoft.com/en-us/sql/tools/configuration-manager/named-pipes-properties?view=sql-server-ver15)
* Credenciales débiles y predeterminadas `sa`. Los administradores podrían olvidar deshabilitar esta cuenta.

## Footprintig del servicio

Hay muchas maneras de abordar el seguimiento del servicio MSSQL. Cuanto más específicos sean nuestros análisis, más información útil podremos recopilar. NMAP cuenta con scripts MSSQL predeterminados que permiten identificar el puerto TCP predeterminado `1433`en el que escucha MSSQL.

El escaneo NMAP programado a continuación nos proporciona información útil. Podemos ver los `hostname`, `database instance name`y `software version of MSSQL`. `named pipes are enabled`Nos resultará beneficioso añadir estos descubrimientos a nuestras notas.

### Escaneo de scripts MSSQL de NMAP

```sh
sudo nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes --script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,mssql.instance-name=MSSQLSERVER -sV -p 1433 <ip>
```

También podemos utilizar Metasploit para ejecutar un escáner auxiliar llamado `mssql_ping`que escaneará el servicio MSSQL y proporcionará información útil en nuestro proceso de seguimiento.

### Ping de MSSQL en Metasploit

```sh
msfconsole
```

```sh
use scanner/mssql/mssql_ping
```

```sh
set rhosts <ip>
```

```sh
run
```

### Conectando con Mssqlclient.py

```sh
python3 mssqlclient.py <user>@<ip> -windows-auth
```

```sql
select name from sys.databases
```


# MySQL

`MySQL`Es un sistema de gestión de bases de datos relacionales SQL de código abierto, desarrollado y respaldado por Oracle. Una base de datos es simplemente una colección estructurada de datos, organizada para facilitar su uso y recuperación. El sistema de base de datos puede procesar rápidamente grandes cantidades de datos con alto rendimiento. Dentro de la base de datos, el almacenamiento de datos se realiza de forma que ocupe el mínimo espacio posible. La base de datos se controla mediante el [lenguaje de bases de datos SQL](https://www.w3schools.com/sql/sql_intro.asp) . MySQL funciona según el estándar `client-server principle`y consta de un servidor MySQL y uno o más clientes MySQL. El servidor MySQL es el sistema de gestión de bases de datos en sí. Se encarga del almacenamiento y la distribución de los datos. Los datos se almacenan en tablas con diferentes columnas, filas y tipos de datos. Estas bases de datos suelen almacenarse en un único archivo con la extensión `.sql`, por ejemplo, `wordpress.sql`.

### Clientes MySQL

Los clientes MySQL pueden recuperar y editar los datos mediante consultas estructuradas al motor de base de datos. La inserción, eliminación, modificación y recuperación de datos se realiza mediante el lenguaje de bases de datos SQL. Por lo tanto, MySQL es ideal para gestionar diversas bases de datos a las que los clientes pueden enviar múltiples consultas simultáneamente. Según el uso de la base de datos, se puede acceder a ella a través de una red interna o de la red pública de Internet.

Uno de los mejores ejemplos del uso de bases de datos es el CMS WordPress. WordPress almacena todas las publicaciones, nombres de usuario y contraseñas creadas en su propia base de datos, a la que solo se puede acceder desde el host local. Sin embargo, como se explica con más detalle en el módulo [Introducción a las Aplicaciones Web](https://academy.hackthebox.com/course/preview/introduction-to-web-applications) , también existen estructuras de bases de datos distribuidas en varios servidores.

### Bases de datos MySQL

MySQL es ideal para aplicaciones como \[ `dynamic websites`nombre del servidor], donde una sintaxis eficiente y una alta velocidad de respuesta son esenciales. Suele combinarse con Linux, PHP y un servidor web Apache, y también se conoce en esta combinación como [LAMP](https://en.wikipedia.org/wiki/LAMP_\(software_bundle\)) (Linux, Apache, MySQL, PHP), o al usar Nginx, como [LEMP](https://lemp.io/) . En un alojamiento web con base de datos MySQL, sirve como instancia central donde se almacena el contenido requerido por los scripts PHP. Entre estos se encuentran:

| Encabezados                       | Textos                  | Metaetiquetas          | Formularios |
| --------------------------------- | ----------------------- | ---------------------- | ----------- |
| Clientes                          | Nombres de usuario      | Administradores        | Moderadores |
| Direcciones de correo electrónico | Información del usuario | Permisos               | Contraseñas |
| Enlaces externos/internos         | Enlaces a archivos      | Contenidos específicos | Valores     |

MySQL puede almacenar datos confidenciales, como contraseñas, en formato de texto simple; sin embargo, generalmente los scripts PHP los cifran de antemano mediante métodos seguros como [One-Way-Encryption](https://en.citizendium.org/wiki/One-way_encryption) .

### Comandos de MySQL

Una base de datos MySQL traduce internamente los comandos a código ejecutable y realiza las acciones solicitadas. La aplicación web informa al usuario si se produce un error durante el procesamiento, que `SQL injections`puede ser provocado por diversas causas. A menudo, estas descripciones de error contienen información importante y confirman, entre otras cosas, que la aplicación web interactúa con la base de datos de forma distinta a la prevista por los desarrolladores.

La aplicación web envía la información generada al cliente si los datos se procesan correctamente. Esta información puede consistir en extractos de datos de una tabla o registros necesarios para su posterior procesamiento con inicios de sesión, funciones de búsqueda, etc. Los comandos SQL permiten mostrar, modificar, agregar o eliminar filas en las tablas. Además, SQL permite cambiar la estructura de las tablas, crear o eliminar relaciones e índices, y administrar usuarios.

`MariaDB`, que suele asociarse con MySQL, es una bifurcación del código MySQL original. Esto se debe a que el desarrollador principal de MySQL dejó la empresa `MySQL AB`tras su adquisición `Oracle`y desarrolló otro sistema de gestión de bases de datos SQL de código abierto basado en el código fuente de MySQL, al que llamó MariaDB.

## Cofiguración predeterminada

La gestión de bases de datos SQL y sus configuraciones es un tema muy amplio. Es tan complejo que profesionales como \[nombre del departamento] `database administrator`se dedican prácticamente exclusivamente a bases de datos. Estas estructuras se expanden rápidamente y su planificación puede complicarse. Entre otras cosas, la gestión de bases de datos es una competencia fundamental para \[nombre del departamento], `software developers`pero también \[ `information security analysts`nombre del departamento]. Abordar este tema en su totalidad excedería el alcance de este módulo. Por lo tanto, recomendamos configurar una instancia de MySQL/MariaDB para experimentar con las distintas configuraciones y comprender mejor la funcionalidad y las opciones de configuración disponibles. Veamos la configuración predeterminada de MySQL.

### Configuración predeterminada

```sh
sudo apt install mysql-server -y
```

```sh
cat /etc/mysql/mysql.conf.d/mysqld.cnf | grep -v "#" | sed -r '/^\s*$/d'
```

## Configuraciones peligrosas

Muchos aspectos de MySQL pueden estar mal configurados. Podemos consultar con más detalle la [referencia de MySQL](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html) para determinar qué opciones se pueden configurar en el servidor. Las principales opciones relevantes para la seguridad son:

<table data-header-hidden><thead><tr><th width="164.66668701171875"></th><th></th></tr></thead><tbody><tr><td><strong>Ajustes</strong></td><td><strong>Descripción</strong></td></tr><tr><td>user</td><td>Establece bajo qué usuario se ejecutará el servicio MySQL.</td></tr><tr><td>password</td><td>Establece la contraseña para el usuario MySQL.</td></tr><tr><td>admin_address</td><td>La dirección IP en la que se escucharán las conexiones TCP/IP en la interfaz de red administrativa.</td></tr><tr><td>debug</td><td>Esta variable indica la configuración de depuración actual</td></tr><tr><td>sql_warnings</td><td>Esta variable controla si las instrucciones INSERT de una sola fila producen una cadena de información si ocurren advertencias.</td></tr><tr><td>secure_file_priv</td><td>Esta variable se utiliza para limitar el efecto de las operaciones de importación y exportación de datos.</td></tr></tbody></table>

Las configuraciones `user`, `password`y `admin_address`son importantes para la seguridad, ya que las entradas se crean en texto plano. Con frecuencia, los permisos del archivo de configuración del servidor MySQL no se asignan correctamente. Si encontramos otra forma de leer archivos, o incluso un shell, podemos ver el archivo, el nombre de usuario y la contraseña del servidor MySQL. Supongamos que no existen otras medidas de seguridad para evitar el acceso no autorizado. En ese caso, se puede ver e incluso editar toda la base de datos, así como la información de los clientes, las direcciones de correo electrónico, las contraseñas y los datos personales.

La configuración `debug`y `sql_warnings`proporciona información detallada en caso de errores, esencial para el administrador, pero que no debe ser vista por otros. Esta información suele contener contenido sensible, que podría detectarse mediante ensayo y error para identificar posibles ataques. Estos mensajes de error suelen mostrarse directamente en las aplicaciones web. Por consiguiente, las inyecciones SQL podrían manipularse incluso para que el servidor MySQL ejecute comandos del sistema. Esto se explica y se muestra en el módulo [Fundamentos de la inyección SQL](https://academy.hackthebox.com/course/preview/sql-injection-fundamentals) y [Fundamentos de SQLMap](https://academy.hackthebox.com/course/preview/sqlmap-essentials) .

## Footprinting del servicio

Hay muchas razones por las que se puede acceder a un servidor MySQL desde una red externa. Sin embargo, no es la mejor práctica, y siempre podemos encontrar bases de datos accesibles. A menudo, estas configuraciones eran temporales, pero los administradores las olvidaban. Esta configuración del servidor también podría utilizarse como solución temporal ante un problema técnico. Normalmente, el servidor MySQL se ejecuta en \[nombre del puerto] `TCP port 3306`y podemos escanear este puerto con \[nombre del puerto] `Nmap`para obtener información más detallada.

### Escaneo del servidor MySQL

```sh
sudo nmap <ip> -sV -sC -p3306 --script mysql*
```

Como en todos nuestros análisis, debemos ser cuidadosos con los resultados y confirmar manualmente la información obtenida, ya que parte de ella podría resultar un falso positivo. El análisis anterior es un excelente ejemplo de ello, ya que sabemos con certeza que el servidor MySQL de destino no usa una contraseña vacía para el usuario `root`, sino una contraseña fija. Podemos probar esto con el siguiente comando:

### Interacción con el servidor MySQL

```sh
mysql -u root -h <ip>
```

Por ejemplo, si usamos una contraseña que hemos adivinado o encontrado a través de nuestra investigación, podremos iniciar sesión en el servidor MySQL y ejecutar algunos comandos.

```sh
mysql -u root -p<password> -h <ip>
```

```sql
show databases;
```

```sql
select version();
```

```sql
use <base de datos>;
```

```sql
show tables;
```

Si analizamos las bases de datos existentes, veremos que ya existen varias. Las bases de datos más importantes para el servidor MySQL son `system schema`( `sys`) y `information schema`( `information_schema`). El esquema del sistema contiene tablas, información y metadatos necesarios para la gestión. Puede encontrar más información sobre esta base de datos en el [manual de referencia](https://dev.mysql.com/doc/refman/8.0/en/system-schema.html) de MySQL.

```sql
select <columna>,<columna> from <tabla>;
```

También es `information schema`una base de datos que contiene metadatos. Sin embargo, estos metadatos se obtienen principalmente de la `system schema`base de datos. La razón de su existencia es el estándar ANSI/ISO establecido. `System schema`Es un catálogo de sistema de Microsoft para servidores SQL y contiene mucha más información que el `information schema`.

Algunos de los comandos que debemos recordar y anotar para trabajar con bases de datos MySQL se describen a continuación en la tabla.

<table data-header-hidden><thead><tr><th width="245.33331298828125"></th><th></th></tr></thead><tbody><tr><td><strong>Dominio</strong></td><td><strong>Descripción</strong></td></tr><tr><td>mysql -u &#x3C;user> -p&#x3C;password> -h &#x3C;IP address></td><td>Conéctese al servidor MySQL. <strong>No</strong> debe haber ningún espacio entre el indicador '-p' y la contraseña.</td></tr><tr><td>show databases;</td><td>Mostrar todas las bases de datos.</td></tr><tr><td>use &#x3C;database>;</td><td>Seleccione una de las bases de datos existentes.</td></tr><tr><td>show tables;</td><td>Mostrar todas las tablas disponibles en la base de datos seleccionada.</td></tr><tr><td>show columns from &#x3C;table>;</td><td>Mostrar todas las columnas de la tabla seleccionada.</td></tr><tr><td>select * from &#x3C;table>;</td><td>Mostrar todo en la tabla deseada.</td></tr><tr><td>select * from &#x3C;table> where &#x3C;column> = "&#x3C;string>";</td><td>Busca lo necesario <code>string</code>en la tabla deseada.</td></tr></tbody></table>

Necesitamos saber cómo interactuar con diferentes bases de datos. Por lo tanto, recomendamos instalar y configurar un servidor MySQL en una de nuestras máquinas virtuales para experimentar. El manual de referencia también incluye una sección [sobre problemas de seguridad,](https://dev.mysql.com/doc/refman/8.0/en/general-security-issues.html) ampliamente abordada , que describe las mejores prácticas para proteger servidores MySQL. Deberíamos usarla al configurar nuestro servidor MySQL para comprender mejor por qué algo podría no funcionar.

# Powershell

## UTF-8

Establecer la codificación a UTF-8 para manejar caracteres especiales:

```powershell
$OutputEncoding = [System.Text.Encoding]::UTF8
```

## Variables

Solicitar los números al usuario con soporte para caracteres especiales:

```powershell
$numero1 = Read-Host "Introduce el primer número"
```

Convertir los valores de texto a números:

```powershell
$numero1 = [int]$numero1
```

Realizar las operacione:

```powershell
$suma = $numero1 + $numero2
$resta = $numero1 - $numero2
$multiplicacion = $numero1 * $numero2
```

Mostrar los resultados:

```powershell
Write-Host "La suma de $numero1 y $numero2 es: $suma"
Write-Host "La resta de $numero1 y $numero2 es: $resta"
Write-Host "La multiplicación de $numero1 y $numero2 es: $multiplicacion"
```

## Funciones

Declaración de funciones:

```powershell
# Función para relaizar la suma
function SUMA {
    param ($numero1, $numero2)
    return $numero1 + $numero2
}

# Función para realizar la resta
function RESTA {
    param ($numero1, $numero2)
    return $numero1 - $numero2
}

# Función para realizar la multiplicación
function MULTI {
    param ($numero1, $numero2)
    return $numero1 * $numero2
}
```

Llamada a la función pasandole varibales:

```powershell
$suma = SUMA $numero1 $numero2
$resta = RESTA $numero1 $numero2
$multiplicacion = MULTI $numero1 $numero2
```

## Parámetros

Obtener los números desde los parámetros:

```powershell
$numero1 = [int]$args[0]
$numero2 = [int]$args[1]
```

Comprobar si se han pasado los parámetros correctos:

```powershell
if ($args.Count -ne 2) {
    Write-Host "Por favor, proporciona exactamente dos números como parámetros."
    Write-Host "Uso: .\script.ps1 <numero1> <numero2>"
    exit
}
```

## Operadores

Operadores de comparación comunes:

| Operador | Significado       | Ejemplo          |
| -------- | ----------------- | ---------------- |
| -eq      | Igual a           | 5 -eq 5 → $true  |
| -ne      | No igual a        | 5 -ne 3 → $true  |
| -gt      | Mayor que         | 5 -gt 3 → $true  |
| -lt      | Menor que         | 5 -lt 10 → $true |
| -ge      | Mayor o igual que | 5 -ge 5 → $true  |
| -le      | Menor o igual que | 5 -le 6 → $true  |

Operadores de comparación de cadenas (texto):

<table><thead><tr><th width="213">Operador</th><th>Significado</th><th>Ejemplo</th></tr></thead><tbody><tr><td>-eq</td><td>Igual (no sensible a mayúsculas)</td><td>"Hola" -eq "hola" → $true</td></tr><tr><td>-ceq</td><td>Igual (sensible a mayúsculas)</td><td>"Hola" -ceq "hola" → $false</td></tr><tr><td>-like</td><td>Coincidencia con comodines (*)</td><td>"archivo.txt" -like "*.txt"</td></tr><tr><td>-clike</td><td>-like sensible a mayúsculas</td><td>"Hola" -clike "H*"</td></tr><tr><td>-match</td><td>Coincidencia con regex</td><td>"abc123" -match "\d+"</td></tr><tr><td>-cmatch</td><td>Regex sensible a mayúsculas</td><td>"ABC123" -cmatch "ABC"</td></tr><tr><td>-contains</td><td>Contiene un valor (en colecciones)</td><td>@(1,2,3) -contains 2</td></tr></tbody></table>

Otros operadores útiles:

| Operador     | Significado                          | Ejemplo                         |
| ------------ | ------------------------------------ | ------------------------------- |
| -notcontains | No contiene el valor                 | @(1,2,3) -notcontains 4 → $true |
| -in          | El valor está en la colección        | 2 -in @(1,2,3) → $true          |
| -notin       | El valor **no** está en la colección | 4 -notin @(1,2,3) → $true       |
| -is          | Es del tipo especificado             | "hola" -is \[string]            |
| -isnot       | No es del tipo especificado          | 123 -isnot \[string]            |

## Bucles

Bucle "FOR"

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Host "Número $i"
}
```

Bucle "WHILE"

```powershell
$count = 1
while ($count -le 5) {
    Write-Host "Contador $count"
    $count++
}
```

Bucle "FOREACH"

```powershell
$numeros = 1..5  # Crea un arreglo con los números del 1 al 5
foreach ($numero in $numeros) {
    Write-Host "Número $numero"
}
```

## Arrays

### Declaración

Array simple con varios elementos

```powershell
$miArray = 1, 2, 3, 4, 5
```

Usando el operador `@()`

```powershell
$miArray = @(10, 20, 30)
```

Array vacío

```powershell
$miArray = @()
```

### Trabajo

Acceder a elementos del array

```powershell
$miArray = @(100, 200, 300)
$miArray[0]   # Devuelve 100
$miArray[1]   # Devuelve 200
```

Agregar elementos a un array

```powershell
$miArray += 400   # Agrega 400 al array
```

Array de diferentes tipos de datos

```powershell
$miArray = @(1, "texto", $true, 3.14)
```

Iterar sobre un array

```powershell
foreach ($item in $miArray) {
    Write-Output $item
}
```

Comprobar si contiene un elemento

```powershell
$miArray -contains 200    # Devuelve $true si contiene 200
```

Array multidimensional

```powershell
$matriz = New-Object 'object[,]' 2,2
$matriz[0,0] = "a"
$matriz[0,1] = "b"
$matriz[1,0] = "c"
$matriz[1,1] = "d"
```

## Active Directory

Cargar el módulo de Active Directory necesario para usar cmdlets.

```powershell
Import-Module ActiveDirectory
```

Leer un archivo `.csv` y convierte cada fila en un objeto PowerShell.

```powershell
$lista = Import-CSV -Path $csv
```

Eliminar espacios en blanco al principio y final del texto. `.Trim()` es un método de la clase `[string]`.

```powershell
$nombre_UO = $ou.UO.Trim()
$nombre_UO_predecesora = $ou.'UO Predecesora'.Trim()
```

Compruebar si una cadena está vacía, es nula o contiene solo espacios.

```powershell
[string]::IsNullOrWhiteSpace($nombre_UO_predecesora)
```

Busca una unidad organizativa en Active Directory. Parámetros clave:

* `-LDAPFilter "(name=$nombre)"`: busca por nombre.
* `-SearchBase $dominio`: define el contexto donde buscar.
* `-SearchScope Subtree`: busca en todos los niveles dentro del `SearchBase`.

```powershell
Get-ADOrganizationalUnit -LDAPFilter "(name=$nombre_UO_predecesora)" -SearchBase $dominio -SearchScope Subtree -ErrorAction Stop
```

Crea una nueva unidad organizativa en AD. Parámetros clave:

* `-Name`: nombre de la nueva UO.
* `-Path`: ruta LDAP completa donde crearla.
* `-ProtectedFromAccidentalDeletion $false`: permite borrar la UO sin cambiar propiedades de protección.

```powershell
 New-ADOrganizationalUnit -Name $nombre_UO -Path $rutaPadre -ProtectedFromAccidentalDeletion $false
```

Verifica si una ruta (archivo o carpeta) existe.

```powershell
Test-Path $logPath
```

Elimina archivos o carpetas.

```powershell
Remove-Item $logPath
```

Busca grupos de Active Directory. Párametros clave:

* `-LDAPFilter "(cn=...)"`: busca por nombre común del grupo (CN).
* `-SearchBase`: limita la búsqueda a una UO específica.
* `-ErrorAction SilentlyContinue`: oculta errores si el grupo no se encuentra.

```powershell
Get-ADGroup -LDAPFilter "(cn=$nombreGrupo)" -SearchBase $dnUO -ErrorAction SilentlyContinue
```

Crea un nuevo grupo en Active Directory. Párametros clave:

* `-Name`: nombre del grupo.
* `-GroupScope Global`: ámbito del grupo (Global, Universal, DomainLocal).
* `-GroupCategory Security`: tipo del grupo (Security o Distribution).
* `-Path`: UO donde se crea.

```powershell
New-ADGroup -Name $nombreGrupo -GroupScope Global -GroupCategory Security -Path $dnUO
```

Agrega texto a un archivo (sin sobrescribir).

```powershell
Add-Content -Path $logPath -Value $mensaje
```

Declara los parámetros que el script recibirá cuando se ejecute.

```powershell
param (
    [string]$csvPath,
    [string]$dominioBase
)
```

Busca usuarios en Active Directory. Parámetros clave:

* `-Filter "SamAccountName -eq '$id'"`: busca por nombre de cuenta (ID de usuario).
* `-ErrorAction SilentlyContinue`: oculta errores si no se encuentra.

```powershell
Get-ADUser -Filter "SamAccountName -eq '$id'" -ErrorAction SilentlyContinue
```

Crea un nuevo usuario en Active Directory. Parámetros clave:

* `-SamAccountName`: nombre de inicio de sesión.
* `-Name`: nombre completo.
* `-GivenName`: nombre de pila.
* `-Surname`: apellido.
* `-UserPrincipalName`: dirección de correo electrónico (tipo `usuario@asix.local`).
* `-Path`: ruta LDAP (unidad organizativa).
* `-AccountPassword`: contraseña (en formato seguro).
* `-Enabled $true`: cuenta habilitada.
* `-ChangePasswordAtLogon $true`: fuerza cambio de contraseña en primer inicio.

```powershell
New-ADUser `
            -SamAccountName $id `
            -Name "$nombre $apellido" `
            -GivenName $nombre `
            -Surname $apellido `
            -UserPrincipalName "$id@$($dominioBase -replace '^DC=','' -replace ',DC=', '.')"`
            -Path $ouAD `
            -AccountPassword (ConvertTo-SecureString $pass -AsPlainText -Force) `
            -Enabled $true `
            -ChangePasswordAtLogon $true
```

Convierte una cadena de texto a formato seguro (`SecureString`) para que pueda usarse como contraseña.

```powershell
ConvertTo-SecureString $pass -AsPlainText -Force
```

Agrega un usuario a un grupo. Parámetros clave:

* `-Identity`: grupo de destino (objeto o nombre).
* `-Members`: nombre de usuario (SamAccountName).

```powershell
Add-ADGroupMember -Identity $grupoAD -Members $id
```

Convierte el DN del dominio (`DC=ASIX,DC=LOCAL`) a un formato de dominio tradicional (`asix.local`).

* **Uso**: Construir el `UserPrincipalName`.

```powershell
$($dominioBase -replace '^DC=','' -replace ',DC=', '.')
```

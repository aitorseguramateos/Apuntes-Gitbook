# Firefox

Encripta datos (contraseñas, cookies, etc.,) usando 3DES en modo CBC.

La clave maestra d\
Se almacena la clave maestra que descifra los inicios de sesión cifrados en key4.db

Encripta la información de inicion de sesión en `login.json`

Firefox también soporta la contraseña maestra.

## Firefox - Almacenamiento de credenciales

```sh
%appdata%\Mozilla\Firefox\Profiles\random-value.default-release\key4.db
```

```sh
%appdata%\Mozilla\Firefox\Profiles\random-value.default-release\logins.json
```

```sh
%appdata%\Mozilla\Firefox\profiles.ini
```

## Firefox - login.js

<figure><img src="../../../../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

## Firefox - key4.db - metaData

<figure><img src="../../../../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

## Firefox - key4.db - nssPrivate

<figure><img src="../../../../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

## Firefox - NSS - lib

NSS significa Servicios de Seguridad de Red.\
A diferencia de Chrome, Mozilla (FireFox) cuenta con su propio conjunto de bibliotecas de criptografía llamadas NSS.\
Las bibliotecas NSS permiten descifrar contraseñas guardadas.

* nss3.dll

## Firefos - NSS3 - routines

* NSS\_Init: Inicializa el NSS con el directorio de configuración y otras opciones importantes.
* NSS\_Shutdown: Limpia y apaga el NSS.
* PK11SDR\_Decrypt: Descifra el bloque de datos generado por PK11SDR\_Encrypt.

## Firefox - Decryption: LaZagne

```sh
python3 laZagne.py browsers -firefox
```

## Firefox - Decryption: Firefox\_decrypt

```sh
python3 firefox_decrypt.py --list
```

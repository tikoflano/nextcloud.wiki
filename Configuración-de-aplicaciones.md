# Pico CMS
Si se usa esta aplicación, se debe realizar un cambio a la configuración del virtualhost en el Nginx para que sirva las páginas. Para esto hay que crear el archivo `vim /var/lib/docker/volumes/nextcloud_proxy-vhost/_data/<NEXTCLOUD_SUBDOMAIN>.<DOMAIN>_location` y poner la siguiente configuración (reemplazando los valores necesarios):

```
location /sites/ {
  rewrite /sites/(.*) /apps/cms_pico/pico/$1 break;
  location ~ ^/apps/cms_pico/pico/(\.htaccess|\.git|config|content|content-sample|lib|vendor|CHANGELOG\.md|composer\.(json|lock)) {
    return 404;
  }
  proxy_redirect off;
  proxy_pass http://<NEXTCLOUD_SUBDOMAIN>.<DOMAIN>/;
}
```

# Files From Mail
Hay que seguir las instrucciones indicadas en https://github.com/nextcloud/files_frommail. Sin embargo hay que tomar en cuenta que cuando se hace en cPanel no se puede especificar el comando PHP para ejecutar el archivo en la redirección, por lo que el archivo **NextcloudMailCatcher.php** debe ser ejecutable con `chmod +x /home/<USUARIO>/NextcloudMailCatcher.php` y luego hay que agregar el *shebang* (`#!/usr/local/bin/php` o donde sea que este el ejecutable de PHP) al inicio de este archivo para que se ejecute con PHP.
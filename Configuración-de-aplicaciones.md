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
Copiar el archivo al servidor de correo
Agregar redireccion
Agregar shebang y hacer ejecutable
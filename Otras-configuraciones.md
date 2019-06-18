# Usar certificado propio
- Eliminar la variables de entorno `LETSENCRYPT_*` de los archivos `docker-compose.*.yml` que corresponda.
- Copiar en `/home/nextcloud/data/proxy/certs/` los archivos .crt y .key que componen el certificado. El nombre de estos archivos debe ser exactamente igual al nombre del `VIRTUAL_HOST` del servicio, terminado con .crt y .key

Con esto el contendor proxy generará el virtualhost correspondiente para que use el certificado.

# Agregar extensiones editables en el navegador
Para agregar extensiones de archivos que puedan ser editadas en el editor integrado (aplicación *Text editor (files_texteditor)*) se debe crear el archivo `vim/home/nextcloud/data/nextcloud/config/mimetypemapping.json` y agregar extensiones siguiendo el formato:

```
{
  "ext": ["text/plain"],
  "ext2": ["text/plain"]
}
```
Esto hará que los archivos terminados en `.ext` y `.ext2` sean abiertos por el editor.

**Importante:** Este cambio afecta sólo a los archivos que sean subidos después del cambio. Para que afecte a los archivos que ya existian es necesario borrar estos archivos de la tabla *filecache* de la base de datos. Esto hará que los archivos ya no sean visualziados en Nextcloud, por lo que hay que volver a indexarlos con `docker-compose exec --user www-data nextcloud php occ files:scan <usuario>`. En caso de que afecte a más de un usario, se debe usar `docker-compose exec --user www-data nextcloud php occ files:scan --all`.
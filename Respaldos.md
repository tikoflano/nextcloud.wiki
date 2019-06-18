## Respaldar
La información crítica del sistema se encuentra en `/home/nextcloud/data`:
* /nextcloud
  
  Contiene toda la información del Nextcloud, incluyendo configuraciones, apps y los archivos.

*  /db_backup

  Contiene los dumps realizados por el contenedor *database-backup*.

* /proxy

  Contiene la configuración del servidor porxy, incluyendo los certificados SSL.

Actualmente estamos usando R1Soft para respaldar estos sistemas. Se pueden excluir todos los archivos del servidor excepto la carpeta `/home/nextcloud/data` ya que para recuperar la información solo esta carpeta es necesaria.

## Restaurar
Hay que restaurar:
- Archivos de Nextcloud, incluyendo configuración, apps y archivos respaldados.

  Se deben copiar los archivos, confirmar que el dueño de los archivos tiene UID 33 ejcutando `chown -R 33 data/nextcloud/`.

- Base de datos.

  Se usa el contenedor *database-backup* para esto:
  - Ver qué respaldos hay disponibles con `docker-compose exec database-backup ls /backup`
  - Restaurar alguno con `docker-compose exec database-backup /restore.sh /backup/<DUMP A USAR>`. Si se quiere usaer el último disponible, se puede usar `docker-compose exec database-backup /restore.sh /backup/latest.nextcloud.sql.gz`.
  
**Importante**: Ya que los dumps de la base de datos se hacen con un cron independiente al sistema que se use para respaldar la información, pueden haber inconsistencias entre lo que está en el respaldo de la base de datos y lo que realmente está en Nextcloud. En caso de que después del respaldo aparezca un mensaje diciendo que se debe actualizar la aplicación, se den ejecutar los comandos `docker-compose exec --user www-data nextcloud php occ upgrade` para actualizarla. Luego hay que re-escanear los archivos que están alojados para que los asigne a los usuarios correctos con el comando `docker-compose exec --user www-data nextcloud php occ files:scan --all`.  

## Migrar
Si se quiere mover todo el sistema a un nuevo servidor se pueden seguir los siguientes pasos:

1. Dejar Nextcloud en *modo en mantención* con `docker-compose exec --user www-data nextcloud php maintenance:mode --on`
2. Instalar el sistema en el nuevo servidor siguiendo las instrucciones de [instalación](Instalación), pero omitiendo el último paso (no levantar el sistema).
3. Copiar las carpetas `/var/lib/docker/volumes/nextcloud_*` y `/home/nextcloud/data/` al nuevo servidor. Puede usar el comando `rsync -a --info=progress2 /var/lib/docker/volumes/nextcloud_* root@<IP_DESTINO>:/var/lib/docker/volumes/` y `rsync -a --info=progress2 /home/nextcloud/data/ root@<IP_DESTINO>:/home/nextcloud/data/`
4. Terminar la instalación
## Respaldar
La información que se debe respaldar se encuentra en `/home/nextcloud/data`:
* `/home/nextcloud/data/nextcloud`
  
  Contiene toda la información del Nextcloud, incluyendo configuraciones, apps y los archivos.

*  `/home/nextcloud/data/db_backup`

  Contiene los dumps realizados por el contenedor *database-backup*.

* `/home/nextcloud/data/proxy`

  Contiene la configuración del servidor porxy, incluyendo los certificados SSL.

* `/home/nextcloud/custom`

  Modificaciones personalizadas que se hayan realizado a la configuración del sistema ([Más información](Otras-configuraciones#modificaragregar-configuraciones-a-docker-compose)).

## Restaurar
Hay que restaurar los archivos indicados en el punto anterior. Luego tener en cuenta las siguientes consideraciones:

- Confirmar que el dueño de los archivos de Nextcloud ubicados en `/home/nextcloud/data/nextcloud` tienen UID 33 ejecutando `chown -R 33 data/nextcloud/`.

- Para recuperar la base de datos se usa el contenedor *database-backup*:
  - Ver qué respaldos hay disponibles con `docker-compose exec database-backup ls /backup`
  - Restaurar alguno con `docker-compose exec database-backup /restore.sh /backup/<DUMP A USAR>`. Si se quiere usaer el último disponible, se puede usar `docker-compose exec database-backup /restore.sh /backup/latest.nextcloud.sql.gz`.

  **Importante**: Ya que los dumps de la base de datos se hacen con un cron independiente al sistema que se use para respaldar la información, pueden haber inconsistencias entre lo que está en el respaldo de la base de datos y lo que realmente está en Nextcloud. En caso de que después del respaldo aparezca un mensaje diciendo que se debe actualizar la aplicación, se den ejecutar los comandos `docker-compose exec --user www-data nextcloud php occ upgrade` para actualizarla. Luego hay que re-escanear los archivos que están alojados para que los asigne a los usuarios correctos con el comando `docker-compose exec --user www-data nextcloud php occ files:scan --all`.  

## Migrar
Si se quiere mover todo el sistema a un nuevo servidor se pueden seguir los siguientes pasos:

1. Dejar Nextcloud en *modo en mantención* con `docker-compose exec --user www-data nextcloud php maintenance:mode --on`
2. Instalar el sistema en el nuevo servidor siguiendo las instrucciones de [instalación](Instalación), pero omitiendo el último paso (no levantar el sistema).
3. Copiar las carpetas `/var/lib/docker/volumes/nextcloud_*`, `/home/nextcloud/data/`y `/home/nextcloud/custom/` al nuevo servidor. 
4. Terminar la instalación
Hay dos formas para ejecutar los comandos de Nextcloud CLI (occ).

## Desde la consola de comandos
Ir a la carpeta `cd /home/nextcloud` y ejecutar `docker-compose exec --user www-data nextcloud php occ <COMMAND>`

Los comandos se encuentran listados en https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/occ_command.html

## Desde Nextcloud
Se puede instalar la aplicación **OCC Web** *(occweb)*
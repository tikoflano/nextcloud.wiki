El sistema permite agregar servicios adicionales. Para esto se deben usar los archivos `docker-compose.*.yml` según corresponda.

# Editor de documentos
Se puede elegir entre uno (y solo uno) de los siguientes editores:

### Collabora (`docker-compose.collabora.yml`)
Para comprobar si está ejecutándose se puede ingresar a `https://<DOCUMENT_EDITOR_SUBDOMAIN>.<DOMAIN>`, debe mostrar el mensaje "ok".

Se puede ingresar a `https://<DOCUMENT_EDITOR_SUBDOMAIN>.<DOMAIN>/loleaflet/dist/admin/admin.html` con los datos de acceso definidos en el archivo `.env`.
  
### OnlyOffice (`docker-compose.onlyoffice.yml`)
Para comprobar si está ejecutándose se puede ingresar a `https://<DOCUMENT_EDITOR_SUBDOMAIN>.<DOMAIN>`

# Servidor de correos (`docker-compose.mail.yml`)
Si se usa este servicio se configura automáticamente Nextcloud para que use ese servidor de correos para enviar los correos. Los corres se envían desde la dirección admin@<NEXTCLOUD_SUBDOMAIN>.<DOMAIN>. En caso de que su dominio use registros SPF se debe agregar la IP del servidor.

# phpMyAdmin (`docker-compose.phpmyadmin.yml`)
Se puede acceder a phpMyAdmin desde la IP del servidor con el puerto 8080. Se usan los datos de acceso definidos en el archivo `.env`. La conexión a phpMyAdmin no usa SSL.

# Antivirus (`docker-compose.antivirus.yml`)
Permite usar la app antivirus para evitar subir archivos maliciosos o detectar los ya subidos.

# Backup (`docker-compose.dbbackup.yml`)
Se usa para hacer SQL dumps periódicos de la base de datos.
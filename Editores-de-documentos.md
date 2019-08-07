El sistema incluye la opción de usar uno de los siguientes editores de documentos: Collabora u OnlyOffice. Ambos difieren en la forma en que guardan la información en Nextcloud.

- **Collabora**: Al realizar cambios en un documento y guardarlos estos cambios son inmediatamente guardados en Nextcloud. Es decir si se descarga el archivo de Nextcloud este incluye los últimos cambios. Los cambios son guardados solo si se presiona el botón de guardar y automáticamente cada 5 minutos.

- **OnlyOffice**: Al realizar cambios en un documento y guardarlos estos cambios se guardan en el cache de OnlyOffice (no directamente en el archivo de Nextcloud). Es decir si se descarga el archivo de Nextcloud mientras está abierto en OnlyOffice este **no** incluye los últimos cambios. Los cambios son guardados a cada instante y cuando el usuario presiona el botón de guardar. Una vez que todos los usuarios que están modificando el archivo lo dejan de usar (cierran la pestaña del navegador) este archivo es guardado en Nextcloud y está disponible para su descarga con los últimos cambios. Para evitar pérdida de información de los archivos mientras son modificados es que los volúmenes pertinentes de OnlyOffice están mapeados al servidor host.

En caso de usar la aplicación de escritorio y realizar modificaciones tanto en el editor de documentos online como en el archivo sincronizado con el PC, si hay conflictos Nextcloud lo notifica y guarda una copia de ambos archivos para solucionarlos.


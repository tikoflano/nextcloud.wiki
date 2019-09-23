Una vez que Nextcloud esté instalado se puede ejecutar el comando `docker-compose exec nextcloud setup` para ejecutar la configuración por defecto que se le da a nextcloud, la cual incluye:
- Correcciones a la base de datos
- Correcciones a las solicitudes web para que se cargue correctamente la página y se logeen correctamente las IPs de los visitantes
- Setear el *locale* por defecto: es_CL
- Crear la carpeta *Base* del usuario admin para que sea usada de base para los nuevos usuarios. Por defecto viene vacía.
- Hacer que el cron se ejecute periódicamente y no con las visitas de la página
- Luego si la API de las apps está disponible:
  - Instalar/actualizar y configurar el \<DOCUMENT EDITOR> a usar
  - Instalar/actualizar y configurar el antivirus
  - Instalar/actualizar las apps por defecto definidas en el archivo `.env`
  - Limitar el uso solo para admin de las apps definidas en el archivo `.env`
  
Cada vez que se ejecuta este comando se ejecutan todas estas tareas por lo que se sobreescribirán los cambios hechos manualmente si es necesario. En caso de tener una app deshabilitada, este comando la actualizará pero no la habilitará.
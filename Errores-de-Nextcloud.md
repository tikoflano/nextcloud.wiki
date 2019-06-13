#### No se muestran las apps. Aparece un mensaje diciendo **"No apps found for your version"** y no muestra el botón par actualizar las apps.
Revisar en los logs, poniendolo en nivel **Info** con *log:manage --level=debug* desde la app **OCC Web**. En caso de ser un tiemout puede significar que por la red se esta tardando demasiado en descargar el listado de apps (~3MB).  

#### Al crear un nuevo usuario, usando un nombre de usuario que se eliminó recién aparece un mensaje diciendo _"The username is queued for deletion"_
Esperar un rato. La siguiente llamada al cron deberia solucionarlo. Al parecer llamar al cron por AJAX no es suficiente.

#### Un usuario nuevo trata de logearse y le tira Internal Server Error. Además en los logs aparece **OCP\Files\NotFoundException**
Puede haber ocurrido un error al crear el usuario. Lo mejor es eliminarlo y volver a crearlo.
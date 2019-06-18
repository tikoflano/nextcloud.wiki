- Eliminar la variables de entorno `LETSENCRYPT_*` de los archivos `docker-compose.*.yml` que corresponda.
- Copiar en `/home/nextcloud/data/proxy/certs/` los archivos .crt y .key que componen el certificado. El nombre de estos archivos debe ser exactamente igual al nombre del `VIRTUAL_HOST` del servicio, terminado con .crt y .key

Con esto el contendor proxy generará el virtualhost correspondiente para que use el certificado.
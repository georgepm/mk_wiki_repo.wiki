## En el servidor central crear un index.html

`# cd /var/www/html`
`# touch index.html`

## Restart web services

`# service httpd restart`

## Reiniciar los servicios de check_mk y nagios

`# omd restart`

## Luego de ello se vera lo siguiente:

HTTP OK HTTP/1.1 200 OK - 265 bytes in 0.004 seconds.
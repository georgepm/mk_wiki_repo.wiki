# Para instalar el mk_postgres 

### En el servidor donde se encuentra la base
---
#### Verificar la existencia de la siguiente ruta

`# cd /usr/lib/check_mk_agent/plugins`

#### Copiar el plugin en la carpeta

`# wget http://192.168.247.118/senpladesdos/check_mk/agents/plugins/mk_postgres`

#### Algunos plugins requieren parametros adicionales de configuracion, en ese caso

`# cd /etc/check_mk/` <br />
`# touch mk_postgres.cfg`

#### Dar los permisos necesarios al archivo mk_postgres para que check_mk o OMD puedan verlo

`#  chmod 400 /usr/lib/check_mk_agent/plugins/mk_postgres` <br />

> Para el caso de postgres, en el archivo pg_hba.conf agregar los permisos de trust necesarios para el usuario postgres o psql (que estos son utilizados en el archivo) y desde el server requerido

> Para el caso de postgres, en el archivo pg_ident.conf dar los permisos necesarios a root para poder loguearse (solo si es necesario)

#### reiniciar los servicios

`#  sudo service postgresql restart` <br />
`# omd restart`

---

#### Nota: Para probar los plugins, al ser el bash shell, se pueden verificar asi

`# sh /usr/lib/check_mk_agent/plugins/mk_postgres`

---
Y... Listo  :metal: 


Welcome to the Dr.Scratch-Northeastern wiki!
## *1. Actualizar versión de mysql.*
En docker-compose.yml, cambiamos la versión de mysql a la 8.0.

```yml
`db:`
------->`image: mysql:8.0`
		`container_name: drscratchv3_database`
		`ports:`
		`- "3306:3306"`
```

Esto nos evitará problemas con algunos permisos de acceso:
drscratchv3_database | 2024-01-24T19:48:33.953389Z 17 [Note] Access denied for user 'root'@'localhost' (using password: NO)

==To address the 'root' authentication issue, I've upgraded the MySQL version to 8.0 in the 'docker-compose.yml' file. This adjustment resolves the problem of an empty password for the 'root' user during initialization.==

## *2. Cambiar el healtchcheck de docker-compose.yml*

Este es el Healtcheck antiguo:
``` yml
healthcheck:
	test: "/usr/bin/mysql -u root -p status"
	timeout: 40s
	retries: 10
```

Cambiar healtcheck por este: 
``` yml
healthcheck:
	test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
	timeout: 40s
	retries: 10
```
### Explicación encontrada: 
La razón por la cual el primer enfoque (`["CMD", "mysqladmin", "ping", "-h", "localhost"]`) funciona mientras que el segundo (`["CMD", "mysql", "-uroot", "-p${MYSQL_ROOT_PASSWORD}", "-e", "status"]`) no, podría deberse a las diferencias en la forma en que se realizan las verificaciones de healthcheck y cómo interactúan con el contenedor.

La diferencia clave entre los dos comandos es que el primero utiliza `mysqladmin ping` para verificar la conexión al servidor MySQL, mientras que el segundo intenta ejecutar una consulta de estado directamente utilizando `mysql -uroot -p${MYSQL_ROOT_PASSWORD} -e status`.

==El comando `mysqladmin ping` es una forma común de verificar la conexión a un servidor MySQL. Este comando devuelve un resultado simple, lo que facilita su uso en un healthcheck. Por otro lado, el comando `mysql -uroot -p${MYSQL_ROOT_PASSWORD} -e status` intenta ejecutar una consulta más detallada (`status`) y puede requerir más recursos o configuraciones adicionales.==


## *3. Cambiar settings.py (Solo para Linux)*

```python

`DATABASES = {`
		`'default': {`
		`'ENGINE': os.environ.get('DRSCRATCH_SQLENGINE'),`
		`'NAME': os.environ.get('DRSCRATCH_DATABASE_NAME'),`
		`'USER': os.environ.get('DRSCRATCH_DATABASE_USER'),`
		`'PASSWORD': os.environ.get('DRSCRATCH_DATABASE_PASSWORD'),`
------->`'HOST': os.environ.get('DRSCRATCH_DATABASE_NAME'),
		`'PORT': os.environ.get('DRSCRATCH_DATABASE_PORT'),`
		`'OPTIONS': {`
		`'autocommit': True,`
		`}`
	`}`
`}`

```

### Explicación encontrada:

`host.docker.internal` es una convención de nomenclatura especial proporcionada por Docker para permitir que los contenedores se comuniquen con servicios que se ejecutan en el host de la máquina donde se ejecuta Docker. Esta nomenclatura se utiliza para referenciar el host de la máquina principal desde dentro de un contenedor Docker.

Cuando un contenedor Docker se inicia, se encuentra en un entorno aislado, y generalmente no puede acceder directamente a los servicios que se ejecutan en el host. Sin embargo, en algunos casos, es útil que un contenedor pueda comunicarse con servicios del host, como bases de datos, servidores web, etc.

`host.docker.internal` se resuelve automáticamente a la dirección IP del host de la máquina. Esto significa que si configuras un contenedor para que use `host.docker.internal` como un nombre de host, se comunicará con el servicio correspondiente en el host de la máquina.

Por ejemplo, si tienes una base de datos MySQL ejecutándose en el host de tu máquina y un contenedor Docker que necesita acceder a esa base de datos, puedes configurar la conexión de la base de datos en el contenedor utilizando `host.docker.internal` como la dirección del servidor.

**==Ten en cuenta que esta funcionalidad está disponible en plataformas que admiten esta convención, como Docker Desktop en sistemas operativos Windows y macOS. En entornos basados en Linux, esta funcionalidad puede no estar disponible o puede requerir configuraciones adicionales dependiendo de la distribución y la versión de Docker.==**


En sistemas operativos Linux, la convención `host.docker.internal` no está disponible directamente como en Windows o macOS. Sin embargo, hay alternativas que puedes utilizar para lograr una comunicación efectiva entre contenedores y servicios en el host desde un contenedor. Aquí hay algunas opciones:


==**Usar el Nombre del Contenedor:** Si tus contenedores están en la misma red de Docker, puedes utilizar el nombre del contenedor como el host. Docker configura automáticamente la resolución de nombres para los contenedores dentro de la misma red.==

```python
'HOST': 'nombre_del_contenedor',
```

==Asegúrate de que tus contenedores estén en la misma red de Docker para que puedan resolverse por nombre.==

## *4. Añadir variables a docker-compose.yml*

``` yml
environment:
			- MYSQL_DATABASE=${DRSCRATCH_DATABASE_NAME}
	------> - MYSQL_USER=${DRSCRATCH_DATABASE_USER}
			- MYSQL_ROOT_PASSWORD=${DRSCRATCH_DATABASE_ROOT_PASSWORD}
	------> - MYSQL_PASSWORD=${DRSCRATCH_DATABASE_PASSWORD}
```

Para ver el valor de las variables de entorno: `docker exec drscratchv3_database  env`


# Una vez hecho y comprobado lo anterior ya podemos inicializar el proyecto

Docker and docker-compose are required to deploy local environment. Type next commands:


```
make build
make start
```






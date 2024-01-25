Welcome to the Dr.Scratch-Northeastern wiki!
## *1. Update mysql version.*
In docker-compose.yml, we change the mysql version to 8.0.

```yml
`db:`
------->`image: mysql:8.0`
		`container_name: drscratchv3_database`
		`ports:`
		`- "3306:3306"`
```

This will avoid problems with some access permissions:
drscratchv3_database | 2024-01-24T19:48:33.953389Z 17 [Note] Access denied for user 'root'@'localhost' (using password: NO)

==To address the 'root' authentication issue, I've upgraded the MySQL version to 8.0 in the 'docker-compose.yml' file. This adjustment resolves the problem of an empty password for the 'root' user during initialization.==

## *2. Change the healtchcheck of docker-compose.yml*

This is the old healthcheck:
``` yml
healthcheck:
	test: "/usr/bin/mysql -u root -p status"
	timeout: 40s
	retries: 10
```

Change healtcheck to this one:
``` yml
healthcheck:
	test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
	timeout: 40s
	retries: 10
```
### Explanation found: 
The reason why the first approach (`["CMD", "mysqladmin", "ping", "-h", "localhost"]`) works while the second one (`["CMD", "mysql", "-uroot", "-p${MYSQL_ROOT_PASSWORD}", "-e", "status"]`) no, it could be due to differences in the way healthchecks are performed and how they interact with the container.

The key difference between the two commands is that the first uses `mysqladmin ping` to verify the connection to the MySQL server, while the second attempts to run a status query directly using `mysql -uroot -p${MYSQL_ROOT_PASSWORD} -e status` .

==The `mysqladmin ping` command is a common way to verify the connection to a MySQL server. This command returns a simple result, making it easy to use in a healthcheck. On the other hand, the `mysql -uroot -p${MYSQL_ROOT_PASSWORD} -e status` command attempts to run a more detailed query (`status`) and may require more resources or additional configurations.==


## *3. Change settings.py (Linux only)*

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

### Explanation found:

`host.docker.internal` is a special naming convention provided by Docker to allow containers to communicate with services running on the host of the machine where Docker is running. This nomenclature is used to reference the host of the main machine from within a Docker container.

When a Docker container starts up, it is in an isolated environment, and generally cannot directly access services running on the host. However, in some cases, it is useful for a container to be able to communicate with host services, such as databases, web servers, etc.

`host.docker.internal` automatically resolves to the machine's host IP address. This means that if you configure a container to use `host.docker.internal` as a hostname, it will communicate with the corresponding service on the machine host.

For example, if you have a MySQL database running on the host of your machine and a Docker container that needs to access that database, you can configure the database connection to the container using `host.docker.internal` as the server address.

**==Please note that this functionality is available on platforms that support this convention, such as Docker Desktop on Windows and macOS operating systems. In Linux-based environments, this functionality may not be available or may require additional configurations depending on the distribution and Docker version.==**

On Linux operating systems, the `host.docker.internal` convention is not available directly as on Windows or macOS. However, there are alternatives you can use to achieve effective communication between containers and services on the host from a container. Here are some options:


==**Use Container Name:** If your containers are on the same Docker network, you can use the container name as the host. Docker automatically configures name resolution for containers within the same network.==

```python
'HOST': 'container_name',
```

==Make sure your containers are on the same Docker network so they can be resolved by name.==

## *4. Add variables to docker-compose.yml*

``` yml
environment:
			- MYSQL_DATABASE=${DRSCRATCH_DATABASE_NAME}
	------> - MYSQL_USER=${DRSCRATCH_DATABASE_USER}
			- MYSQL_ROOT_PASSWORD=${DRSCRATCH_DATABASE_ROOT_PASSWORD}
	------> - MYSQL_PASSWORD=${DRSCRATCH_DATABASE_PASSWORD}
```

To view the value of environment variables: `docker exec drscratchv3_database env`


# Once the above is done and verified we can initialize the project

Docker and docker-compose are required to deploy local environment. Type next commands:


```
make build
make start
```






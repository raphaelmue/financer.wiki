# Getting Started 🎉

This page is an installation guide for you to install financer on your server.

## Architecture 🏠

Financer is separated into a Spring backend application and a React frontend application. Both are part of this repository and can be independently deployed as a docker container.
The following code snippet is an example of a deployment that deploys frontend as well as backend in one single docker stack.

```yaml
version: "3"

services:
    server:
        image: raphaelmue/financer-server:latest
        container_name: financer-server
        restart: always
        ports:
            - 3000:3000

    client:
        image: raphaelmue/financer-client
        container_name: financer-client
        restart: always
        ports:
            - 8080:80
        links:
            - server
        volumes:
            - ./config.js:/usr/share/nginx/html/config.js
```

The server is now deployed at port 3000 and you can access the frontend at port 8080.

## Configuration ⚙

### Frontend configuration 🖼

For the frontend configuration, you can change the file `config.js` which is located in `/usr/share/nginx/html/config.js` for docker deployment. This contains the following configuration properties:

| Property Name | Type     | Default Value           | Allowed Values | Description |
| ------------- | -------- | ----------------------- | -------------- | ----------- |
| `serverUrl`   | `string` | `http://localhost:3000` | any            | This property contains base URL of the server without a `/` and the context path at the end. |

### Backend configuration 💻

The backend configuration can be changed by the administrator via the frontend. By changing the file `config.properties` (that is located in `~/.financer/config.properties`), you can adjust the configuration manually. The file contains the following properties:

| Property Name     | Type     | Default Value           | Allowed Values | Description |
| ----------------- | -------- | ----------------------- | -------------- | ----------- |
| `clientHost`      | `string` | `http://localhost:3000` | any            | URL of the frontend that is used for CORS. In order to allow all requests, set it to `ALLOW_ALL` |
| `defaultCurrency` | `string` | `USD`                   | Currency Codes | Default currency for the system. |
| `defaultLanguage` | `string` | `en`                    | `en`, `de`     | Default language for the system. |


### Database setup 🗃

Financer supports two types of databases:
- **H2**: The Java-based H2 database is the lightweight default database and can be used without any further configuration (see code snippet 1).
- **MariaDB**: MariaDB is an MySQL-based database that can handle lots of data. In order to use this, add the following environment variables to your docker container `financer-server` within your `docker-compose.yaml`.

```yaml
...
        environment:
            DB_DIALECT: org.hibernate.dialect.MariaDBDialect
            DB_DRIVER: org.mariadb.jdbc.Driver
            DB_URL: mariadb://localhost:3306/financer
            DB_USER: user
            DB_PASSWORD: password
...
```

Replace `DB_URL`, `DB_USER` and `DB_PASSWORD` with your own database configuration. Of course you can use the MariaDB as another docker container in your stack which would look like the following:

```yaml
services:
    server:
        image: raphaelmue/financer-server:latest
        container_name: financer-server
        restart: always
        ports:
            - 3000:3000
        environment:
            DB_DIALECT: org.hibernate.dialect.MariaDBDialect
            DB_DRIVER: org.mariadb.jdbc.Driver
            DB_URL: mariadb://financer_db:3306/financer
            DB_USER: root
            DB_PASSWORD: password

    mariadb:
        image: mariadb:latest
        container_name: financer_db
        ports:
            - 3306:3306
        environment:
            MYSQL_ROOT_PASSWORD: password
            MYSQL_DATABASE: financer
```
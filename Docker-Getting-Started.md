# Docker Getting Started
alexander171294 edited this page on Jun 3 · 25 revisions
WARNING the current image is in Alpha version, wich means it isn't prepared for production environment, we suggest you wait for beta release, the current version is fulled by bugs and feature pendings.

### Backend
First of all, suggest you create an instance of mysql, for example:

docker run -d -p 3307:3306 --name mysql-db -e MYSQL_ROOT_PASSWORD=321654987 -e MYSQL_DATABASE=poker mysql

### Api Server
This service, expose an api to frontend login/signup/lobby and security protocols. We suggest start this service first (you can instatiate more than one and balance load over kubernetes platform for example without problem) because this have a migration system for create database (Flyway).

In multi-instance mode we suggest you disable flyway migration once the database is created.

### Ports
Name	Port	Reason
RestApi	8083	Exposing rest api
Parameters
Name	Default value	Values	Description
SERVER_PORT	8083		The port used by backend
LOGGING_LEVEL	WARN	log4j levels	Output logging level
FLYWAY	true	true, false	Autogenerate database using migration scripts
SMTP	smtp.gmail.com		Smtp server for mails
EMAIL	web.poker@tandilserver.com		Email account
EMAIL_PASSWORD	your password		Email password
DB_URL	jdbc:mysql://127.0.0.1:3307/poker?autoReconnect=true	JDBC Connection URL	Database location
DB_USERNAME	root		The user of database
DB_PASSWORD	321654987		The password of database
CORS	http://localhost:4200		Allowed frontend domain
In the future we move the parameters in bold font to Docker Secrets.

### Example
docker run --name apiServer --env DB_URL="jdbc:mysql://192.168.1.189:3307/poker?autoReconnect=true&useSSL=false" -p 8083:8083 -it alexander171294/web-poker-api:latest

https://hub.docker.com/repository/docker/alexander171294/web-poker-api

Orchestrator
This service is for registry and handle room servers.

### Ports
Name	Port	Reason
HTTP	8082	Exposing Http services
HTTP	8045	Exposing Socket services
Parameters
Name	Default value	Values	Description
SERVER_PORT	8082		The port used by backend for expose http endpoints
LOGGING_LEVEL	log4j levels		Output logging level
CORE_POOL_SIZE	4	[number > 0]	Quantity of threads to handle rooms requests
MAX_POOL_SIZE	10	[number]	Max thread of pool before queuing.
ORCHESTRATOR_LISTEN_PORT	8045		Port of socket listen.
DB_URL	jdbc:mysql://127.0.0.1:3307/poker?autoReconnect=true		JDBC Database url connection
DB_USERNAME	root		username of database
DB_PASSWORD	321654987		password of database
In the future we move the parameters in bold font to Docker Secrets.

### Example
docker run --name orchestrator --env DB_URL="jdbc:mysql://192.168.1.189:3307/poker?autoReconnect=true&useSSL=false" -p 8082:8082 -p 8045:8045 -it alexander171294/web-poker-orchestrator

https://hub.docker.com/repository/docker/alexander171294/web-poker-orchestrator

### RoomServer
This service represent a Sit n' Go room with one table, if you want to add tables, only need is instantiate another room server in another port.

### Ports
Name	Port	Reason
HTTP	8081	Exposing Websocket Endpoint
Parameters
Name	Default value	Values	Description
SERVER_PORT	8082		The port used by backend for expose http endpoints
CONFIG_FILE	/home/roompoker/dataSave		The location of signup room to orchestrator info.
LOGGING_LEVEL	log4j levels		Output logging level
ROOM_NAME	Probando Room		The name of the room in lobby list.
ACCESS_PASSWORD	389874125		This is for re-login room server in orchestrator
SECURITY_TOKEN			?
MAX_PLAYERS	10		Max player in this table, (we suggest you don't change this value in ALPHA versions because the frontend doesn't support this parameter)
DESCRIPTION	Testing server, description		Description of this room (for example for detail game mode in the future).
MIN_CHIPS_FOR_ACCESS	250	[number]	Minimum chips to deposit in room
SERVER_PUBLIC_IP	127.0.0.1	[IPv4]	The public ip of this server for accesing
RECOVERY_EMAIL	youremail@gmail.com	[email]	If you restart the server and loss the password you can use this email for recover access
ORCHESTRATOR_LISTEN_PORT	8045		The socket port of orchestrator
ORCHESTRATOR_IP	127.0.0.1	[IPv4]	The internal orchestrator ip for server-to-server connection
In the future we move the parameters in bold font to Docker Secrets.

### Example
docker run --name room-poker --env ORCHESTRATOR_IP="192.168.1.189" -p 8081:8081 -it alexander171294/web-poker-room

https://hub.docker.com/repository/docker/alexander171294/web-poker-room

### Frontend
We recommend you rebuild the client (changing environment.prod.ts file) and don't use the docker image, but for debug purposes you can use it:

docker run --name poker-client -p 80:80 -it alexander171294/web-poker-client

This image point to: http://web-poker.tandilserver.com:8083/ then for use local you need to edit hosts file (in linux /etc/hosts) to add the web-poker.tandilserver.com domain.

### Rebuild
### Backend

To rebuild any backend, you need to install maven and then run this commands:

mvn clean package

And run usinge docker:

docker build -t web-poker-room .
docker rm room-poker
docker run --name room-poker --env ORCHESTRATOR_IP="192.168.1.189" -p 8081:8081 -it room-poker
Also you can run using java:

java -jar target/room-0.0.1.jar

### Frontend

To rebuild frontend you need to install node and then in frontend/newClient:

ng build --prod
docker build -t web-poker-client .
docker rm poker-client
docker run --name poker-client -p 80:80 -it web-poker-client
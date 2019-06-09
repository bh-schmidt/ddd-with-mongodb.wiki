# Running With Docker

To run the project using Docker you will need follow the following steps.

#### Requirements

> docker 18.19.6 or higher.

> docker-compose 1.17.1 or higher.

***

## 1. Publish your code

Publish your code setting the configuration to `Release`

`dotnet publish -c Release`

Copy the files into the folder `docker/application/app`.

## 2. Create the network.

Open your bash and create your network.

`docker network create --subnet 172.20.0.0/16 mongodb-network`

## 3. Run your Mongo container

Open your bash and go to folder `docker/mongodb` 

Run the docker-compose

`docker-compose up -d --force-recreate --build`

## 4. Run your dotnet container

Open your bash and go to folder `docker/application`

Run the docker-compose

`docker-compose up -d --build --force-recreate`

## 5. Done

You can access the application by the port `8085` and the database by the port `27017` of your local network.

Also you can see if it's ok by running `docker ps`

The expected is 

aspnet-application: `0.0.0.0:8085->80/tcp`

mongodb: `0.0.0.0:27017->27017/tcp`
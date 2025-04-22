## Use the Docker development environment 
To have an instant Docker development environment, run the following terminal command:<br> `./start-docker.sh` 

## What is inside the Docker development environment? 
Inside the standard Docker development environment there is a container that runs the shop and a second container that runs the database.

The shop container is based on the php:8.1-apache image. It is built together inside a docker file where other dependencies are installed. At the end it will run the entrypoint.sh. The entrypoint will set variables, set config files, install composer dependencies and give read/write access to the shop. 

The database is just a simple mysql:8.0 image that is only built inside the compose file. You can find the credentials for the database in the .env.example file.


## I want to use the web setup
To use the web setup, just go to `http://127.0.0.1:8080/setup` and run the web setup. The database credentials and the O3ShopConfig are in the .env.example. Just copy and paste them into the appropriate fields in the web setup.


## What if I want to use my own Docker environment? 
This is easy. Just paste your docker-compose.yml and dockerfile and run it from your docker-compose file.
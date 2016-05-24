# Project global architecture

The project architecture has been created using our tool Endurance. It creates Docker containers. Please refer to the Endurance project to see how it works. You can contribute to the tool and make pull requests.

[Endurance](https://github.com/florianduport/endurance)


# API container

The API is a Sails application. it's goal is to expose data for the Angular Application. 

# Front container

The front container uses a Nginx server to expose an Angular (client side) application. This application uses the API to interact with the database.

The application uses Grunt to detect all the modifications you do on files in the /front/src/app folder and publish it to the /front/src/dist folder which is exposed by Nginx.

# DB container

The db container hosts a MongoDB database, you can connect to it using any tool like Robomongo
# Project global architecture

The project architecture has been created using our tool Endurance. It creates Docker containers. Please refer to the Endurance project to see how it works. You can contribute to the tool and make pull requests.

[Endurance](https://github.com/florianduport/endurance)


# API container

The API is a Sails application. it's goal is to expose data for the Angular Application. 

# Front container

The front container uses a Nginx server to expose an Angular (client side) application. This application uses the API to interact with the database.

The application uses Grunt to detect all the modifications you do on files in the /front/src/app folder and publish it to the /front/src/dist folder which is exposed by Nginx.

The Angular Application will use the routing module of angular to handle a multiple pages website.

https://docs.angularjs.org/tutorial/step_09

The Angular Application will use the REST API exposed by Sails.

https://docs.angularjs.org/tutorial/step_13

# DB container

The db container hosts a MongoDB database, you can connect to it using any tool like Robomongo

# I18N

We will be using the I18N module in AngularJS to manage multilanguage. @florianduport will be providing the french translation.

https://docs.angularjs.org/guide/i18n
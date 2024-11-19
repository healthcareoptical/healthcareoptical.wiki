Welcome to the healthcareoptical wiki!
The project is written in javascript using the express framework.
It is going to serve as the backend of Health Care Optical website. It is a RESTful API performing CRUD action to support the functionalities of Health care optical web-site.

Here is the structure of the application:
The entry point of the application is index.js, then, base on the incoming path, it will be redirect to different routes.
The routes are stored in the route folder. When the request goes to the designated route, the router will route the request to different methods in controller base on the request method.

In the controller, basic validation will be performed to validate if the request is valid. If the request is valid, the controller will then send the request data to services layer to perform different actions.

In the service, basically, the service is the layer which connect to the database, it can perform actions like read data, update data, delete date or insert data.

Finally, if there is error during any of the above step, it will call the express next function to return the error back as a response. Otherwise it will return a success response


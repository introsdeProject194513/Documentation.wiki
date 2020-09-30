This project is made of different components and different technologies have been used for the development.

1. The SOAP WS that exposes the service for retrieving patient's personal data has been developed in **Java** using the **Spring Boot** framework and **Maven** for managing the dependencies.
2. The GP's EHR software is developed in **Python** using two frameworks, one on top of the other: **Django** and **Django Rest Framework**.
3. The underlying database, for performance reasons and for being almost instant to set up, is a **SQLite** Database.
4. The API-Led connectivity and all its APIs are developed using Anypoint Studio as an IDE for the **Mulesoft** integration platform. The APIs specifications are hosted on the Mulesoft Anypoint Platform, whilst the code run in a Mulesoft 3.9.0EE runtime.
5. The SOAP WS mocking the NHR components is hosted on **Heroku** 
6. To test the REST requests and to mock the existence of external consumer applications I used the **Postman** tool.
# Entity classes
The entities of the application are described below

## News

Classes representing the resources of the news agency.


![News Classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/1f0eedcd-c329-490e-9fef-5f0a4a23d32c)

## Users

Class representing the type of users currently using the system

**Users are differentiated solely by the 'type' enum.**

The discrimination of functions between users is done at the authentication layer.
Depending on the value of the 'type' enum ( e.g. Journalist ) a user receives a Role based JWT token
that will enable him to access the corresponding Endpoints that provide the user with the required functionality.

![User classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/52009194-b58e-47d2-813c-5c174a0eb927)

## Database 

![ER Diagram](https://github.com/ttomtsis/newspaper-app/assets/101430953/30ee8fcf-cf05-42f7-bc0c-23c883f1da3c)

# Entity classes
First of all the entity classes that are going to be saved in the database are going to be defined

## News

Classes representing the resources of the news agency.


![News Classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/be2db427-277d-4214-85e9-69e2a9f59515)

## Users

Class representing the type of users currently using the system
Users are differentiated solely by the 'type' enum.

The discrimination of functions between users is done at the authentication layer.
Depending on the value of the 'type' enum ( e.g. Journalist ) a user receives a Role based JWT token
that will enable him to access the corresponding Endpoints that provide the user with the required functionality.

![User classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/52009194-b58e-47d2-813c-5c174a0eb927)



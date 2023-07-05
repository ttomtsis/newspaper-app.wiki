# Entity classes
The entities of the application, used to describe news resources and users

## News

Classes representing the resources of the news agency.

## Users

Class representing the type of users currently using the system

**Users are differentiated solely by the 'role' enum.**

The discrimination of functions between users is done at the authentication layer.
Depending on the value of the 'type' enum ( e.g. Journalist ) a user receives a Role based JWT token
that will enable him to access the corresponding Endpoints that provide the user with the required functionality.

![Entity Classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/8a537060-193b-49ce-b225-f99c45ba166d)

## Database 

Below is an ER diagram to further explain the core entity design

![ER Diagram](https://github.com/ttomtsis/newspaper-app/assets/101430953/3e0ba2c3-0bb5-4b30-be01-44a763396381)

# Resource representation classes

Resources are represented and linked following the HATEOAS approach 

## Representation Models

![Representation Classes ( models )](https://github.com/ttomtsis/newspaper-app/assets/101430953/d4f62900-a150-406c-b0f7-67a4cf243f8f)

## Representation Model Assemblers

# REST Controllers

![REST Controller Classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/b313cd00-cff9-4922-bad5-ff164565b16c)
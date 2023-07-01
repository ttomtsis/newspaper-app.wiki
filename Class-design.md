# Entity classes
The entities of the application, used to describe resources and users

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

![ER Diagram](https://github.com/ttomtsis/newspaper-app/assets/101430953/884276c0-b262-4aa4-90d2-e8b48ce009a7)

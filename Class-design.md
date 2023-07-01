# Entity classes
The entities of the application are described below

## News

Classes representing the resources of the news agency.


![News Classes](https://github.com/ttomtsis/newspaper-app/assets/101430953/1f0eedcd-c329-490e-9fef-5f0a4a23d32c)

## Users

Class representing the type of users currently using the system

**Users are differentiated solely by the 'role' enum.**

The discrimination of functions between users is done at the authentication layer.
Depending on the value of the 'type' enum ( e.g. Journalist ) a user receives a Role based JWT token
that will enable him to access the corresponding Endpoints that provide the user with the required functionality.

![User class](https://github.com/ttomtsis/newspaper-app/assets/101430953/5a847602-32c6-474e-ac76-5f03edc75919)

## Database 

![ER Diagram](https://github.com/ttomtsis/newspaper-app/assets/101430953/884276c0-b262-4aa4-90d2-e8b48ce009a7)

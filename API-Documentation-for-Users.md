## Login
### POST Request
### URL: localhost:3000/authenticate

### Sample Response
#### It will allow the user to sign in if it is already available in the database. 

## Create User
### POST Request
### URL: localhost:3000/register

### Sample Response
#### If the user is not available in the database, Sign Up options is used to register. The user name, password and the email address is asked to input into the database. Passwords are stored hashed for security purpose
 
[{
    "_id" : ObjectId("5a1cbae0434bfb25b445bd60"),
    "username" : "prachi",
    "password" : "$2a$10$F3PxPm8AjzcgTpfBeWe5e.N/GdA0qe3VABtBPAyZsZsKvPNFAiD5G",
    "email" : "prachipdesai@ufl.edu",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d9844cc5d9521fc0be0c0"),
    "username" : "akshay",
    "password" : "$2a$10$yg.ARHT0y/iuyA2FBkrJheOI1ae6WZgPQ6PDqX7ziZRSXrYiMXrKG",
    "email" : "akshayrawat@ufl.edu",
    "__v" : 0
},

{
    "_id" : ObjectId("5a1d9852cc5d9521fc0be0c1"),
    "username" : "himanshu",
    "password" : "$2a$10$qW/XLidDqTUuuzsOetjOSOLTeoP6WE5bQW9wU9lSMwqA7VBELpK9W",
    "email" : "thimansh@ufl.edu",
    "__v" : 0
}]
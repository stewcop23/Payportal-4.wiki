I have created two kinds of Users:
1. Admin
2. CardHolders

Both of these types of users are children of the `User` Class

# Users
This is the parent class for the `Admin` and `CardHolder` classes, therefore it has the majority of the methods that provide the basic functionality

## Attributes

All users have the attributes:
* Username
* Password
* isLogged

There is also a static `user` ArrayList that contains all of the current users

## User(String,String,Scanner,boolean)
This is the basic constructor for the `User` class. The scanner is used to take input via the command line if the user is missing any information. The boolean determines if this is a new user, and a file should be created for it, or if this user already exists, and the program should look for that file instead.

## login(String,String)

inputs are `username` and `password` respectively. if these match what is on file for this user, this user's `isLogged` boolean is set to true.


## Getters
get methods exist for many of the variables stored by a User, these variables include:
* Username
* Password
* UserArray
* islogged
* UserIndex
* Current logged in user

# CardHolder
Cardholders are similar in a lot of ways to users, but with some key differences, these users can have cards.
## Attributes
(in addition to the ones from its parent class)
* Name
* Email
* Phone number

## createCard(Card)
this is one of the methods that took the longest to develop. it takes the specified file, creates a copy of it, then copies that info back into the original file, bt with a new card added to the file.
# Admin

should at some point be able to change any info about any user, but that's not fully implemented at this point.
largely the same as its parent class.
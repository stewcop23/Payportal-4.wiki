I have created two kinds of Users:
1. Admin
2. CardHolders

Both of these types of users are children of the `User` Class

# Users
This is the parent class for the `Admin` and `CardHolder` classes, therefore it has the majority of the methods that provide the basic functionality. Has a class structure of:

|User|
|----|
|- username : String <br/> - password : String <br/> - isLogged : boolean <br/> -~ scan: Scanner <br/> -~  users : ArrayList\<User\>|
|+ User(username : String, password : String, a : Scanner, cfile : boolean) <br/> + login(uname : String, password : String) : boolean  <br/> + type() : String  <br/> + setLogged(log : boolean) : void <br/> + isLogged() : boolean <br/> + changePassword(newPassword : String) : void <br/> + getUsername() : String <br/> + getPassword() : String <br/> +~ getUserArray() : ArrayList\<User\> <br/> + updateFile(file : File,user : User, info : String) : void <br/> + updatefile(file : File, user : User, info : String, newline : boolean) : void <br/> +~ addToArray(user : User) : void <br/> +~ duExist(uname : String) : boolean <br/> +~ getUserIndex(uname : String) : int <br/> +~ findUser(uname : String) : User <br/> +~ getLoggedInUser(): User <br/> + toString() : String |


# CardHolder
Cardholders are similar in a lot of ways to users, but with some key differences, these users can have cards.
|CardHolder|
|-|
|- name : String  <br/> - email : String <br/> - phonenumber : String <br/> -  cards : ArrayList\<Cards\> |
|+ CardHolder(username : String, password : String, name : String, email: String, phoneNumber : String, a : Scanner, cfile : boolean) <br/> + type() : String <br/> + getName() : String  <br/> + setName(name : String) : void <br/> + getEmail : String <br/> + setEmail(email : String) : void <br/> + getPhoneNumber() :String <br/> + setPhoneNumber(phoneNumber : String) : void <br/> + createCard(card : Card) : void <br/> + addCard(card : Card) : void <br/> + getCards() : ArrayList\<Card\> |


# Admin

|Admin|
|-|
| (has no new attributes)|
|+ Admin(username : String, password : String, a : Scanner, cfile : boolean) <br/> + type() : String |

should at some point be able to change any info about any user, but that's not fully implemented at this point.
largely the same as its parent class.
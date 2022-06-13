I have created two kinds of Users:
1. Admin
2. CardHolders

Both of these types of users are children of the `User` Class

# Users
This is the parent class for the `Admin` and `CardHolder` classes, therefore it has the majority of the methods that provide the basic functionality. Has a class structure of:

|User|
|----|
|- username : String <br/> - password : String <br/> - isLogged : boolean <br/> -~ scan: Scanner <br/> -~  users : ArrayList\<User\>|
|+ User(String,String,Scanner,boolean) <br/> + login(String,String) : boolean  <br/> + type() : String  <br/> + setLogged(boolean) : void <br/> + isLogged() : boolean <br/> + changePassword(String) : void <br/> + getUsername() : String <br/> + getPassword() : String <br/> +~ getUserArray() : ArrayList\<User\> <br/> + updateFile(File,User,String) : void <br/> + updatefile(File,User,String,boolean) : void <br/> +~ addToArray(User) : void <br/> +~ duExist(String) : boolean <br/> +~ getUserIndex(String) : int <br/> +~ findUser(String) : User <br/> +~ getLoggedInUser(): User <br/> + toString() : String |


# CardHolder
Cardholders are similar in a lot of ways to users, but with some key differences, these users can have cards.
|CardHolder|
|-|
|- name : String  <br/> - email : String <br/> - phonenumber : String <br/> -  cards : ArrayList\<Cards\> |
|+ CardHolder(String,String,String,String,String,Scanner,boolean) <br/> + type() : String <br/> + getName() : String  <br/> + setName(String) : void <br/> + getEmail : String <br/> + setEmail(String) : void <br/> + getPhoneNumber() :String <br/> + setPhoneNumber(String) : void <br/> + createCard(Card) : void <br/> + addCard(Card) : void <br/> + getCards() : ArrayList\<Card\> |


# Admin

|Admin|
|-|
| (has no new attributes)|
|+ Admin(String,String,Scanner,boolean) <br/> + type() : String |

should at some point be able to change any info about any user, but that's not fully implemented at this point.
largely the same as its parent class.
I have created two kinds of Users:
1. Admin
2. CardHolders

Both of these types of users are children of the `User` Class

# Users
This is the parent class for the `Admin` and `CardHolder` classes, therefore it has the majority of the methods that provide the basic functionality. Has a class structure of:

|User|
|----|
|- String username <br/> - String password <br/> - boolean isLogged <br/> -~ Scanner scan <br/> -~ ArrayList<User> users|
|+ User(String,String,Scanner,boolean) <br/> + boolean login(String,String) <br/> + String type() <br/> + setLogged(boolean) <br/> + boolean isLogged() + changePassword(String) <br/> + String getUsername() <br/> + String getPassword() <br/> +~ ArrayList<User> getUserArray() <br/> + updateFile(File,User,String) <br/> + updatefile(File,User,String,boolean) <br/> +~ addToArray(User) <br/> +~ boolean duExist(String) <br/> +~ int getUserIndex(String) <br/> +~ User findUser(String) <br/> +~ User getLoggedInUser() <br/> + String toString()|

\+ public 

\- private

~ static


# CardHolder
Cardholders are similar in a lot of ways to users, but with some key differences, these users can have cards.
|CardHolder|
|-|
|- String name <br/> - String email <br/> - String phonenumber <br/> - ArrayList<Cards> cards|
|+ CardHolder(String,String,String,String,String,Scanner,boolean) <br/> + String type() <br/> + String getName() <br/> + setName(String) <br/> + String getEmail <br/> + setEmail(String) <br/> + String getPhoneNumber() <br/> + setPhoneNumber(String) <br/> + createCard(Card) <br/> + addCard(Card) <br/> + ArrayList<Card> getCards()|


# Admin

|Admin|
|-|
| (has no new attributes)|
|+ Admin(String,String,Scanner,boolean) <br/> + String type()|

should at some point be able to change any info about any user, but that's not fully implemented at this point.
largely the same as its parent class.
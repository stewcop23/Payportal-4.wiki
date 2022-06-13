`GUI.java` is where most of the UI happens, it is run automatically once `Main.java` has collected all of the users

All of the `GUI$1.class` files are all of the `actionListeners` needed.

|GUI|
|-|
|+~ loggedin : boolean <br/> +~ frame : Jframe |
|+~ main(args : String[]) : void <br/>  +~ login() : void <br/>  +~ errorMsg(msg : String): void <br/>  +~ mainGUI(user : User): void |

## main(args : String[])

Creates the first screen that a user would see, and allows the user to either create a new account or log in to an existing one. If a user logs into an account or creates a new one, this window is closed and 'mainGUI()` is called with either the logged-in user or the freshly created one.

## errorMsg(msg : String)

the method that is called if anything goes wrong, the inputted string should be the error, this string is then displayed to the user in a pop-up format.

**Known bugs**: ok button takes up the entire frame, which makes reading the error diffcult.

## login()
Opens a new window that allows the user to input a user name and password, if the username doesn't exist, or the password doesn't match the one on file, an error is thrown using `errorMsg(String)`.

## mainGUI(user : User)
This is the screen that is shown to a user who has either just logged in, or to a user who has just created a new account. The buttons on the left allow the user to create new cards. Clicking on any of these cards will result in the relevant info being displayed in the centre of the screen.


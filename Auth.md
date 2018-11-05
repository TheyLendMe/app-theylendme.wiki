### Auth
It's an [static class] (all the methods are static)

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):  
All methods are static(#methods), and:
- **login** ({String email, String pass, bool google = false, bool facebook = true) async : must select an optional parameter, if you want sig-in with google (google : true), with facebook (facebook : true) with email and password (email : "**something**" : password : "**something**")
- **_googleAuth** () async: it will make the google login
- **_emailAAuth** () async: it will make the email login
- **emailRegister** () async: it will make the email register, after it is complete it will make a login(email, password)
- **signOut** () async: it will signout and remove the sharedPreferences of the app.
- **_checkFirstLogin** () async: will check if it is the first time that the user has successfully login
- **_firstSteps** () async: will save the user information if it has been the first successfully login
- **_firstSuscribe** () async: will suscribe to the topics that it need for notifications **(no se usa por ahora)**
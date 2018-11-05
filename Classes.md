# Classes

## /index:

- [Obj](#obj)
	- [UserObject](#userobject)
	- [GroupObject](#groupobject)
- [Entity](#entity)
	- [User](#user)
	- [Group](#group)

## Obj
It's an [abstract class](https://www.dartlang.org/guides/language/language-tour#abstract-classes).

##### [Private parameters](https://www.dartlang.org/guides/language/language-tour#libraries-and-visibility):
- int **_idObject**: object's ID on our database
- ObjState **_objState**: class that stores
	- an state (either DEFAULT, REQUESTED, LENT, BORROWED or CLAIMED) 
	- an ID parameter (idRequest, idLoan, ...)
- Entity **owner**: either a User or a Group
- ObjType **_type**: either USER_OBJECT or GROUP_OBJECT
- int **_amount**: the of items associated with that object

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):
- **claimObj**({String claimMsg}): request someone (User or Group) to return one of your objects. claimMsg optional
- **delObj**(): delete one of your objects
- **lendObj**(): accept someone's (User or Group) request to lend him/her/them one of your objects
- **markAsReturned**(): mark one of your objects as returned, so its state changes back to DEFAULT.
- **requestObj**(int amount=1): request one (or any amount) of someone's (User or Group) objects
- **updateObj**(String name, String desc, int amount, File image): update information about one of your objects
	- its name
	- a short description about it
	- how many of it there are
	- its nice-looking image
- List<Obj> **getObjects**(): _**static**_ we get all the possible objects from the database 

### UserObject
This class [extends](https://www.dartlang.org/guides/language/language-tour#extending-a-class) from Obj.

##### [Instance variables](https://www.dartlang.org/guides/language/language-tour#instance-variables):  
Its [constructor](https://www.dartlang.org/guides/language/language-tour#constructors) sets its **_type** as USER_OBJECT.

- Mandatory parameters:
	- int **idObject**: object's ID on our database
	- String **name**: object's name
	- User **owner**: the User that owns the object

- [Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	- String **desc**: a short description about the object
	- String **image**: object's nice-looking image. Its [default value](https://www.dartlang.org/guides/language/language-tour#default-parameter-values) is null
	- ObjState **objState**: class that stores the object's state and any ID parameter it would need.
        - int amount: the amount of items associated with that object

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):  
The same as [Obj](#methods).

### GroupObject
This class [extends](https://www.dartlang.org/guides/language/language-tour#extending-a-class) from Obj.

##### [Instance variables](https://www.dartlang.org/guides/language/language-tour#instance-variables):
Its [constructor](https://www.dartlang.org/guides/language/language-tour#constructors) sets its **_type** as GROUP_OBJECT.

- Mandatory parameters:
	- int **idObject**: object's ID on our database
	- String **name**: object's name
	- User **owner**: the Group that owns the object

- [Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	- String **desc**: a short description about the object
	- String **image**: object's nice-looking image. Its [default value](https://www.dartlang.org/guides/language/language-tour#default-parameter-values) is null
	- ObjState **objState**: class that stores the object's state and any ID parameter it would need.

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):  
The same as [Obj](#methods), and:

- **groupObjectRequest**(): //TODO

## Entity
It's an [abstract class](https://www.dartlang.org/guides/language/language-tour#abstract-classes).

##### [Private parameters](https://www.dartlang.org/guides/language/language-tour#libraries-and-visibility):
- Mandatory parameters:
	- dynamic **_idEntity**: entity's ID on our database
	- String **_name**: entity's name
	- EntityType **_type**: either USER or GROUP

- [Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	- String **_email**: either USER's or GROUP's email
	- String **_img**: either USER's or GROUP's image URL
	- String **_info**: either USER's or GROUP's short description
	- String **_tfno**: either USER's or GROUP's phone number

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):
- **addObject**(String name, int amount, {String info, File img}): upload an either USER's or GROUP's object. name and amount are required, info and img are optional
- **getClaims**(): returns the either USER's or GROUP's list of claimed Objs
- **getLoans**(): returns the either USER's or GROUP's list of borrowed Objs
- **getObjects**(): returns the either USER's or GROUP's list of owned Objs
- **getRequests**(): returns the either USER's or GROUP's list of //TODO
- **getReturns**(): returns the either USER's or GROUP's list of //TODO
- **updateInfo**(String nickName, String info, String email, String tfno, File img): update information about either a USER or a GROUP
	- either USER's or GROUP's name
	- a short description about the USER or the GROUP
	- either USER's or GROUP's email
	- either USER's or GROUP's phone number
	- either best USER's selfie :wink: or GROUP's best group-photo / logo

### User
This class [extends](https://www.dartlang.org/guides/language/language-tour#extending-a-class) from Entity.

##### [Instance variables](https://www.dartlang.org/guides/language/language-tour#instance-variables):  
Its [constructor](https://www.dartlang.org/guides/language/language-tour#constructors) sets its **_type** as USER.

- Mandatory parameters:
	- int **idEntity**: user's ID on our database
	- String **name**: user's name

- [Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	- String **email**: user's email
	- String **tfno**: user's phone number
	- String **info**: user's short description
	- String **img**: user's best selfie as an image URL

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):  
The same as [Entity](#methods-3), and:

- **getNotTopics**(): returns a list of topics the user is suscribed to
- **createGroup**({String groupName, String info, String email, String tfno, bool autoloan = false, bool private = false, File img}): create a new group. groupName, info, email, tfno and img are optional. there are two parameters more:
	- bool autolan: let group's members to borrow its objects automatically. False by default
	- bool private: group's visibility. False by default
- **joinGroup**(): join an existing group
- List<Obj> **getMyRequests**(): get the request that i have made to other objects
- List<Obj> **getMyClaims**(): get the claims that they have made to me.

### Group
This class [extends](https://www.dartlang.org/guides/language/language-tour#extending-a-class) from Entity.

##### [Instance variables](https://www.dartlang.org/guides/language/language-tour#instance-variables):  
Its [constructor](https://www.dartlang.org/guides/language/language-tour#constructors) sets its **_type** as GROUP.

- Mandatory parameters:
	- int **idEntity**: group's ID on our database
	- String **name**: group's name

- [Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	- String **email**: group's email
	- String **tfno**: group's phone number
	- String **info**: group's short description
	- String **img**: group's best selfie as an image URL
	- bool **autolan**: let group's members to borrow its objects automatically. False by default
	- bool **private**: group's visibility. False by default

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):  
The same as [Entity](#methods-3), and:

- **addUser**(User newUser): add a new user to the group
- **delUser**(): delete an user from the group
- **getUsers**(): returns a list of the users in the group
- **addAdmin**(User u): set an user as the administrator of the group
- **delGroup**(): delete group

### AUTH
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

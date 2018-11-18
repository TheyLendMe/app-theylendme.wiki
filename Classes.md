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

- **requestAsAMember**(): request an object from your group. Optional parameters are amount (default is 1), msg and context.
- **requestAsAUser**(): request an object from other grpup as a User. Optional parameters are amount (default is 1), msg and context.
- **requestAsAUser**(): request an object from other grpup as a User. Optional parameters are amount (default is 1), msg and context.
- **requestObj**(): (IMPORTANT OVERRIDE) request an object from other group as a Group. You must pass the requester group. Optional parameters are amount (default is 1), msg and context.
	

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



ObjState:

# Classes

## /index:


- [ObjState](#objState)
	- [GroupObjState](#groupObjState)

## ObjState 
Is a class used for knowing the actual state of an Obj. The obj could be LENT, REQUESTED, CLAIMED OR DEFAULT (StateOfObject)


##### [Instance variables](https://www.dartlang.org/guides/language/language-tour#instance-variables):  
Its [constructor](https://www.dartlang.org/guides/language/language-tour#constructors).

-Mandatory parametes:
-[Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	-StateOfObject **state** = StateOfObject.DEFAULT 
	-Entity **actual** 
	-Entity **next** 
	-int **id**
	-int **amount** 
	-String **msg** 
	-dynamic **date**
	-int **fromID**



##### [Private parameters](https://www.dartlang.org/guides/language/language-tour#libraries-and-visibility):

- StateOfObject **_state**: by default the state will be StateOfObject.DEFAULT
- String **_msg**: Used when the object has a different state than Default because the creator of that state has sent any message (if the state is Default it will be null)
- Entity **_actual**: Is the current entity that has the object (not the owner)
- Entity **_next**: It is the Entity that is going to have the object, when the state has finished (if the state is Default it will be null)
- Date **_date**: It is the date when the State was created (if the state is Default it will be null)
- int **_amount**: the amount of items that have been moved with that state. (if the state is Default it will be null)
- int **_fromID**: In case that the state have been generated by other state, this ID will represent the "father" of this state. Only happens when State.Claim have been created.(if the state is Default it will be null)

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):

- **isMine** falta
- getters and setters



### GroupObjState
This class [extends](https://www.dartlang.org/guides/language/language-tour#extending-a-class) from ObjState.

##### [Private parameters](https://www.dartlang.org/guides/language/language-tour#libraries-and-visibility):

-User **_actualUser**: It is the current User that owns the object
-User **_nextUser**: It is the next User that will own the object


-Mandatory parametes:
-[Optional named parameters](https://www.dartlang.org/guides/language/language-tour#optional-named-parameters):
	-THE SAME AS #ObjState
	-User **actualUser** 
	-User **nextUser** 

##### [Methods](https://www.dartlang.org/guides/language/language-tour#methods):
-getters and setters
-bool **intraGroup**(): will check if the state is created inside a Group
-bool **notFromGroup**(): will check if the state is created from a Group to a User or from a User to a Group 
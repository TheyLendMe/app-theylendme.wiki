## /index:

- 1 Usuarios  
	- 1.1 Acciones de usuarios  
		- 1.1.1 Gestión de usuarios  
			- [1.1.1.1 Login/Register](#1-1-1-1-Login-Register)  
			- [1.1.1.2 Modificar perfil de usuario](#modificarperfilusuario)
			- [TODO 1.1.1.3 Borrar usuario](#borrarusuario)  
		- 1.1.2 Gestión de objetos  
			- [1.1.2.1 Crear objeto](#)  
			- [1.1.2.2 Modificar propiedades de objeto](#)   
			- [1.1.2.3 Borrar objeto](#)  
			- [1.1.2.4 Solicitar objeto](#)  
			- [1.1.2.5 Aceptar solicitud](#)  
			- [1.1.2.6 Rechazar/Borrar solicitud de préstamo](#)  
			- [1.1.2.7 Reclamar un préstamo](#)  
			- [TODO 1.1.2.8 Borrar reclamación](#)  
			- [1.1.2.9 Devolver un objeto](#)  
			- [TODO 1.1.2.10 Añadir un tag a un objeto](#)  
			- [TODO 1.1.2.11 Eliminar un tag de un objeto](#)  
	- 1.2 Getters de usuarios  
		- 1.2.1 Sin autentificación  
			- [1.2.1.1 Ver objetos](#)  
			- 1.2.1.2 Ver objetos de un usuario  
				- [1.2.1.2.1 Ver objetos](#)  
				- [1.2.1.2.2 Ver objetos v2](#)  
			- [TODO 1.2.1.3 Buscar objetos por tag](#)  
		- 1.2.2 Con autentificación de cualquier usuario  
			- [1.2.2.1 Ver info del usuario](#)  
			- [TODO 1.2.2.2 Ver estadisticas de usuario](#)  
		- 1.2.3 Con autentificación del usuario a ver (Privados)  
			- [1.2.3.1 Ver inventario del usuario](#)  
			- [1.2.3.2 Ver solicitudes de préstamo](#)  
			- [1.2.3.3 Ver préstamos realizados](#)  
			- [1.2.3.4 Ver reclamaciones](#)  
			- [TODO 1.2.3.5 Ver los tags de un objeto](#)  
			- [TODO 1.2.3.6 Ver historial de un objeto](#)  
			- [TODO 1.2.3.7 Ver historial completo](#)  
- 2 Grupos  
	- 2.1 Acciones de grupos  
		- 2.1.1 Gestión de grupos  
			- [2.1.1.1 Crear un grupo](#)  
			- [2.1.1.2 Modificar perfil de grupo](#)  
			- [2.1.1.3 Borrar grupo](#)  
			- [2.1.1.4 Solicitar unirse a un grupo](#)  
			- [2.1.1.5 Aceptar solicitud de acceso](#)  
			- [TODO 2.1.1.6 Rechazar/Borrar solicitud de acceso del grupo](#)  
			- [2.1.1.7 Obtener código de acceso](#)  
			- [2.1.1.8 Unirse mediante código de acceso](#)  
				- [2.1.1.8.1 Como usuario registrado en la app](#)  
				- [TODO 2.1.1.8.2 Register + acceso al grupo (link para whatsapp)](#)  
			- [2.1.1.9 Abandonar un grupo](#)  
			- [2.1.1.10 Expulsar de un grupo](#)  
			- [2.1.1.11 Hacer admin de grupo a otro miembro](#)  
			- [TODO 2.1.1.12 Degradar un admin a miembro](#)  
		- 2.1.2 Gestión de objetos en grupo  
			- [2.1.2.1 Crear objeto](#)  
			- [2.1.2.2 Modificar propiedades de objeto](#)  
			- [2.1.2.3 Borrar objeto](#)  
			- 2.1.2.4 Solicitar objeto  
				- [2.1.2.4.1 Solicitar objeto como miembro](#)  
				- [2.1.2.4.2 Solicitar objeto como grupo](#)  
				- [2.1.2.4.3 Solicitar objeto como usuario](#)  
			- [2.1.2.5 Aceptar solicitud de préstamo](#)  
			- [2.1.2.6 Rechazar/Borrar solicitud de préstamo](#)  
			- [2.1.2.7 Reclamar un préstamo](#)  
			- [TODO 2.1.2.8 Borrar una reclamación](#)  
			- [2.1.2.9 Devolver un objeto](#)  
	- 2.2 Getters de grupos  
		- 2.2.1 Sin autentificación  
			- [2.2.1.1 Ver grupos (solo los públicos)](#)  
			- [2.2.1.2 Ver objetos (solo los públicos)](#)  
		- 2.2.2 Con autentificación de cualquier usuario  
			- [2.2.2.1 Ver información del grupo (grupos públicos)](#)  
			- [TODO 2.2.2.2 Ver objetos del grupo (grupos públicos)](#)  
		- 2.2.3 Con autentificación de un usuario autorizado  
			- [2.2.3.1 Ver solicitudes de acceso al grupo](#)  
			- [2.2.3.2 Ver miembros de un grupo](#)  
			- [2.2.3.3 Ver grupos de un usuario](#)  
			- [2.2.3.4 Ver información del grupo (grupos privados)](#)  
			- [2.2.3.5 Ver inventario del grupo](#)  
			- [2.2.3.6 Ver objetos del grupo](#)  
			- [2.2.3.7 Ver solicitudes de préstamo](#)  
			- [2.2.3.8 Ver préstamos](#)  
			- [2.2.3.9 Ver reclamaciones](#)  

- [3 Información adicional sobre las variables INPUT](#)          
- [4 Información adicional sobre los errores](#)  


## 1.1.1.1 Login/Register
- Function : /app/login  
- Descripción : 
	- Permite registrarse en la aplicación y autentificar a un usuario a partir de un id y token de firebase auth. El hecho de registro o login es transparente de cara al usuario. En la respuesta se informa del tipo de operación realizada. Se pueden especificar los campos de usuario en caso de un registro.
- INPUT :  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
	- Opcionales : (solo aplica en registros)  
		- POST : nickname : nickname de usuario para la app, si no se especifica utilizara la parte anterior al @ del correo utilizado  
		- POST : email : email del usuario visible para otros usuarios de la app. Si no se especifica utilizara el utilizado en el registro  
		- POST : tfno : telefono de usuario visible para otros usuarios.  
		- POST : info : informacion de usuario visible para otros usuarios.  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- verifyEmail  
	- nicknameType, emailType, infoType, tfnoType  
	- existingUser (just in register. should not happen)  
	- registerError (just in register, should not happen)  

## 1.1.1.2 Modificar perfil de usuario
- Function : /app/updateUser  
- Descripción :  
	- Permite modificar los campos del perfil de un usuario. Tras autentificarse el usuario puede editar su perfil.
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : fieldName : Campos a actualizar del perfil de usuario  
		- POST : fieldValue : Valores de cada uno de los campos especificados anteriormente  
		- FILE : image : Imagen de perfil de usuario  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- fieldNameType, fieldValueType  
	- auth  
	- array, arrayLength, Type, + (fieldType) where field could be each of the fields requested for the update  
	- Image size, Image ext, directory, imageSaving  
	- emptyUpdate  

## TODO 1.1.1.3 Borrar usuario  

## 1.1.2.1 Crear objeto  
- Function : /app/createObject  
- Descripción :  
	- Permite crear un objeto que pertenece al usuario. Estos objetos son de visibilidad pública. Pueden especificarse los atributos del objeto durante su creación.  
- INPUT  
	- Obligatorios  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
	- Opcionales   
		- POST : name : nombre del objeto.  
		- POST : amount : cantidad (en caso de que proceda. Por defecto 1)  
		- POST : desc : descripción del objeto  
		- FILE : image : imagen asociada al objeto. Formatos png, jpg y jpeg permitidos  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- nameType, amountType, descType  
	- auth  
	- imageSize, imageExt, directory, imageSaving  
	- invalidData  

## 1.1.2.2 Modificar propiedades de objeto  
- Function : /app/updateObject  
- Descripción :  
	- Permite modificar las propiedades de un objeto. Tras autentificarse el usuario puede editar los campos del objeto que especifique.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : id numerico del objeto  
		- POST : fieldName : Campos a actualizar del objeto  
		- POST : fieldValue : Valores de cada uno de los campos especificados anteriormente  
		- FILE : image : Imagen del objeto  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjecType, idObject  
	- fieldNameType, fieldValueType  
	- auth, invalidData, permission  
	- array, arrayLength, Type, + (fieldType) where field could be each of the fields requested for the update  
	- Image size, Image ext, directory, imageSaving  
	- emptyUpdate

## 1.1.2.3 Borrar objeto  
- Function : /app/deleteObject  
- Descripción :  
	- Permite borrar el objeto de un usuario a partir de su id. Esta funcion borra en cascada tanto peticiones, préstamos como reclamaciones y fotos.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : id numerico del objeto  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjecType, idObject  
	- auth, invalidData, permission  

## 1.1.2.4 Solicitar objeto  
- Function : /app/requestObject  
- Descripción :  
	- Permite solicitar un objeto. El dueño de dicho objeto verá la solicitud y podrá decidir si aceptarla o no. No se puede solicitar el mismo objeto mas de una vez, ni se pueden solicitar a uno mismo. En la solicitud se debe especificar el id del objeto, y será opcional añadir una cantidad (por defecto 1) y un mensaje junto con la solicitud para que lo lea el dueño del objeto. La solicitud se realiza a nombre del usuario que se autentifique para ejecutar esta función.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : identificador numerico del objeto.  
	- Opcionales :  
		- POST : amount : cantidad (en caso de que proceda. Por defecto 1)  
		- POST : requestMsg : Mensaje emitido junto con la solicitud del préstamo  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjectType, idObject  
	- amountType, requestMsgType  
	- auth  
	- invalidData  
	- yourself  

## 1.1.2.5 Aceptar solicitud  
- Function : /app/lendObject  
- Descripción :  
	- Permite aceptar una solicitud de préstamo de un objeto, a partir del id de dicha solicitud. Se acepta por parte del dueño del objeto, el prestado de la cantidad solicitada por el otro usuario. Los objetos pasaran a estar bajo custodia del solicitante hasta que el dueño los califique como devueltos. No se puede aceptar una solicitud prestando menor numero de objetos del solicitado, ni permite aceptarla si no se dispone de dicha cantidad.  
- INPUT  
	- Obligatorios  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idRequest : identificador numerico de la solicitud a aceptar  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idRequestType, idRequest  
	- auth  
	- invalidData  
	- permission  
	- amount  
	- invalidData  

## 1.1.2.6 Rechazar/Borrar solicitud de préstamo  
- Function : /app/deleteRequest  
	- Descripción :  
		- Permite cancelar o rechazar una solicitud de préstamo a partir de su id. Si se ejecuta por el dueño del objeto solicitado, se rechaza dicha solicitud. Si se ejecuta por el usuario que realizo la solitud, esta es cancelada  
- INPUT  
	- Obligatorios  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idRequest : identificador numerico de la solicitud a cancelar/rechazar  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idRequestType, idRequest  
	- auth  
	- invalidData  
	- permission  

## 1.1.2.7 Reclamar un préstamo  
- Function : /app/claimObject  
- Descripción :  
	- Permite reclamar un préstamo realizado. El usuario que recibió el objeto recibira dicha reclamación. La reclamacion debe realizarla el dueño del objeto a partir del id del préstamo en cuestión. Opcionalmente puede añadirse un mensaje asociado a la reclamación.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idLoan : identificador numerico del préstamo a reclamar  
	- Opcionales :  
		- POST : claimMsg : Mensaje emitido junto con la reclamacion del préstamo  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idLoanType, idLoan  
	- claimMsgType  
	- auth  
	- invalidData  
	- permission  
	- invalidData  

## TODO 1.1.2.8 Borrar reclamación  

## 1.1.2.9 Devolver un objeto  
- Function : /app/returnLendedObject  
- Descripción :  
	- Permite realizar la devolucion de un objeto a partir del id del préstamo. Esta devolucion debe solicitarla el dueño del objeto a devolver.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idLoan : identificador numerico del préstamo a reclamar  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idLoanType, idLoan  
	- auth  
	- invalidData  
	- permission  

## TODO 1.1.2.10 Añadir un tag a un objeto  

## TODO 1.1.2.11 Eliminar un tag de un objeto  

## 1.2.1.1 Ver objetos  
- Funcion : /app/getObjects  
- Descripción :  
	- Permite obtener un listado de los objetos de usuario existentes. No requiere autentificarse ni pide parámetros. Lista también los objetos públicos de grupos
- INPUT
- Errores

## 1.2.1.2.1 Ver objetos de usuario  
- Función : /app/getObjectsByUser  
- Descripción :  
	- Permite listar los objetos de un usuario a partir de su id. No requiere autentificarse ni autorizacion.  
- INPUT  
	- Obligatorio :  
		- POST : idUser  
- Errorers  
	- idUser, idUserType  
	- invalidData  

## 1.2.1.2.2 Ver objetos de usuario v2  
- Función : /app/getObjectsByUser_v2  
- Descripción :  
	- Permite obtener una lista de los objetos del usuario. No requiere autentificación ni autorización. Lista por separado los objetos del usuario junto con las peticiones que tiene pendiente sobre ellos. Los objetos del usuario con la cantidad que dispone en lugar de la declarada en la creación del objeto (restarle los prestamos realizados), junto con los prestamos realizados y sus respectivas reclamaciones si las hubiera. También devuelve una lista de los objetos que le han prestado al usuario junto con sus posibles reclamaciones.  
- INPUT  
	- Obligatorio :  
		- POST : idUser  
- Errorers  
	- idUser, idUserType  
	- invalidData  

## TODO 1.2.1.3 Buscar objetos por tag  

## 1.2.2.1 Ver info de un usuario  
- Función : /app/getUserInfo  
- Descripción :  
	- Permite obtener el perfil de usuario completo. Require de autentificacion y del id del usuario a evaluar.
- INPUT  
	- Obligatorio :  
		- POST : idUser  
		- POST : token  
		- POST : idOtherUser  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- idOtherUserType, idOtherUser  
	- invalidToken, invalidUser  
	- auth  
	- invalidData  

## TODO 1.2.2.2 Ver estadísticas del usuario  

## 1.2.3.1 Ver inventario del usuario  
- Función : /app/getUserInventary  
- Descripción :  
	- Permite obtener los objetos que custodia un usuario. Requiere autentificacion y unicamente puede utilizarse por un usuario para ver su propio inventario. El inventario son los objetos del usuario, especificando la cantidad de objetos que se crearon (cantidad maxima) y los que no han sido prestados. Tambien nos añade los objetos que se le han prestado al usuario, sin especificar cantidad maxima  
- INPUT  
	- Obligatorio :  
		- POST : idUser  
		- POST : token  
- Errores  
	- idUser, idUserType  
	- token, tokenType  
	- invalidToken, invalidUser  
	- auth  

## 1.2.3.2 Ver solicitudes de préstamo  
- Función : /app/getUserRequests  
- Descripción :  
	- Permite obtener las peticiones realizar por y hacia el usuario. Requiere el id de usuario y el token de acceso. Solo puede usarse para comprobar el perfil de uno mismo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- auth  

## 1.2.3.3 Ver présamos realizados  
- Función : /app/getUserLoans
- Descripción :  
	- Permite obtener los prestamos realizados por y al usuario. Requiere autentificacion y solo puede usarse para uno mismo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
- Errores
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- auth  

## 1.2.3.4 Ver reclamaciones  
- Función : /app/getUserClaims  
- Descripción :  
	- Permite obtener las reclamaciones realizadas por y al usuario. Requiere autentificacion y solo puede usarse para uno mismo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
- Errores
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- auth  

## TODO 1.2.3.5 Ver los tags de un objeto

## TODO 1.2.3.6 Ver historial de un objeto  

## TODO 1.2.3.7 Ver historial completo  

## 2.1.1.1 Crear un grupo  
- Funcion : /app/createGroup  
- Descripción :  
	- Permite crear un grupo de usuarios para compartir un inventario común. Requiere autentificación. Pueden especificarse los atributos del grupo durante su creación.
- INPUT
	- Obligatorios  
		- POST : idUser  
		- POST : token  
	- Opcionales  
		- POST : private
		- POST : groupName  
		- POST : autoloan  
		- POST : email  
		- POST : tfno  
		- POST : info  
		- FILE : image  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- privateType, groupNameType, autoloanType, emailType, tfnoType, infoType  
	- auth  
	- invalidData  
	- Image size, Image ext, directory, imageSaving, imageSaving2  

## 2.1.2.2 Modificar propiedades de objeto  
- Funcion : /app/updateGroup
- Descripción :  
	- Permite actualizar las propiedades tanto visibles como invisibles de un grupo. Requiere la autentificacion de un administrador de dicho grupo y el id del grupo correspondiente  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
		- POST : fieldName  
		- POST : fieldValue  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- fieldName, fieldNameType  
	- fieldValue, fieldValueType  
	- auth, invalidData, permission
	- array, arrayLength, Type, + (fieldType) where field could be each of the fields requested for the update  
	- Image size, Image ext, directory, imageSaving  
	- emptyUpdate  

## 2.1.1.3 Borrar groupo  
- Funcion : /app/deleteGroup  
- Descripción : 
	- Permite borrar un grupo si se es admin del mismo. Borra todos los objetos, miembros, fotos, reclamaciones y prestamos asociados.
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- auth  
	- invalidData  
	- permission  

## 2.1.1.4 Solicitar unirse a un grupo  
- Funcion : /app/joinRequest
- Descripción :  
	- Permite realizar una petición de acceso a un grupo. Algun admin de dicho grupo tendrá que aceptar la solicitud para acceder. La peticion puede ser cancelada por el usuario que la solicita o rechazada por algun admin.
- INPUT  
	- Obligatorios	
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- auth  
	- invalidData  
	- member  
	- requested  
	- invalidData  

## 2.1.1.5 Aceptar solicitud de acceso  
- Funcion : /app/validateMember  
- Descripción :  
	- Permite aceptar la solicitud de acceso de un usuario. Requiere autentificacion de un administrador y el id de la peticion de acceso.
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idRequest  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idRequest, idRequestType  
	- auth  
	- invalidData  
	- permission  
	- invalidData  

## TODO 2.1.1.6 Rechazar/Borrar solicitud de acceso del grupo  

## 2.1.1.7 Obtener código de acceso  
- Funcion : /app/getPrivateCode  
- Descripción :  
	- Permite obtener un codigo de acceso directo a un grupo. Este codigo puede ser generado por cualquier admin de un grupo en esta peticion. Cualquier usuario registrado que suministre este codigo será unido al grupo correspondiente directamente.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- auth  
	- permission  

## 2.1.1.8.1 Como usuario registrado en la app  
- Funcion : /app/joinByPrivateCode  
- Descripción :  
	- Permite a un usuario en posesion de un codigo de acceso valido unirse al grupo correspondiente. Requiere además de dicho codigo, autentificación del usuario que realiza la operación.
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : privateCode  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- privateCode, privateCodeType  
	- auth  
	- invalidCode  

## TODO 2.1.1.8.2 Login + acceso al grupo (link para whatsapp)  

## 2.1.1.9 Abandonar un grupo  
- Funcion : /app/leaveGroup  
- Descripción :  
	- Permite abandonar un grupo. Si al abandonar el grupo el usuario era el ultimo miembro, el grupo el eliminado con todas sus acciones correspondientes. Si el usuario era el ultimo admin de dicho grupo, se escojerá a un usuario aleatoriamente y se le hará administrador.  
- INPUT :  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- auth  
	- invalidData  
	- permission  

## 2.1.1.10 Expulsar de un grupo  
- Funcion :  
- Descripción :  
	- Permite expulsar a un usuario del grupo. Requiere la autentificación de un administrador y suministrar su id de miembro de dicho grupo. En esta petición se permite la expulsión de otro administrador.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idMember  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idMember, idMemberType  
	- auth  
	- invalidData  
	- permission  

## 2.1.1.11 Hacer admin de grupo a otro miembro  
- Funcion : /app/upgradeToAdmin  
- Descripcion :  
	- Permite hacer admin a otro usuario de un grupo. A partir del id de miembro del otro usuario, y del id de grupo en cuestion, junto con la autentificación de uno de los administradores del grupo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser  
		- POST : token  
		- POST : idMember  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idMember, idGroup, idMemberType, idGroupType  
	- auth  
	- permission  
	- invalidData  

## TODO 2.1.1.12 Degradar un admin a miembro  

## 2.1.2.1 Crear objeto  
- Function : /app/createGObject  
- Descripción :  
	- Permite crear un objeto que pertenece al grupo. Estos objetos son de visibilidad pública si el grupo lo es, o privados según el grupo. Pueden especificarse los atributos del objeto durante su creación.  
- INPUT  
	- Obligatorios  
		- POST : idUser  
		- POST : token  
		- POST : idGroup  
	- Opcionales   
		- POST : name  
		- POST : amount  
		- POST : desc  
		- FILE : image  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroup, idGroupType  
	- nameType, amountType, descType  
	- auth  
	- invalidData, permission  
	- imageSize, imageExt, directory, imageSaving  
	- invalidData  

## 2.1.2.2 Modificar propiedades de objeto  
- Function : /app/updateGObject  
- Descripción :  
	- Permite modificar las propiedades de un objeto. Tras autentificarse el usuario puede editar los campos del objeto que especifique.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : id numerico del objeto  
		- POST : fieldName : Campos a actualizar del objeto  
		- POST : fieldValue : Valores de cada uno de los campos especificados anteriormente  
		- FILE : image : Imagen del objeto  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjecType, idObject  
	- fieldNameType, fieldValueType  
	- auth, invalidData, permission  
	- array, arrayLength, Type, + (fieldType) where field could be each of the fields requested for the update  
	- Image size, Image ext, directory, imageSaving  
	- emptyUpdate  

## 2.1.2.3 Borrar objeto  
- Function : /app/deleteObject  
- Descripción :  
	- Permite borrar el objeto de un usuario a partir de su id. Esta funcion borra en cascada tanto peticiones, préstamos como reclamaciones y fotos.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : id numerico del objeto  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjecType, idObject  
	- auth, invalidData, permission  

## 2.1.2.4.1 Solicitar objeto como miembro  
- Función : /app/intraRequest  
- Descripción :  
	- Permite realizar una solicitud de préstamo a un grupo del que se es miembro. En caso de ser el usuario administrador, o estar configurado con autoloan a true, se realiza el préstamo en lugar de la petición. En caso contrario, dicha petición deberá ser atentida por un administrador.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : identificador numerico del objeto.  
	- Opcionales :  
		- POST : amount : cantidad (en caso de que proceda. Por defecto 1)  
		- POST : requestMsg : Mensaje emitido junto con la solicitud del préstamo  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjectType, idObject  
	- amountType, requestMsgType  
	- auth  
	- invalidData  
	- permission  
	- amount (si se intenta realizar el prestamo directamente)  
 
## 2.1.2.4.2 Solicitar objeto como grupo  
- Función : /app/requestAsGroup  
- Descripción :  
	- Permite realizar una solicitud de préstamo a un grupo como miembro de otro grupo. Dicha petición deberá ser atentida por un administrador.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : identificador numerico del objeto.  
		- POST : idGroup  
	- Opcionales :  
		- POST : amount : cantidad (en caso de que proceda. Por defecto 1)  
		- POST : requestMsg : Mensaje emitido junto con la solicitud del préstamo  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjectType, idObject  
	- idGroupType, idGroup  
	- amountType, requestMsgType  
	- auth  
	- invalidData  
	- permission  

## 2.1.2.4.3 Solicitar objeto como usuario  
- Función : /app/requestAsUser  
- Descripción :  
	- Permite realizar una solicitud de préstamo a un grupo como usuario particular. Dicha petición deberá ser atentida por un administrador.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idObject : identificador numerico del objeto.  
	- Opcionales :  
		- POST : amount : cantidad (en caso de que proceda. Por defecto 1)  
		- POST : requestMsg : Mensaje emitido junto con la solicitud del préstamo  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idObjectType, idObject  
	- amountType, requestMsgType  
	- auth  
	- invalidData  

## 2.1.2.5 Aceptar solicitud de préstamo  
- Función : /app/lendGObject  
- Descripción :  
	- Permite aceptar una solicitud de prestamo recibida. Tanto por miembros, otros grupos o usuarios particulares. El usuario que realice esta petición deberá ser administrador del grupo dueño del objeto a prestar.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idRequest  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idRequestType, idRequest  
	- amountType, requestMsgType  
	- auth, invalidData, permission  
	- amount  
	- invalidData  

## 2.1.2.6 Rechazar/Borrar solicitud de préstamo  
- Función : /app/deleteGRequest  
- Descripción :  
	- Permite rechazar una solicitud de prestamo si se es administrador del grupo que la recive. A su vez, tambien permite cancelar una solicitud realizada si se es el usuario que la realizó.
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idRequest  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idRequestType, idRequest  
	- auth, invalidData, permission  

## 2.1.2.7 Reclamar un préstamo  
- Función : /app/claimGObject  
- Descripción :  
	- Permite reclamar un préstamo realizado al usuario/grupo que lo obtuvo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idLoan  
	- Opcionales :  
		- POST : claimMsg  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idLoanType, idLoan  
	- claimMsgType, claimMsg  
	- auth, invalidData, permission  

## TODO 2.1.2.8 Borrar una reclamación  

## 2.1.2.9 Devolver un objeto  
- Función : /app/returnLentGObject  
- Descripción :  
	- Permite devolver un préstamo. Esta peticion debe ser realiza por el administrador del grupo dueño del objeto.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idLoan  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idLoanType, idLoan  
	- auth, invalidData, permission  

## 2.2.1.1 Ver grupos (solo públicos)  
- Función : /app/getGroups  
- Descripción :  
	- Permite obtener una lista de los grupos publicos existentes. El perfil de grupo suministrado se enceuntra reducido.  
- INPUT  
- Errores  

## 2.2.1.2 Ver objetos (solo públicos)  
- Función : /app/getObjects  
- Descripción :  
	- Permite obtener un listado de los objetos existentes tanto en grupos publicos como usuarios.    
- INPUT   
- Errores  

## 2.2.2.1 Ver información de grupo (grupos públicos)  
- Función : /app/getGroupInfo  
- Descripción :  
	- Permite obtener el perfil completo de un grupo. Requiere ser miembro del grupo en caso de ser privado. En caso contrario el perfil es accesible a todo el mundo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.2.2 TODO Ver objetos del grupo (grupos públicos)  

## 2.2.3.1 Ver solicitudes de acceso al grupo  
- Función : /app/getJoinRequests  
- Descripción :  
	- Permite obtener las solicitudes de acceso realizadas al grupo. Requiere ser un miembro del grupo para verlas, aunque para aceptarlas hay que ser administrador.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.2 Ver miembros de un grupo  
- Función : /app/getGroupMembers  
- Descripción :  
	- Permite obtener una lista de los miembros del grupo. Requiere ser miembro del grupo para obtenerla.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.3 Ver grupos de un usuario  
- Función : /app/getAsociatedGroups  
- Descripción :  
	- Permite obtener una lista de los grupos a los que pertecene un usuario. Devuelve por separado aquellos en los que es admin, miembro o simplemente ha solicitado el acceso. Esta funcion solo puede solicitarse para el perfil de uno mismo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- auth  

## 2.2.3.4 Ver informacion de un grupo (grupos privados)  
- Función : /app/getGroupInfo  
- Descripción :  
	- Permite obtener el perfil completo de un grupo. Requiere ser miembro del grupo en caso de ser privado. En caso contrario el perfil es accesible a todo el mundo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.5 Ver inventario de un grupo  
- Función : /app/getGroupInventary  
- Descripción :  
	- Permite obtener un listado del inventario de un grupo. Devuelve por separado los objetos propios del grupo
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.6 Ver objetos de un grupo  
- Función : /app/getGroupObjects  
- Descripción :  
	- Permite obtener un listado de los objetos de un grupo. Hay que ser miembro de dicho grupo para solicitar este listado.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.7 Ver solicitudes de préstamo  
- Función : /app/getGroupRequests  
- Descripción :  
	- Permite obtener un listado de las peticiones recibidas a un grupo. Hay que ser miembro para verlas, mientras que hay que ser administrador para aceptarlas.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.8 Ver préstamos  
- Función : /app/getGroupLoans  
- Descripción :  
	- Permite obtener un listado de los prestamos recibidos y realizados a un grupo. Los devuelve por separado segun su condicion : Prestamo a un miembro, a otro grupo, recibido de otro grupo o a otro usuario. Requiere ser un miembro del grupo.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

## 2.2.3.9 Ver reclamaciones  
- Función : /app/getGroupClaims  
- Descripción :  
	- Permite obtener un listado de las reclamaciones asociadas al grupo. Devuelve por separado las peticiones internas de miembros, las recibidas de otros grupos, las realizadas a otros grupos y las realizadas a otros usuarios.  
- INPUT  
	- Obligatorios :  
		- POST : idUser : id de firebase auth  
		- POST : token : private token de firebase auth  
		- POST : idGroup  
- Errores  
	- idUserType, idUser  
	- tokenType, token  
	- invalidToken, invalidUser  
	- idGroupType, idGroup  
	- auth, invalidData, permission  

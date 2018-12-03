## /index:

- [1 Usuarios](#usuarios)  
	- [1.1 Acciones de usuarios](#accionesusuario)  
		- [1.1.1 Gestión de usuarios](#gestionusuario)  
			- [1.1.1.1 Login/Register](#login)  
			- [1.1.1.2 Modificar perfil de usuario](#modificarperfilusuario)
			- [TODO 1.1.1.3 Borrar usuario](#borrarusuario)  
		- [1.1.2 Gestión de objetos](#)  
			- [1.1.2.1 Crear objeto](#)  
			- [1.1.2.2 Modificar propiedades de objeto](#)   
			- [1.1.2.3 Borrar objeto](#)  
			- [1.1.2.4 Solicitar objeto](#)  
			- [1.1.2.5 Aceptar solicitud](#)  
			- [1.1.2.6 Rechazar/Borrar solicitud de préstamo](#)  
			- [1.1.2.7 Reclamar un préstamo](#)  
			- [1.1.2.8 Devolver un objeto](#)  

        
        
        
        
        
        
        
       
    1.2 Getters de usuarios
      1.2.1 Sin autentificación
        1.2.1.1 Ver objetos
        1.2.1.2 Ver objetos de un usuario ¿FIXME? Requerir auth?
          1.2.1.2.1 Ver objetos
          FIXME 1.2.1.2.2 Ver objetos v2
        1.2.1.3 Ver grupos de un usuario ¿FIXME? : requerir autentificación?
      1.2.2 Con autentificación de cualquier usuario
        1.2.2.1 Ver info del usuario
      1.2.3 Con autentificación del usuario a ver (Privados)
        1.2.3.1 Ver inventario del usuario
        FIXME 1.2.3.2 Ver solicitudes de préstamo
          1.2.3.2.1 Ver solicitudes al usuario
          1.2.3.2.2 Ver solicitudes del usuario
          1.2.3.2.3 Ver solicitudes (ambas)
        FIXME 1.2.3.3 Ver préstamos realizados
          1.2.3.3.1 Ver préstamos al usuario
          1.2.3.3.2 Ver préstamos del usuario
          1.2.3.3.3 Ver préstamos (ambos)
        FIXME 1.2.3.4 Ver reclamaciones
          1.2.3.4.1 Ver reclamaciones al usuario
          1.2.3.4.2 Ver reclamaciones del usuario
          1.2.3.4.3 Ver reclamaciones (ambas)
  2 Grupos
    2.1 Acciones de grupos
      2.1.1 Gestión de grupos
        2.1.1.1 Crear un grupo
        2.1.1.2 Modificar perfil de grupo
        2.1.1.3 Borrar grupo
        2.1.1.4 Solicitar unirse a un grupo
        2.1.1.5 Aceptar solicitud de acceso
        TODO 2.1.1.6 Rechazar/Borrar solicitud de acceso del grupo
        2.1.1.7 Obtener código de acceso
        2.1.1.8 Unirse mediante código de acceso
          2.1.1.8.1 Como usuario registrado en la app
          TODO 2.1.1.8.2 Login + acceso al grupo (link para whatsapp)
        2.1.1.9 Abandonar un grupo
        2.1.1.10 Expulsar de un grupo
        2.1.1.11 Hacer admin de grupo a otro miembro
      2.1.2 Gestión de objetos en grupo
        2.1.2.1 Crear objeto
        2.1.2.2 Modificar propiedades de objeto
        2.1.2.3 Borrar objeto
        2.1.2.4 Solicitar objeto
          2.1.2.4.1 Request as member
          2.1.2.4.2 Request as group
          2.1.2.4.3 Request as user
        2.1.2.5 Aceptar solicitud de préstamo
        2.1.2.6 Rechazar/Borrar solicitud de préstamo
        2.1.2.7 Reclamar un préstamo
        2.1.2.8 Devolver un objeto
    2.2 Getters de grupos
      2.2.1 Sin autentificación
        2.2.1.1 Ver grupos (solo los públicos)
        2.2.1.2 Ver objetos (solo los públicos)
      2.2.2 Con autentificación de cualquier usuario
        2.2.2.1 Ver información del grupo (grupos públicos)
        TODO 2.2.2.2 Ver objetos del grupo (grupos públicos)
      2.2.3 Con autentificación de un usuario autorizado
        2.2.3.1 Ver solicitudes de acceso al grupo
        2.2.3.2 Ver miembros de un grupo
        2.2.3.3 Ver información del grupo (grupos privados)
        2.2.3.4 Ver inventario del grupo
        2.2.3.5 Ver objetos del grupo
        2.2.3.6 Ver solicitudes de préstamo
        2.2.3.7 Ver préstamos
        2.2.3.8 Ver reclamaciones
  3 Información adicional sobre las variables INPUT
  4 Información adicional sobre los errores
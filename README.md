# Laboratorio 8 - Programación Web
Integración de datos

Distinción entre Verificar Identidad y Gestionar Permisos

Verificación de Identidad (Autenticación):
Se refiere al proceso de confirmar quién es un usuario, típicamente validando credenciales como un nombre de usuario y una contraseña.

Gestión de Permisos (Autorización):
Una vez confirmada la identidad, este proceso determina a qué recursos o funcionalidades puede acceder el usuario y qué acciones tiene permitido realizar.

El Rol del Token JWT en la Guía
El Token JWT actúa como una credencial digital segura. Después de que un usuario verifica su identidad (se autentica), el servidor genera este token. En cada solicitud posterior, el cliente lo incluye. La utilidad del JWT reside en que contiene de forma segura la información del usuario (su identidad y permisos), lo que permite al servidor conceder o denegar acceso a recursos específicos sin necesidad de buscar esta información en la base de datos en cada ocasión. Esto hace posible un sistema de permisos sin estado.
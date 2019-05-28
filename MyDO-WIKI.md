<a name="part1"></a>
<h1> Control de sesión de usuarios a través de HttpSession </h1>

**1. Crear un usuario con los campos username y password** <br>
**2. Crear un servlet como por ejemplo**: login.java <br>
**3. En ese servlet se recogen los valores de los inputs del formulario**, esto lo haremos con:
`request.getParameter('nombreDelParametro');` <br>
**4. Para comprobar que el usuario existe haremos uso de dos comprobaciones**: <br>
**4.1. Comprobación de nombre de usuario** <br>
A través del dao del usuario comprobaremos si hay algún nombre de usuario dentro de la base de datos que estamos utilizando que coincida con el que el usuario ha introducido. <br>
**4.2. Comprobación de contraseña de usuario** <br>
Si el paso 4.1 devuelve **true** pasaremos a comprobar nuevamente ayudandonos del dao haciendo una consulta que pregunte a nuestra base de datos si para ese usuario, su contraseña es la que el usuario ha introducido. Si es así, el usuario entrará en la aplicación. Si no, significará que el usuario existe pero que su contraseña no coincide con la introducida, por tanto sabremos que es un error en la contraseña y podemos facilitarle esta información al usuario. <br>
**5. Si el paso 4 permite entrar al usuario** obtendremos la sesión Http: <br>
`HttpSession session = request.getSession();` <br>
y colocamos las variables en la sesión <br>
`session.setAttribute("clave", valor);` <br>
**6. Recoger la variable en jsp para determinar y controlar la sesión del usuario** <br>
`session = request.getSession();` <br>
`Usuario us = (Usuario) session.getAttribute("clave");` <br>
Al recoger el parámetro de sesión debemos castearlo siempre ya que por defecto es un Object. <br>
**7. Terminar la sesión:** <br>
Simplemente tendríamos que eliminar el atributo del usuario que queremos que salga de la sesión <br>
`session.removeAttribute("clave");` <br>

***

<a name="part2"></a>
<h1>Time Out de HttpSession</h1>

Para configurar el timeout de la sesión de nuestra aplicación hay que configurar el descriptor de despliegue de la misma (**/WEB-INF/web.xml**). Hay que añadir las siguientes lineas: <br>
`<session-config>` <br> 
`<session-timeout>10</session-timeout>` <br> 
`</session-config>` <br>
En este caso establecemos el tiempo de timeout a 10 minutos.

***

<a name="part3"></a>
<h1>Tipos de tareas</h1>

Dentro de MyDO existirán varios tipos de tareas identificadas por colores. Esto se ha desarrollado así para que el usuario final que está usando MyDO identifique sus tareas con un simple vistazo. <br>
**1. (Primary) Tarea en la que se está trabajando actualmente** <br>
El color seleccionado para estas tareas es **gris claro**, identificando así que es de **prioridad baja**. <br>
**2. (Secondary) Tarea en la que se está trabajando actualmente** <br>
El color seleccionado para estas tareas es **azul claro**, identificando así que es de **prioridad media/normal**. <br>
**3. (Warning) Tarea en la que se está trabajando actualmente** <br>
El color seleccionado para estas tareas es **amarillo**, identificando así que es de **prioridad alta**. <br>
**4. (Danger) Tarea que se ha rechazado o que ha sido abortada** <br>
El color seleccionado para estas tareas es **rojo**, identificando así que su categoría es **rechazada/abortada**. <br>
**5. (Success) Tarea que se ha finalizado** <br>
El color seleccionado para estas tareas es **verde**, identificando así que está **completada/finalizada**.

***

<a name="part4"></a>
<h1>Conexión con la base de datos</h1>

La base de datos de MyDO hace uso de MySQL dentro de un servidor local. <br>
* Nombre de la base de datos: **MyDO_Application** <br>
* Puerto: **3306** <br>
* Usuario: **root** <br>
* Password: **""** <br>

***

<a name="part5"></a>
<h1>Queries interesantes</h1>

**1. Lista todos nombres de los proyectos a los que pertenece un usuario** <br>
`SELECT _name FROM tfg_project WHERE _id_project IN (SELECT _id_project FROM tfg_tasks_in_projects WHERE _id_team IN (SELECT _id_team FROM tfg_members_team WHERE _id_user = ?))` <br>

**2. Selecciona el nombre de los proyectos a los que pertenece una tarea** <br>
`SELECT _name FROM tfg_project WHERE _id_project IN (SELECT _id_project FROM tfg_tasks_in_projects WHERE _id_task = ?)` <br>

***

<a name="part6"></a>
<h1> Encriptado de contraseñas </h1>

En primer lugar necesitamos descargar <a href="http://www.qualityinfosolutions.com/download/commons-codec-1.9.jar">**commons-codec-1.12.jar**</a> <br>
Los métodos de encriptación y desencriptación contienen una llave escrita en duro "qualityinfosolutions" que es la que nos permite encriptar y luego desencriptar nuestros datos, si las llaves no coinciden no se podrá utilizar ambos métodos por lo que es recomendable manejar esta llave como una **variable global**. <br>

Librerías utilizadas: <br>
`java.security.MessageDigest` <br>
`java.util.Arrays` <br>
`javax.crypto.Cipher` <br>
`javax.crypto.SecretKey` <br>
`javax.crypto.spec.SecretKeySpec` <br>
`org.apache.commons.codec.binary.Base64` <br>
<a href="https://github.com/alvarosantossalas/MyDO_ES/blob/master/MyDO_ES/src/com/mydo/utilities/SecurityPassword.java">**Ver métodos aquí**</a>

***

<a name="part7"></a>
<h1> Establecer Timeout de sesión </h1>

Para cambiar el tiempo de timeout de sesión en Tomcat se necesita especificar con el parámetro **session-timeout** en el archivo web.xml que está bajo el directorio WEB-INF de nuestra aplicación. Cabe decir que la mayor parte de los servidores de aplicaciones web soportan este parámetro también. <br>
Este parámetro se especifica en minutos <br>
` <session-config> ` <br>
` <session-timeout>10</session-timeout> ` <br>
` </session-config> `

***


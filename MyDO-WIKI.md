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
**6. Recoger la variable en jsp para determinar controlar la sesión del usuario** <br>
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
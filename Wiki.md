<h1> Control de sesión de usuarios a través de HttpSession </h1>

1. Crear un usuario con los campos username y password
2. Crear un servlet como por ejemplo: login.java
3. En ese servlet se recogen los valores de los inputs del formulario, esto lo haremos con:
`request.getParameter('nombreDelParametro');`
4. Para comprobar que el usuario existe haremos uso de dos comprobaciones: <br>
4.1. Comprobación de nombre de usuario <br>
4.2. Comprobación de contraseña de usuario
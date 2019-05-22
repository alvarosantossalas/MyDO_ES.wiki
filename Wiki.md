<h1> Control de sesión de usuarios a través de HttpSession </h1>

1. Crear un usuario con los campos username y password
2. Crear un servlet como por ejemplo: login.java
3. En ese servlet se recogen los valores de los inputs del formulario, esto lo haremos con:
`String nombre = request.getParameter("_nombre");`
`String password = request.getParameter("_password");`
`Usuario us_logado = new Usuario(nombre, password);`
<h1> Control de sesión de usuarios a través de HttpSession </h1>

1. Crear un usuario con los campos username y password
2. Crear un servlet como por ejemplo: login.java
3. En ese servlet se recogen los valores de los inputs del formulario, esto lo haremos con:
`Usuario usuario_logado = new Usuario(request.getParameter('nombre'), request.getParameter('password'));`
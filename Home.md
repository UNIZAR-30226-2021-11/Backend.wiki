Bienvenido a la wiki del Backend!

En las distintas páginas de la wiki encontrarás la documentación de la API Rest relacionada con la manera de realizar las peticiones.

# ¿Qué peticiones se pueden realizar?
* Usuarios: crear un usuario, iniciar sesión, obtener usuario, actualizar usuario, y eliminar usuario.
* Juegos: crear un juego, obtener partidas públicas, obtener partidas de un usuario, y obtener una partida.
* Jugadores: crear un jugador.

# ¿Cómo realizar las peticiones?
Las peticiones `POST`, `GET`, `PUT` o  `DELETE` se deben realizar con el formato especificando, estableciendo como URL base, por defecto, la siguiente:
```
{{HOST}} = http://localhost:9000
```

# Autentificación y JWT
Las peticiones que contengan el emoticono `🔒` deberán estar acompañadas del **bearer token** que se proporciona al iniciar sesión.
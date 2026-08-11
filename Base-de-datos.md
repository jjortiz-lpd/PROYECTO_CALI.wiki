 Capa de Persistencia (PostgreSQL)

Es la encargada de almacenar toda la información del sistema.

Incluye datos como:

Usuarios.
Equipos.
Jugadores.
Torneos.
Partidos.
Resultados.
Estadísticas.

La comunicación con la base de datos se realiza mediante clases DAO/JDBC, evitando que la interfaz acceda directamente a los datos.
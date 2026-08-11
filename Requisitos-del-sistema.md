Requisitos funcionales
El sistema debe permitir el registro e inicio de sesión de usuarios según su rol (Administrador, Capitán o Árbitro).
El administrador debe poder crear, editar y eliminar torneos.
El administrador debe definir el formato del torneo (todos contra todos o eliminación directa).
El capitán debe poder registrar y administrar su equipo.
El capitán debe poder registrar, editar y eliminar jugadores de su plantilla.
El administrador debe aprobar la inscripción de los equipos al torneo.
El sistema debe generar automáticamente el calendario de partidos.
El árbitro debe registrar los resultados de cada partido.
El árbitro debe registrar eventos del partido, como goles y tarjetas.
El sistema debe actualizar automáticamente la tabla de posiciones después de registrar un resultado.
Los usuarios deben poder consultar el calendario de partidos.
Los usuarios deben poder consultar la tabla de posiciones y las estadísticas del torneo.

Requisitos no funcionales
El sistema será desarrollado en Java 17.
La interfaz gráfica será implementada con JavaFX.
La información será almacenada en una base de datos PostgreSQL.
Las contraseñas de los usuarios deberán almacenarse cifradas mediante BCrypt.
El sistema deberá ofrecer una interfaz intuitiva y fácil de usar.
El acceso a las funcionalidades dependerá del rol del usuario autenticado.
La aplicación deberá garantizar la integridad y consistencia de los datos almacenados.
El sistema deberá responder de manera fluida en las operaciones de consulta y registro.
El código fuente será administrado mediante Git/GitHub para facilitar el trabajo colaborativo.
La arquitectura del sistema deberá permitir agregar nuevas funcionalidades sin afectar las existentes.
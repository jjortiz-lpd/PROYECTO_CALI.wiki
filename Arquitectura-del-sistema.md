Arquitectura del sistema

El sistema TorneoJAV utiliza una arquitectura en capas, separando la interfaz de usuario, la lógica del negocio y el acceso a los datos. Esta estructura facilita el mantenimiento, la escalabilidad y la organización del código.

1. Capa de Presentación (JavaFX)

Es la interfaz con la que interactúan los usuarios.

Sus funciones son:

Inicio de sesión.
Gestión de equipos.
Gestión de torneos.
Registro de resultados.
Consulta de tablas de posiciones.
Visualización de calendarios.

Esta capa envía las solicitudes a la lógica del sistema y muestra la información al usuario.

2. Capa de Lógica de Negocio

Contiene todas las reglas del sistema.

Se encarga de:

Validar usuarios y permisos.
Crear torneos.
Generar automáticamente el calendario.
Registrar resultados.
Calcular la tabla de posiciones.
Administrar equipos y jugadores.

Aquí se procesa toda la información antes de almacenarla en la base de datos.
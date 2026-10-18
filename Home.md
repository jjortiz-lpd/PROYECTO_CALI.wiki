# 🏆 Wiki Oficial — TorneoJAV

> **"Centralizando la gestión de torneos para hacer la competencia más organizada, eficiente y accesible."**

Bienvenido a la Wiki oficial de **TorneoJAV**, una plataforma diseñada para centralizar la administración integral de torneos deportivos, abarcando la gestión de usuarios, equipos, plantillas de jugadores, configuración de formatos de competencia, programación automática de calendarios, registro de actas arbitrales, tablas de posiciones y consulta de estadísticas.

---

## 📑 Tabla de Contenidos

1. [Contexto y Descripción General](#-1-contexto-y-descripción-general)
2. [Equipo de Desarrollo y Organigrama](#-2-equipo-de-desarrollo-y-organigrama)
3. [Arquitectura y Herramientas Tecnológicas](#-3-arquitectura-y-herramientas-tecnológicas)
4. [WBS — Estructura de Desglose del Trabajo](#-4-wbs--estructura-de-desglose-del-trabajo)
5. [Ingeniería de Requisitos (RF y RNF)](#-5-ingeniería-de-requisitos-rf-y-rnf)
6. [Casos de Uso](#-6-casos-de-uso)
7. [Historias de Usuario y Reglas de Negocio](#-7-historias-de-usuario-y-reglas-de-negocio)
8. [Planeación Ágil, Estimación y Sprints](#-8-planeación-ágil-estimación-y-sprints)
9. [Calendario General de Actividades](#-9-calendario-general-de-actividades)
10. [Historial de Actas de Reunión](#-10-historial-de-actas-de-reunión)

---

## 🎯 1. Contexto y Descripción General

**TorneoJAV** surge como respuesta a los problemas derivados de la gestión manual de torneos deportivos mediante hojas de cálculo y aplicaciones de mensajería, donde la información de inscripciones, calendarios, resultados y posiciones suele encontrarse dispersa y propensa a errores de actualización.

### Roles Funcionales del Sistema
El control de acceso de la plataforma se estructura en torno a tres roles principales y las consultas para usuarios autorizados:
* **Administrador:** Crea, consulta, modifica y elimina torneos; configura el formato de competición (*Todos contra todos* o *Eliminación directa*); aprueba o rechaza las inscripciones de los equipos y ejecuta la generación automática del calendario.
* **Capitán de equipo:** Registra y administra su propio equipo, gestiona la plantilla de jugadores cumpliendo las reglas de validación del torneo y consulta el estado de su inscripción.
* **Árbitro / Anotador:** Selecciona partidos programados, registra goles, tarjetas y eventos del encuentro, y cierra el acta oficial impidiendo modificaciones posteriores no autorizadas.
* **Participante / Usuario autorizado:** Consulta los próximos partidos, resultados oficiales, tabla de posiciones actualizada en tiempo real tras el cierre de cada acta y estadísticas generales de la competencia.

### Información Académica
* **Proyecto:** TorneoJAV
* **Asignatura:** Fundamentos de Ingeniería de Software (`FIS_2630`)
* **Institución:** Pontificia Universidad Javeriana
* **Periodo:** 3
* **Docente:** Kerwin de Jesús Barros Somerson
* **Repositorio Oficial:** [jjortiz-lpd/PROYECTO_CALI](https://github.com/jjortiz-lpd/PROYECTO_CALI)

---

## 👥 2. Equipo de Desarrollo y Organigrama

El equipo está conformado por cuatro integrantes con roles de gestión e ingeniería definidos:

| Integrante | Rol de Gestión / Ingeniería | Responsabilidad Técnica Principal | GitHub |
|---|---|---|---|
| **Juan José Ortiz** | Configuration Manager | Modelo de datos (E-R), capa de persistencia, patrón DAO/JDBC, conexión con PostgreSQL y scripts SQL. | [@jjortiz-lpd](https://github.com/jjortiz-lpd) |
| **Esteban Hernández** | DevOps Engineer | Autenticación y control de acceso por roles, gestión de usuarios, registro de equipos y administración de jugadores. | [@estebanalejandrohh-prog](https://github.com/estebanalejandrohh-prog) |
| **Natalia Valencia** | Product Owner + QA Lead | Gestión de torneos, configuración de formatos de competencia, aprobación de inscripciones y generación automática del calendario. | [@Nati393](https://github.com/Nati393) |
| **Juan Pablo Franco** | Scrum Master + Sprint Planner | Registro de resultados y eventos arbitrales, cálculo automático de tabla de posiciones, estadísticas e interfaz gráfica (GUI). | [@jpfrancor](https://github.com/jpfrancor) |

> **Nota:** Esta distribución refleja las responsabilidades de desarrollo del equipo y es independiente de los roles funcionales dentro de la aplicación (*Administrador*, *Capitán* y *Árbitro*).

---

## 🛠️ 3. Arquitectura y Herramientas Tecnológicas

### Arquitectura en Capas
El sistema contempla una separación modular en cinco niveles para garantizar mantenibilidad y escalabilidad:
1. **Interfaz de Usuario (GUI):** Vistas y formularios construidos en **JavaFX**.
2. **Lógica de Negocio:** Reglas de validación de torneos, plantillas, generación de emparejamientos y cálculo de posiciones en **Java 17**.
3. **Acceso a Datos:** Capa intermedia basada en el patrón **DAO (Data Access Object)**.
4. **Persistencia:** Conectividad relacional mediante **JDBC**.
5. **Base de Datos:** Almacenamiento persistente en **PostgreSQL** (usuarios, roles, torneos, formatos, equipos, jugadores, inscripciones, partidos, resultados, eventos, posiciones y estadísticas).

### Stack de Herramientas
* **Gestión de Proyecto:** GitHub, GitHub Issues, GitHub Projects (Tablero Kanban) y GitHub Milestones.
* **Control de Versiones:** Git y GitHub.
* **Lenguaje y Entorno:** Java 17 y JavaFX.
* **Acceso y Motor de Base de Datos:** JDBC y PostgreSQL.
* **Documentación:** Markdown, README del repositorio, carpeta `docs/` y GitHub Wiki.

---

## 🗂️ 4. WBS — Estructura de Desglose del Trabajo

El alcance técnico y documental de **TorneoJAV** se desglosa en **9 paquetes de trabajo**:

```text
1. TorneoJAV
├── 1.1 Usuarios
│   ├── 1.1.1 Autenticación
│   ├── 1.1.2 Identificación de rol
│   └── 1.1.3 Control de acceso
├── 1.2 Torneos
│   ├── 1.2.1 Crear torneo
│   ├── 1.2.2 Consultar torneos
│   ├── 1.2.3 Modificar torneo
│   ├── 1.2.4 Eliminar torneo
│   └── 1.2.5 Configurar formato
├── 1.3 Equipos
│   ├── 1.3.1 Registrar equipo
│   ├── 1.3.2 Consultar equipo
│   ├── 1.3.3 Modificar equipo
│   ├── 1.3.4 Asociar equipo al capitán
│   ├── 1.3.5 Aprobar inscripción
│   ├── 1.3.6 Rechazar inscripción
│   └── 1.3.7 Consultar estado
├── 1.4 Jugadores
│   ├── 1.4.1 Agregar jugador
│   ├── 1.4.2 Validar datos
│   ├── 1.4.3 Editar jugador
│   ├── 1.4.4 Eliminar jugador
│   └── 1.4.5 Validar límites y edad
├── 1.5 Calendario
│   ├── 1.5.1 Validar formato
│   ├── 1.5.2 Obtener equipos aprobados
│   ├── 1.5.3 Generar todos contra todos
│   ├── 1.5.4 Generar eliminación directa
│   ├── 1.5.5 Evitar duplicados
│   └── 1.5.6 Persistir calendario
├── 1.6 Partidos
│   ├── 1.6.1 Seleccionar partido
│   ├── 1.6.2 Registrar goles
│   ├── 1.6.3 Registrar tarjetas y eventos
│   ├── 1.6.4 Calcular resultado
│   ├── 1.6.5 Guardar acta
│   └── 1.6.6 Cerrar acta
├── 1.7 Posiciones
│   ├── 1.7.1 Actualizar partidos
│   ├── 1.7.2 Actualizar resultados
│   ├── 1.7.3 Actualizar puntos
│   ├── 1.7.4 Actualizar goles
│   ├── 1.7.5 Calcular diferencia
│   └── 1.7.6 Aplicar reglas de ordenamiento
├── 1.8 Consultas
│   ├── 1.8.1 Consultar calendario
│   ├── 1.8.2 Consultar resultados
│   ├── 1.8.3 Consultar posiciones
│   ├── 1.8.4 Consultar estadísticas
│   └── 1.8.5 Controlar información restringida
└── 1.9 Calidad y documentación
    ├── 1.9.1 Pruebas
    ├── 1.9.2 Integración
    ├── 1.9.3 Documentación
    └── 1.9.4 Actas
```

---

## 📋 5. Ingeniería de Requisitos (RF y RNF)

### 5.1 Requisitos Funcionales (`RF-01` a `RF-33`)

| ID | Descripción del Requisito Funcional | HU Asociada |
|---|---|---|
| **RF-01** | Autenticar usuarios con credenciales. | HU-01 |
| **RF-02** | Identificar el rol después de autenticarse. | HU-01 |
| **RF-03** | Restringir funcionalidades según el rol. | HU-01 |
| **RF-04** | Crear, consultar, modificar y eliminar torneos. | HU-02 |
| **RF-05** | Validar campos obligatorios del torneo. | HU-02 |
| **RF-06** | Solicitar confirmación antes de eliminar un torneo. | HU-02 |
| **RF-07** | Persistir cambios de los torneos. | HU-02 |
| **RF-08** | Mostrar y almacenar el formato seleccionado. | HU-03 |
| **RF-09** | Soportar *Todos contra todos* y *Eliminación directa*. | HU-03 |
| **RF-10** | Impedir generación de calendario sin formato definido. | HU-03 |
| **RF-11** | Registrar, consultar y modificar el equipo propio. | HU-04 |
| **RF-12** | Asociar el equipo con el Capitán que lo creó. | HU-04 |
| **RF-13** | Impedir modificaciones sobre equipos de otros capitanes. | HU-04 |
| **RF-14** | Agregar, editar y eliminar jugadores. | HU-05 |
| **RF-15** | Validar datos obligatorios y documentos duplicados. | HU-05 |
| **RF-16** | Validar límites de plantilla (5 a 15 jugadores) y edad (16 a 45 años) según reglas del torneo. | HU-05 |
| **RF-17** | Aprobar o rechazar inscripciones. | HU-06 |
| **RF-18** | Registrar el estado de inscripción. | HU-06 |
| **RF-19** | Utilizar únicamente equipos aprobados para el calendario. | HU-06 / HU-07 |
| **RF-20** | Generar calendario según el formato configurado. | HU-07 |
| **RF-21** | Evitar partidos duplicados. | HU-07 |
| **RF-22** | Registrar equipos, fecha y estado de cada partido generado. | HU-07 |
| **RF-23** | Almacenar el calendario generado. | HU-07 |
| **RF-24** | Registrar goles, tarjetas y otros eventos. | HU-08 |
| **RF-25** | Calcular el resultado a partir de los goles. | HU-08 |
| **RF-26** | Guardar y cerrar el acta. | HU-08 |
| **RF-27** | Impedir modificaciones no autorizadas después del cierre. | HU-08 |
| **RF-28** | Actualizar posiciones al cerrar un acta. | HU-09 |
| **RF-29** | Actualizar PJ, PG, PE, PP, puntos (PTS), GF y GC. | HU-09 |
| **RF-30** | Calcular diferencia de goles (DG) y ordenar según reglas (PTS → DG → GF). | HU-09 |
| **RF-31** | Consultar partidos, resultados, posiciones y estadísticas. | HU-10 |
| **RF-32** | Mantener las consultas consistentes con la base de datos. | HU-10 |
| **RF-33** | Ejecutar consultas sin modificar la información almacenada. | HU-10 |

### 5.2 Requisitos No Funcionales (`RNF-01` a `RNF-06`)

| ID | Categoría | Requisito No Funcional |
|---|---|---|
| **RNF-01** | Seguridad | El sistema debe controlar el acceso de acuerdo con el rol autenticado. |
| **RNF-02** | Integridad | La información mostrada debe corresponder con la información almacenada. |
| **RNF-03** | Persistencia | Los cambios indicados como persistentes deben conservarse en la base de datos. |
| **RNF-04** | Usabilidad | Los mensajes de error y validación deben ser comprensibles para el usuario. |
| **RNF-05** | Mantenibilidad | El sistema debe mantener componentes organizados en capas para facilitar cambios. |
| **RNF-06** | Control de acceso | La información restringida no debe estar disponible a usuarios sin permisos. |

---

## 🔄 6. Casos de Uso

| ID | Caso de Uso | Actor Principal | HU Relacionada |
|---|---|---|---|
| **CU-01** | Iniciar sesión | Usuario | HU-01 |
| **CU-02** | Gestionar torneo | Administrador | HU-02 |
| **CU-03** | Configurar formato | Administrador | HU-03 |
| **CU-04** | Gestionar equipo | Capitán | HU-04 |
| **CU-05** | Gestionar jugadores | Capitán | HU-05 |
| **CU-06** | Aprobar/rechazar inscripción | Administrador | HU-06 |
| **CU-07** | Generar calendario | Administrador | HU-07 |
| **CU-08** | Registrar resultado y eventos | Árbitro | HU-08 |
| **CU-09** | Actualizar tabla de posiciones | Sistema | HU-09 |
| **CU-10** | Consultar información del torneo | Usuario autorizado | HU-10 |

### Dependencias Clave entre Casos de Uso
* **CU-07 (`HU-07`)** depende de que exista un formato configurado en **CU-03 (`HU-03`)** y opera exclusivamente sobre equipos con inscripción aprobada en **CU-06 (`HU-06`)**.
* **CU-09 (`HU-09`)** se dispara automáticamente como consecuencia del cierre de un acta arbitral en **CU-08 (`HU-08`)**.
* **CU-10 (`HU-10`)** consulta de forma íntegra y en modo solo lectura la información generada por todos los módulos anteriores.

---

## 📌 7. Historias de Usuario y Reglas de Negocio

Las **10 Historias de Usuario oficiales** corresponden a los Issues `#9` al `#18` del repositorio:

### HU-01 — Autenticación y control de acceso por roles (`Issue #9`)
* **Historia:** *Como usuario del sistema, quiero iniciar sesión con mis credenciales, para acceder de forma segura a las funcionalidades correspondientes a mi rol.*
* **Criterios de aceptación clave:** Validación de credenciales válidas/inválidas con mensajes de error (CA-01, CA-02), identificación automática de rol tras iniciar sesión (CA-03), redirección de vistas según perfil de Administrador, Capitán o Árbitro (CA-04 a CA-06) y bloqueo de acceso a módulos no autorizados (CA-07).

### HU-02 — Gestión de torneos (`Issue #10`)
* **Historia:** *Como Administrador, quiero gestionar los torneos de la plataforma, para mantener actualizada la información de las competencias que se encuentran en curso.*
* **Criterios de aceptación clave:** Creación ingresando mínimo nombre, fecha y formato (CA-01), validación de campos obligatorios (CA-02), consulta y modificación (CA-03, CA-04), eliminación condicionada con diálogo de confirmación (CA-05, CA-06) y persistencia en base de datos (CA-07).

### HU-03 — Configuración del formato del torneo (`Issue #11`)
* **Historia:** *Como Administrador, quiero seleccionar el formato de competición del torneo, para que el sistema pueda determinar correctamente la estructura de partidos.*
* **Criterios de aceptación clave:** Selección y almacenamiento entre las opciones *"Todos contra todos"* y *"Eliminación directa"* (CA-01 a CA-04), aplicación de las reglas del formato al generar el calendario (CA-05) y bloqueo de generación de calendario si no hay formato definido (CA-06).

### HU-04 — Registro y administración de equipos (`Issue #12`)
* **Historia:** *Como Capitán, quiero registrar y administrar mi equipo, para participar formalmente en los torneos disponibles.*
* **Criterios de aceptación clave:** Registro con nombre de equipo obligatorio y control de duplicados (CA-01 a CA-03), consulta y edición del propio equipo (CA-04, CA-05), asociación al Capitán creador (CA-07) y prohibición de modificar equipos de otros capitanes (CA-06).

### HU-05 — Gestión de jugadores de un equipo (`Issue #13`)
* **Historia:** *Como Capitán, quiero administrar la plantilla de jugadores de mi equipo, para mantener actualizada la información de los participantes del torneo.*
* **Reglas de negocio y criterios de aceptación:**
  * **Límite máximo de plantilla (`[X]`):** **15 jugadores** por equipo (CA-01).
  * **Límite mínimo de plantilla (`[Y]`):** **5 jugadores** por equipo para permitir eliminaciones (CA-05).
  * **Rango de edad permitido:** Entre **16 y 45 años cumplidos** verificados con la fecha de nacimiento (CA-07).
  * **Datos obligatorios y unicidad:** Nombre completo, número de documento (sin duplicados en la misma plantilla), fecha de nacimiento y número de camiseta, con persistencia permanente y protección frente a edición de otros capitanes (CA-02, CA-03, CA-04, CA-06, CA-08).

### HU-06 — Aprobación de inscripción de equipos (`Issue #14`)
* **Historia:** *Como Administrador, quiero aprobar o rechazar la inscripción de los equipos, para controlar qué equipos pueden participar oficialmente en el torneo.*
* **Criterios de aceptación clave:** Listado de equipos pendientes (CA-01), aprobación o rechazo con persistencia del estado (CA-02 a CA-04), inclusión exclusiva de equipos aprobados en el calendario oficial (CA-05, CA-06) y consulta de estado por parte del Capitán (CA-07).

### HU-07 — Generación automática del calendario (`Issue #15`)
* **Historia:** *Como Administrador, quiero generar automáticamente el calendario del torneo, para evitar errores y reducir el trabajo manual de programación de partidos.*
* **Criterios de aceptación clave:** Uso exclusivo de equipos aprobados y verificación de formato previo (CA-01, CA-02), emparejamiento completo en *"Todos contra todos"* o estructuración por rondas en *"Eliminación directa"* sin duplicar partidos (CA-03 a CA-05), registro de equipos, fecha y estado de cada partido, consulta y persistencia en base de datos (CA-06 a CA-08).

### HU-08 — Registro de resultados y eventos del partido (`Issue #16`)
* **Historia:** *Como Árbitro, quiero registrar el resultado y los eventos de un partido, para mantener actualizada la información oficial del torneo.*
* **Criterios de aceptación clave:** Selección de partido programado (CA-01), captura de goles por equipo, tarjetas y eventos (CA-02, CA-03), cálculo automático del resultado final (CA-04), guardado y cierre del acta arbitral bloqueando ediciones posteriores no autorizadas (CA-05 a CA-08).

### HU-09 — Actualización automática de tabla de posiciones (`Issue #17`)
* **Historia:** *Como participante del torneo, quiero consultar una tabla de posiciones actualizada automáticamente, para conocer la situación de mi equipo dentro de la competencia.*
* **Reglas de negocio y criterios de aceptación:**
  * Se dispara únicamente cuando el Árbitro valida/cierra el acta (CA-01, CA-06).
  * Recalcula automáticamente: Partidos Jugados (**PJ**), Ganados (**PG**), Empatados (**PE**), Perdidos (**PP**), Puntos (**PTS**), Goles a Favor (**GF**), Goles en Contra (**GC**) y Diferencia de Goles (**DG = GF - GC**) (CA-02 a CA-04).
  * **Criterios de ordenamiento y desempate (CA-05):** 1.º Mayor puntaje (**PTS**) → 2.º Mayor diferencia de goles (**DG**) → 3.º Mayor cantidad de goles a favor (**GF**).

### HU-10 — Consulta de calendario, resultados y estadísticas (`Issue #18`)
* **Historia:** *Como usuario autorizado, quiero consultar la información actualizada del torneo, para conocer los próximos partidos, resultados, posiciones y estadísticas de los equipos.*
* **Reglas de negocio y criterios de aceptación:**
  * Selección de torneo y visualización de partidos programados, finalizados con marcador y tabla de posiciones (CA-01 a CA-04).
  * **Estadísticas generales disponibles (CA-05):**
    1. Resumen de partidos jugados/programados, total de goles anotados y promedio de goles por partido.
    2. Equipo más goleador (mayor cantidad de **GF**).
    3. Valla menos vencida (menor cantidad de **GC**).
    4. Balance disciplinario de tarjetas amarillas y rojas registradas.
  * Consistencia con la base de datos, control de permisos y ejecución en modo solo lectura (CA-06 a CA-08).

---

## 🚀 8. Planeación Ágil, Estimación y Sprints

### Enfoque Metodológico y Criterio de Terminado (*Definition of Done*)
El desarrollo se organiza mediante iteraciones cortas (4 Sprints de 2 semanas cada uno) gestionadas en GitHub Projects e impulsadas por historias de usuario. Una Historia de Usuario se considera **Terminada (`Done`)** únicamente cuando su funcionalidad está implementada, integrada con los incrementos anteriores y validada frente a la totalidad de sus criterios de aceptación.

### Estimación de Esfuerzo (Story Points)
La estimación del equipo suma un total de **55 Story Points (SP)** distribuidos en las 10 Historias de Usuario (promedio de **5.50 SP** por historia, mediana de **5.00 SP**, mínimo de **3 SP** y máximo de **8 SP**):

| HU | Issue | Historia de Usuario | Story Points (SP) | Talla (`Size`) | Prioridad | Sprint |
|---|---|---|---:|---|---|---|
| **HU-01** | `#9` | Autenticación y control de acceso por roles | 5 | M | P0 | Sprint 1 |
| **HU-02** | `#10` | Gestión de torneos | 5 | M | P0 | Sprint 1 |
| **HU-03** | `#11` | Configuración del formato del torneo | 3 | S | P0 | Sprint 1 |
| **HU-04** | `#12` | Registro y administración de equipos | 5 | M | P1 | Sprint 2 |
| **HU-05** | `#13` | Gestión de jugadores de un equipo | 8 | L | P1 | Sprint 2 |
| **HU-06** | `#14` | Aprobación de inscripción de equipos | 3 | S | P1 | Sprint 2 |
| **HU-07** | `#15` | Generación automática del calendario | 8 | L | P2 | Sprint 3 |
| **HU-08** | `#16` | Registro de resultados y eventos del partido | 8 | L | P2 | Sprint 3 |
| **HU-09** | `#17` | Actualización automática de tabla de posiciones | 5 | M | P2 | Sprint 4 |
| **HU-10** | `#18` | Consulta de calendario, resultados y estadísticas | 5 | M | P2 | Sprint 4 |
| **Total** | — | **10 Historias de Usuario** | **55** | — | — | **4 Sprints** |

### Planificación de Sprints (Milestones de GitHub)

| Sprint / Milestone | Periodo (2 semanas) | Fecha Límite | Historias Incluidas | Esfuerzo (SP) | Estado en GitHub |
|---|---|---|---|---:|---|
| **Sprint 1 — Acceso y Configuración** | 28/09/2026 – 12/10/2026 | 12/10/2026 | `HU-01`, `HU-02`, `HU-03` | 13 SP | 66% completado (2/3 cerradas: `HU-01`, `HU-02`) |
| **Sprint 2 — Participantes** | 12/10/2026 – 26/10/2026 | 26/10/2026 | `HU-04`, `HU-05`, `HU-06` | 16 SP | 0% completado (3 abiertas) |
| **Sprint 3 — Competición** | 26/10/2026 – 09/11/2026 | 09/11/2026 | `HU-07`, `HU-08` | 16 SP | 0% completado (2 abiertas) |
| **Sprint 4 — Información** | 09/11/2026 – 23/11/2026 | 23/11/2026 | `HU-09`, `HU-10` | 10 SP | 0% completado (2 abiertas) |

---

## 📅 9. Calendario General de Actividades

Cronograma de **12 semanas** alineado con las entregas documentales y los cierres de cada Milestone:

| Semana | Fechas | Fase / Sprint | Actividades Principales |
|---:|---|---|---|
| **1** | 14/09/2026 – 21/09/2026 | Fase Inicial | Levantamiento de requisitos, WBS, Lean Canvas, organigrama y planeación ágil. |
| **2** | 21/09/2026 – 28/09/2026 | Fase Inicial | Cierre de Primera Entrega documental, arquitectura base y modelo de datos. |
| **3** | 28/09/2026 – 05/10/2026 | **Sprint 1** | Desarrollo de `HU-01` (Autenticación y roles) y `HU-02` (Gestión de torneos). |
| **4** | 05/10/2026 – 12/10/2026 | **Sprint 1** *(Cierre: 12/10)* | Desarrollo de `HU-03` (Configuración del formato) e integración del Sprint 1. |
| **5** | 12/10/2026 – 19/10/2026 | **Sprint 2** | Desarrollo de `HU-04` (Registro de equipos) e inicio de `HU-05` (Gestión de jugadores). |
| **6** | 19/10/2026 – 26/10/2026 | **Sprint 2** *(Cierre: 26/10)* | Cierre de `HU-05` (Jugadores), `HU-06` (Aprobación de inscripciones) e integración del Sprint 2. |
| **7** | 26/10/2026 – 02/11/2026 | **Sprint 3** | Desarrollo de `HU-07` (Generación automática del calendario). |
| **8** | 02/11/2026 – 09/11/2026 | **Sprint 3** *(Cierre: 09/11)* | Desarrollo de `HU-08` (Registro de resultados y eventos del partido) e integración del Sprint 3. |
| **9** | 09/11/2026 – 16/11/2026 | **Sprint 4** | Desarrollo de `HU-09` (Actualización automática de tabla de posiciones). |
| **10** | 16/11/2026 – 23/11/2026 | **Sprint 4** *(Cierre: 23/11)* | Desarrollo de `HU-10` (Consulta de calendario, resultados y estadísticas) e integración del Sprint 4. |
| **11** | 23/11/2026 – 30/11/2026 | Cierre y QA | Pruebas integrales del sistema y validación de criterios de aceptación. |
| **12** | 30/11/2026 – 07/12/2026 | Entrega Final | Consolidación de documentación técnica final y sustentación del proyecto. |

---

## 📝 10. Historial de Actas de Reunión

Resumen ejecutivo de las sesiones de seguimiento realizadas por el equipo a través de Google Meet:

| Acta | Fecha y Hora | Temas y Decisiones Principales | Entregables Completados |
|---|---|---|---|
| **Acta #1** | 14/09/2026 (08:00 - 09:30) | Alineación inicial del equipo, adopción de marco ágil (Scrum/Kanban) y creación del repositorio base. | `README.md`, `herramientas.md` |
| **Acta #2** | 15/09/2026 (09:00 - 10:30) | Aprobación del desglose de trabajo, propuesta de valor y actualización de nombres/roles en el organigrama. | `WBS.md`, `canvas.md`, `organigrama.md` |
| **Acta #3** | 16/09/2026 (08:00 - 09:00) | Consolidación y aprobación de los 33 requisitos funcionales (`RF-01` a `RF-33`) y 6 no funcionales (`RNF-01` a `RNF-06`). | `requisitos-funcionales.md`, `requisitos-no-funcionales.md` |
| **Acta #4** | 17/09/2026 (09:00 - 10:00) | Validación de flujos de interacción y estandarización del backlog de Historias de Usuario (*Como / Quiero / Para*). | `casos-de-uso.md`, `historias-usuario.md` |
| **Acta #5** | 18/09/2026 (09:00 - 09:40) | Definición del flujo funcional ágil y estimación de esfuerzo mediante Planning Poker / Story Points (55 SP). | `planeacion-agil.md`, `estimacion.md` |
| **Acta #6** | 21/09/2026 (09:00 - 09:20) | Estructuración de los 4 Sprints de 2 semanas y cronograma general de 12 semanas. | `plan-sprints.md`, `calendario.md` |
| **Acta #7** | 22/09/2026 (10:00 - 10:30) | Verificación integral de entregables, cierre de actas y aprobación del reporte gerencial de la Primera Entrega. | `reporte-gerencial.md`, `actas.md`, `README.md` |
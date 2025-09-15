## **Sprint 4 - Planning** 

Sprint 4 - Planning


Fecha: 26/08/2025

Durante esta ceremonia, el equipo definió el Goal del Sprint 4, enfocado en consolidar el desarrollo de la aplicación. Hasta el momento ya se completaron las vistas principales de la SPA en Angular (Home, Registro e Inicio de Sesión, Dashboard, Gestión de Contenido y Quiénes Somos).

El siguiente paso es avanzar con:

Implementación de servicios que consuman APIs de prueba para obtener datos dinámicos en las vistas.

Diseño de Base de Datos en sus tres niveles: Conceptual, Lógico y Físico.

Preparación y entrega del script de la base de datos.

También se discutió la organización de estas nuevas tareas en el tablero Kanban, estableciendo responsables y prioridades para mantener un flujo de trabajo ordenado.

Todos los integrantes participaron activamente en la ceremonia.



## **Sprint 4 - Dailys**

Fecha: 28/08/2025

En esta reunión, el equipo revisó el avance del Sprint anterior. La SPA y todas sus vistas principales ya están finalizadas.
El foco actual está en integrar los servicios de prueba y avanzar en el diseño de la base de datos.


Fecha: 29/08/2025

Se discutió la creación de servicios en Angular para centralizar el consumo de APIs. Cada módulo tendrá su propio servicio para mantener la estructura modular.
Se avanzó en la implementación de métodos GET para usuarios, deportes y horarios, y en pruebas de conexión con la API de prueba.


Fecha: 03/09/2025

Se refactorizó el código y se redefinieron los estilos, separando los globales de los específicos de cada componente para mejorar la mantenibilidad y consistencia visual.


Fecha: 10/09/2025

Se definieron Tech Tasks para tareas técnicas fuera de las historias de usuario.
Dentro de estas tareas se avanzó en la creación de la base de datos con el siguiente script:

Tablas:

deportes (id, nombre).

horarios (id, id_deporte, día y hora, FK a deportes).

usuarios (id, datos personales, tipo de usuario).

registros (id, FK a usuarios y horarios).

Se documentaron relaciones y restricciones de integridad, y se planificaron pruebas de inserción de datos antes de integrar con los servicios Angular.


Fecha 14/09/2025
Durante la reunion el equipo se decidio de ultimar detalles, se llevo a cabo la revision de la aplicacion y todo el equipo quedo contento con la finalizacion de la aplicacion. A la vez, se subio el trabajo a la rama release teniendo en cuenta el versionado.



## Retrospective 


## Review 

semana 11 

*Respuestas Selección Múltiple - http://preguntas-semana11.txt*

Pregunta 1: B. Un sistema que permite almacenar y consultar información estructurada.
Pregunta 2: A. Crear, leer, actualizar y eliminar datos.
Pregunta 3: B. Identificar usuarios y controlar quién puede acceder a ciertas funciones.
Pregunta 4: B. Para evitar riesgos de privacidad o uso indebido de la información.
*modelo-datos.txt*
Entidad: Causa

Campos principales:
- id
- titulo
- descripcion
- fecha

Propósito:
Guardar las causas comunitarias que serán visibles en la plataforma para que los ciudadanos conozcan los problemas y puedan apoyarlos.

Entidad: Apoyo

Campos principales:
- id
- causa_id
- nombre
- fecha

Propósito:
Registrar a las personas que apoyan cada causa. Así se puede contar cuántos apoyos tiene y generar la petición formal.
*autenticacion.txt*
El login permite identificar a un usuario antes de darle acceso a ciertas funciones de la aplicación. 

Algunas rutas deben estar protegidas porque contienen información privada, datos de usuarios o acciones importantes como crear o eliminar causas. Si no están protegidas cualquier persona podría modificar la información.

No se debe exponer públicamente información sensible como contraseñas, documentos de identidad, teléfonos, direcciones, correos, tokens o claves de API. Esto protege la privacidad y seguridad de los usuarios.
*interfaz.txt*
Propuesta corta para la interfaz de "Petición en 3 Clics":
La interfaz debe ser simple y clara para que cualquier ciudadano la use.


Reflexión Semana 11

En esta semana aprendí la importancia de la base de datos para guardar la información, la autenticación para proteger a los usuarios y el diseño de una interfaz fácil de usar.
Entendí que para crear soluciones con impacto social se necesita organizar bien los datos, cuidar la privacidad de las personas y hacer que la tecnología sea accesible para todos. 

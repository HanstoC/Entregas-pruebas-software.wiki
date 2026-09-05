## Ambigüedades, vacíos, riesgos o conflictos

### Ambigüedades identificadas

- **Personas Autorizadas**: Se nos pide registrar personas autorizadas, pero no define los criterios de autorización ni el rol que autoriza de primera mano a estas personas

- **Inicio de Sesión**: No queda claro si el catálogo de equipos es público (osea que el inicio de sesión es para cuando se hace la solicitud) o si el sistema es cerrado y recién después de autenticarse está disponible el catálogo

- **Confiable**: El requerimiento de "simple y confiable" es poco preciso, no especifica si se refiere a la estabilidad del software, evitar topes de horario en las reservas, pocas opciones en la interfaz, etc.

- **Gestión de Rechazos**: Se indica que el encargado aprueba solicitudes, pero no se hace referencia en ningún momento a un flujo de rechazo, tampoco si es que se necesita un motivo respaldando un rechazo

### Vacíos identificados

- **Características de los Equipos**: Se nos solicita registrar equipos pero no se nos dan unos atributos mínimos (id, estado, categoría, etc.) necesarios para la gestión.
- **Límites de Préstamo y Anticipación**: Se permite pedir "uno o más equipos", pero no está definido un límite por persona, tampoco hay una anticipación máxima para reservas futuras (1 semana, 72 horas, etc.) y falta a su vez un tiempo máximo de préstamo

### Riesgos identificados

- **Atrasos**: Se nos pide que el sistema debe tener la capacidad de consultar sobre préstamos atrasados, pero no define si hay un proceso pre-existente que cambia el estado cuando llega la fecha, tampoco indica penalizaciones (como un veto temporal) para los que no devuelvan el equipo a tiempo.

### Conflictos identificados

- **Cancelaciones**: Se nos mencionan las cancelaciones y las devoluciones, pero no nos da la diferencia a nivel operativo entre cancelar una solicitud (que es antes de recibir el equipo) y el aborto de un préstamo mientras este aún está vigente

## Preguntas que realizaría al cliente

- Cuál es la cantidad límite de equipos que una persona puede tener reservada o prestados al mismo tiempo?

- Cuál es el límite de anticipación de las reservas?

- Cuál es el límite de tiempo de una reserva?

- En caso de que un préstamo se marque como atrasado habrá penalizaciones?

- Sólo se puede cancelar la reserva si no está "enEjecución" (ese nombre le pusimos al estado en mi grupo)?

- El inicio de sesión es obligatorio?

- Habrá un estado de los equipos, por si alguno falla no sea reservado nuevamente?

- ¿Cómo se realiza el registro inicial de una "persona autorizada"? ¿El Encargado debe crear cada cuenta manualmente o se asume una carga masiva inicial de usuarios?

- Cuando el Encargado decide rechazar solicitudes, ¿es obligatorio registrar un motivo textual que justifique la decisión?

- ¿Existen equipos que requieran permisos especiales (ej. solo profesores), o cualquier solicitante puede pedir cualquier ítem del catálogo?

## Requerimiento mejorado propuesto

| ID Requerimiento | Descripción | Regla de Negocio Asociada (RN) | Criterio de Aceptación Asociado (CA) | Casos de Prueba (TC) |
| --- | --- | --- | --- | --- |
| REQ-01 | El sistema debe proteger el acceso mediante inicio de sesión obligatorio y gestionar roles. | RN-05, RN-09 | CA-01 | TC-01 (Login exitoso), TC-02 (Login fallido) |
| REQ-02 | El sistema debe permitir consultar el catálogo de equipos disponibles. | RN-08 | CA-02 | TC-03 (Visualización del Catálogo) |
| REQ-03 | El Solicitante debe poder pedir la reserva de equipos bajo límites establecidos. | RN-01, RN-02 | CA-03 | TC-04 (Intento de exceder límite) |
| REQ-04 | El sistema debe evitar bloqueos y calcular la disponibilidad sin cruce de fechas. | RN-06, RN-11 | CA-04 | TC-05 (Reserva en fecha ocupada) |
| REQ-05 | El Encargado debe poder aprobar solicitudes pendientes. | RN-09 | CA-05 | TC-06 (Fallo de permisos de aprobación) |
| REQ-06 | El Encargado debe poder rechazar solicitudes y liberar el inventario. | RN-10 | CA-06 | TC-07 (Rechazo y nueva reserva) |
| REQ-07 | El Encargado debe registrar entregas físicas de los equipos. | RN-07 | CA-07 | TC-08 (Entrega sin aprobación previa) |
| REQ-08 | El Encargado debe registrar devoluciones para finalizar el préstamo. | RN-12 | CA-08 | TC-09 (Flujo de Devolución Normal) |
| REQ-09 | El sistema debe permitir registrar cancelaciones por parte del solicitante. | RN-04 | CA-09 | TC-10 (Cancelar préstamo vigente) |
| REQ-10 | El sistema debe permitir consultar préstamos atrasados y aplicar vetos. | RN-03 | CA-10 | TC-11 (Listado de Morosos) |

## Reglas de negocio (Supuestos)

| ID | Categoría | Regla de Negocio Propuesta (Supuesto) |
| --- | --- | --- |
| RN-01 | Límites de Préstamo | Un solicitante puede reservar o tener prestado como máximo 1 equipo al mismo tiempo. |
| RN-02 | Tiempos y Anticipación | Las solicitudes de reservas futuras tienen un límite de anticipación de 2 semanas desde la fecha actual y el préstamo tiene una duración máxima de 1 día hábil. |
| RN-03 | Penalizaciones | Cualquier préstamo detectado como 'Atrasado' provocará un veto automático de 7 días calendario contados desde la fecha de devolución, que impide nuevas solicitudes en la plataforma para el usuario infractor. |
| RN-04 | Cancelaciones | Una solicitud solo puede ser cancelada por el solicitante cuando se encuentra 'Pendiente' o 'Activa'. |
| RN-05 | Autenticación | El inicio de sesión es obligatorio, no existirá una vista pública del catálogo en el sistema. |
| RN-06 | Control de Concurrencia | Si una nueva solicitud se solapa con una reserva "Activa" o con un préstamo "enEjecución" para el mismo equipo, se rechazará ipso facto. |
| RN-07 | Pre-requisito de Entrega | El encargado está impedido de entregar un equipo físico y pasarlo a "enEjecución" si no existe una solicitud previamente aprobada por el sistema. |
| RN-08 | Estados Físicos del Equipo | Solo los equipos que se encuentren en estado "Operativo" serán candidatos a reservas; los encargados pueden cambiar los estados a "En Mantenimiento" o "Dado de Baja". |
| RN-09 | Gestión de Accesos | La creación, modificación y habilitación de nuevas cuentas se hará exclusivamente a través del rol del Encargado; no se permite el autorregistro. |
| RN-10 | Trazabilidad de Rechazos | Todo rechazo de solicitud pasará a un estado final de "Rechazado" que liberará la fecha reservada sin necesidad de registrar una justificación textual. |
| RN-11 | Consistencia Local | Para garantizar la confiabilidad, cada vez que se ejecute una transición de estado, el script validará nuevamente la disponibilidad en los JSON antes de aplicar el cambio. |
| RN-12 | Devoluciones | El registro de una devolución finaliza el ciclo del préstamo, regresando el equipo a la bolsa de disponibilidad para nuevas reservas. |

### Alcance

- Desarrollar un sistema interactivo operado exclusivamente por línea de comandos
- Persistencia de la información usando archivos locales (JSON) para gestionar usuarios, equipos y solicitudes sin necesidad de un motor de BD
- Modulo de autenticación básica que proteja el acceso y diferencie roles entre Solicitante y Encargado
- Flujo completo de control de equipos: visualizar el catálogo, ingresar la solicitud, aprobación o rechazo de esta, registro de entrega del equipo, devolución y cancelación
- Generación de un archivo de logs que registre los eventos y los errores
- Inclusión de un set de datos de demostraicón iniciales

### Exclusiones

- Desarrollo de interfaces gráficas (GUI) o plataforma web
- Integración de BD's SQL o Cloud
- Automatización de notificaciones externas
- Gestión de inventario de piezas consumibles

## Criterios de Aceptación

| ID | Criterio de Aceptación (Verificable) | Regla / Restricción Asociada |
| --- | --- | --- |
| CA-01 | El sistema bloquea el acceso y muestra un error si el usuario no ingresa credenciales registradas. | RN-05 |
| CA-02 | El catálogo solo despliega en pantalla los equipos cuyo atributo de estado sea "Operativo". | RN-08 |
| CA-03 | El sistema impide procesar la solicitud y lanza una alerta si el usuario intenta pedir un 2° equipo. | RN-01 |
| CA-04 | El sistema impide la creación de una solicitud que se solape en fechas con una aprobada o en vigencia para el mismo equipo. | RN-06, RN-11 |
| CA-05 | El sistema bloquea cualquier intento de un usuario con Rol "Solicitante" para aprobar solicitudes. | RN-09 |
| CA-06 | Al rechazar una solicitud, el equipo queda instantáneamente disponible para ser reservado en esa misma fecha por otro usuario. | RN-10 |
| CA-07 | El sistema oculta o bloquea la opción de registrar entrega si la solicitud está en estado "Pendiente". | RN-07 |
| CA-08 | Al registrar una devolución, la solicitud se cierra y el equipo no refleja restricciones para nuevas reservas. | RN-12 |
| CA-09 | El sistema bloquea la opción de cancelar por parte del solicitante si el préstamo marca "enEjecución". | RN-04 |
| CA-10 | El menú de mora muestra a los usuarios con fecha vencida y les impide generar nuevas solicitudes por 7 días. | RN-03 |
| CA-11 | La app debe poder instalarse y ejecutarse correctamente siguiendo al pie de la letra las instrucciones del README. | Entorno y Despliegue |
| CA-12 | El sistema debe ser capaz de manejar errores en el ingreso de datos (ej. letras en lugar de números), mostrando un mensaje de error sin que el programa aborte. | Manejo de Errores |
| CA-13 | Toda operación crítica debe generar una línea de texto en el archivo de log con fecha, usuario y acción. | Trazabilidad |
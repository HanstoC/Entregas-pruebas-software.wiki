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

- a

## Reglas de negocio (Supuestos)

|ID|Categoría|Regla de Negocio Propuesta (Supuesto)|
|---|---|---|
|RN-01|Límites de Préstamo| Un solicitante puede reserva o tener prestados como máximo 1 equipo al mismo tiempo|
|RN-02|Tiempos y Anticipación| Las solicitudes de reservas futuras tienen un límite de 2 semanas desde la fecha actual y el préstamo tiene una duración máxima de 1 día hábil|
|RN-03|Penalizaciones| Cualquier préstamo detectado como "Atrasado" provocará un veto de 7 días de la plataforma|
|RN-04|Cancelaciones| Un solicitante solo puede cancelar si la solicitud está en un estado distinto a "enEjecución"|
|RN-05|Autenticación| El inicio de sesión es obligatorio, no existirá una vista pública del sistema|
|RN-06|Control de Concurrencia de Fechas| Si la solicitud se solapa con una reserva "Activa" o con un préstamo "enEjecución" para el mismo equipo se rechazará ipso facto|
|RN-07|Pre-requisito de Entrega| El encargado está impedido de entregar un equipo físico sin solicitud previamente aprobada por sistema|
|RN-08|Estados Físicos del Equipo| Solo los equipos que se encuentren en un estado Operativo serán candidatos a reservas, los encargados pueden cambiar los estados a En Mantenimiento o Dado de Baja dependiendo de la situación|
|RN-09| Gestión de Accesos | Para crear, modificar y habilitar nuevas cuentas se hará a través del rol del Encargado, no se permite el autorregistro libre|
|RN-10| Trazabilidad de Rechazos | Todo rechazo de solicitud pasará a un estado final de "Rechazado" que liberará la fecha reservada sin necesidad de una justificación |
|RN-11| Consistencia Local | Para garantizar la confiabilidad, cada vez que se ejecute una operación de transición de estado, el script validará nuevamente la disponibilidad en los archivos JSON antes de aplicar el cambio, mitigando cruces de información |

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

|ID|Criterio de Aceptación | Regla / Restricción Asociada |
|---|---|---|
|CA-01| La app debe poder instalarse y ejecutarse correctamente siguiendo al pie de la letra las instrucciones del README | Entorno y Despliegue|
|CA-02| El sistema debe bloquear cualquier intento de un usuario con Rol de "Solicitante" para aprobar solicitudes, registrar entregas o registrar devoluciones | Seguridad y Roles|
|CA-03| El sistema debe impedir la creación de una solicitud que se solape con una previamente aprobada o en vigencia para el mismo equipo | Lógica de Negocio|
|CA-04| El sistema debe ser capaz de manejar errores en el ingreso de datos, mostrando un mensaje de error acorde | Manejo de Errores|
|CA-05| Toda operación crítica debe generar una línea de texto en el archivo de log con fecha, usuario y acción | Trazabilidad|
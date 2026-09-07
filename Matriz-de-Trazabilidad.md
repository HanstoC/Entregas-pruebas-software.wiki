

La siguiente matriz relaciona los requerimientos del sistema con sus reglas de negocio, criterios de aceptación, evidencia de implementación, casos de prueba ejecutados y resultados obtenidos.

| Requerimiento | Descripción | Regla de negocio | Criterio de aceptación | Evidencia de implementación | Casos de prueba | Resultado |
|---|---|---|---|---|---|---|
| REQ-01 | El sistema debe exigir autenticación y controlar el acceso según el rol del usuario. | RN-05, RN-09 | CA-01 | Módulo de inicio de sesión, diferenciación de menús por rol y registros en `app.log`. | TC-01, TC-02, TC-09 | `PASS` |
| REQ-02 | El sistema debe permitir consultar los equipos disponibles para préstamo. | RN-08 | CA-02 | Catálogo/listado de equipos y consulta de disponibilidad. | TC-03 | `PENDIENTE / NO EJECUTADO` |
| REQ-03 | El Solicitante debe poder realizar solicitudes respetando los límites definidos para préstamos y reservas. | RN-01, RN-02 | CA-03 | Creación de solicitudes y persistencia de reservas en `bookings.json`. | TC-04, TC-05, TC-06, TC-07, TC-15 | `FAIL` |
| REQ-04 | El sistema debe impedir que un mismo equipo quede reservado simultáneamente para usuarios distintos en una misma fecha. | RN-06, RN-11 | CA-04 | Consulta de disponibilidad y validación de reservas existentes en `bookings.json`. | TC-08 | `PENDIENTE / NO EJECUTADO` |
| REQ-05 | Solo un usuario Encargado puede aprobar una solicitud de préstamo. | RN-09 | CA-05 | Separación de opciones disponibles según rol y modificación del estado de las solicitudes. | TC-09, TC-15 | `PASS` |
| REQ-06 | El Encargado debe poder rechazar una solicitud y liberar el equipo asociado. | RN-10 | CA-06 | Cambio de estado de la solicitud y posterior actualización de disponibilidad. | TC-10 | `PASS` |
| REQ-07 | Una entrega solo puede registrarse cuando la solicitud se encuentre previamente aprobada. | RN-07 | CA-07 | Gestión de estados de la solicitud y registro de entrega. | TC-11, TC-15 | `PARCIAL` |
| REQ-08 | El Encargado debe poder registrar la devolución de un equipo y finalizar el préstamo. | RN-12 | CA-08 | Cambio de estado a `Devuelto`, registro de `fechaDevolucionReal` y liberación del equipo. | TC-15 | `PASS` |
| REQ-09 | El Solicitante debe poder cancelar o eliminar su propia solicitud mientras se encuentre en un estado permitido. | RN-04 | CA-09 | Gestión de solicitudes propias desde el menú del Solicitante. | TC-19 | `FAIL` |
| REQ-10 | El sistema debe identificar préstamos atrasados y aplicar la penalización correspondiente al usuario. | RN-03 | CA-10 | Registro de fecha esperada, fecha real de devolución y campo `penalizacion` en `bookings.json`. | TC-14 | `FAIL` |


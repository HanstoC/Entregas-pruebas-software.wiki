# Objetivo

El objetivo de la estrategia de pruebas es que la aplicación desarrollada implemente correctamente los requerimientos `REQ`, reglas de negocio `RN` y criterios de acpetación `CA` definidos para el proyecto.

Las pruebas fueron diseñadas siguiendo un enfoque de caja negra, tomando como referencia los `REQ`, `RN` y `CA` definidos previamente. De esta forma, los resultados esperados de los casos de prueba `TC` fueron establecidos antes de revisar y/o modificar la implementación.

Durante la ejecución y análisis de resultados, se revisó la implementación cuando fue necesario para preparar datos de prueba, reproducir fallos/defectos e identificar sus posibles causas.


# Alcance de las pruebas
  
Las pruebas consideran las siguientes funcionalidades incluidas dentro del [alcance](https://github.com/HanstoC/Entregas-pruebas-software/wiki/An%C3%A1lisis-de-Requerimiento#alcance) del proyecto:

1. Autenticación de usuarios.
1. Control de acceso según rol.
1. Consulta de equipos.
1. Gestión de disponibilidad.
1. Creación de solicitudes de reserva.
1. Aprobación y rechazo de solicitudes.
1. Registro de entregas.
1. Registro de devoluciones.
1. Cancelación de solicitudes.
1. Detección de préstamos atrasados.
1. Manejo de entradas inválidas.
1. Persistencia mediante archivos JSON.
1. Registro de eventos mediante logs.
1. Instalación y ejecución siguiendo el archivo `README.md`.


# Enfoque 

Los casos de prueba fueron diseñados, siguiendo estas categorías:
- **Pruebas funcionales:** verifican el comportamiento esperado de las funcionalidades.
- **Pruebas de borde:** evalúan valores límite, definidos por las reglas de negocio
- **Pruebas negativas:** utilizan operaciones no permitidas o entradas inválidas.
- **Pruebas combinadas:** combinan una o más reglas de negocio para detectar inconsistencias.
- **Prueba de escenario completo:** recorre el ciclo completo de préstamo (solicitud - devolución)

Cada caso de prueba se identifica mediante el formato `TC-XX` y se encuentra relacionado con uno o más requerimientos, reglas de negocio y criterios de aceptación.

# Registro de resultados

Para cada caso de prueba se registra, 

| Campo | Descripción |
|---|---|
| ID | Identificador único del caso, por ejemplo `TC-01`. |
| Requerimiento | Requerimiento relacionado (`REQ-XX`). |
| Regla de negocio | Regla relacionada (`RN-XX`). |
| Criterio de aceptación | Criterio verificado (`CA-XX`). |
| Tipo | Funcional, borde, negativo, combinado o escenario completo. |
| Precondiciones | Estado requerido antes de ejecutar la prueba. |
| Datos de prueba | Usuarios, equipos, fechas u otras entradas utilizadas. |
| Pasos | Secuencia ejecutada por el tester. |
| Resultado esperado | Comportamiento establecido por la especificación. |
| Estado | `PASS`, `FAIL` o `BLOCKED`. |
| Evidencia | Captura, log, archivo JSON u otra evidencia asociada. |
| Issue | Issue de GitHub relacionado en caso de detectar un defecto. |

---

# Casos de prueba

## TC-01: Inicio de sesión exitoso
Campo | Detalle
-- | --
Requerimiento | REQ-01
Regla de negocio | RN-05
Criterio de aceptación | -
Tipo | Funcional
Objetivo | Verificar que un usuario registrado pueda autenticarse correctamente.
Precondiciones | Debe existir un usuario Solicitante registrado y habilitado.
Datos de prueba | RUT válido y contraseña correcta del usuario de prueba.
Pasos | 1. Ejecutar la aplicación. 2. Ingresar el RUT registrado. 3. Ingresar la contraseña correcta.
Resultado esperado | El sistema autentica al usuario y muestra únicamente las opciones correspondientes al rol Solicitante.
Estado | `PASS`
Evidencia | Captura de consola y log de autenticación.
Issue | -

### Resultado de ejecución
<img width="951" height="413" alt="image" src="https://github.com/user-attachments/assets/743ab056-f25f-4a4a-ac39-f182fbd9554f" />

```log
2026-09-06 22:43:08,827 - [INFO] - Inicio de sesión exitoso
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se inicia sesión correctamente del usuario _Encargado_ con las credenciales del `README.md`. |
| Estado | `PASS` |
| Issue | - |

## TC-02: Inicio de sesión con credenciales incorrectas
Campo | Detalle
-- | --
Requerimiento | REQ-01
Regla de negocio | RN-05
Criterio de aceptación | CA-01
Tipo | Negativo
Objetivo | Verificar que el sistema impida el acceso con credenciales incorrectas.
Precondiciones | Debe existir un usuario registrado.
Datos de prueba | RUT registrado y contraseña incorrecta.
Pasos | 1. Ejecutar la aplicación. 2. Ingresar RUT válido. 3. Ingresar una contraseña incorrecta.
Resultado esperado | El sistema rechaza el acceso, informa el error y no permite acceder a ningún menú protegido.
Estado | `PASS`
Evidencia | Captura de consola y registro del intento fallido en log.
Issue | -

### Resultado de ejecución
<img width="950" height="202" alt="image" src="https://github.com/user-attachments/assets/6ceaba30-79f0-40b5-b309-6de395130207" />

```log
2026-09-06 22:56:50,929 - [WARNING] - Intento de inicio de sesión fallido para RUT: 678910
2026-09-06 22:56:50,929 - [ERROR] - No se pudo iniciar sesión. Terminando el programa.
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se intenta iniciar sesión con el usuario _Solicitante_ con las credenciales incorrectas, el programa rechaza la solicitud y termina. |
| Estado | `PASS` |
| Issue | - |

## TC-04: Creación de una solicitud válida
Campo | Detalle
-- | --
Requerimiento | REQ-03
Regla de negocio | RN-01, RN-02
Criterio de aceptación | -
Tipo | Funcional
Objetivo | Verificar que un Solicitante pueda crear una solicitud cuando cumple todas las reglas.
Precondiciones | Usuario sin préstamos/reservas activas. Equipo Operativo y disponible. Fecha dentro de los próximos 14 días.
Datos de prueba | Usuario `Solicitante`, equipo `Id herramienta = 1` y fecha válida.
Pasos | 1. Login como Solicitante. 2. Seleccionar realizar reserva. 3. Indicar fecha válida. 4. Seleccionar `Id herramienta = 1`.
Resultado esperado | Se crea la solicitud asociada al usuario y equipo y queda inicialmente en estado Pendiente.
Estado | `PASS`
Evidencia | Consola, JSON de reservas y log.
Issue | -

### Resultado de ejecución

<img width="950" height="465" alt="image" src="https://github.com/user-attachments/assets/02df6493-c9d6-46c9-8d25-38c04c8f112f" />


```log
2026-09-06 23:40:00,619 - [INFO] - Inicio de sesión exitoso
2026-09-06 23:41:37,243 - [INFO] - Reserva registrada exitosamente con el id: 2
```

```json
[
    {
        "idReserva": 0,
        "idHerramienta": 0,
        "rutSolicitante": "678910",
        "fecha": "01-09-2026",
        "fechaEntregaEsperada": "05-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 1,
        "idHerramienta": 1,
        "rutSolicitante": "678910",
        "fecha": "30-08-2026",
        "fechaEntregaEsperada": "04-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Aprobado",
        "penalizacion": 0
    },
    {
        "idReserva": 2,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "12-10-2026",
        "fechaEntregaEsperada": "15-10-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
]
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se realiza con éxito la reserva de la herramienta con el ID requerido con el usuario _Solicitante_ |
| Estado | `PASS` |
| Issue | - |

## TC-05: Solicitud de un segundo equipo
Campo | Detalle
-- | --
Requerimiento | REQ-03
Regla de negocio | RN-01
Criterio de aceptación | CA-03
Tipo | Borde / Combinado
Objetivo | Comprobar el límite máximo de un equipo simultáneo por Solicitante.
Precondiciones | El usuario ya posee una solicitud Activa o préstamo enEjecución correspondiente a un equipo.
Datos de prueba | Usuario S01 con E01; intenta solicitar E02.
Pasos | 1. Login como S01. 2. Intentar generar una nueva solicitud para E02.
Resultado esperado | El sistema rechaza la solicitud, informa que se alcanzó el máximo permitido y no agrega una nueva reserva al JSON.
Estado | `FAIL`
Evidencia | Consola y comparación de bookings.json antes/después.
Issue | #3

### Resultado de ejecución

<img width="947" height="270" alt="image" src="https://github.com/user-attachments/assets/25a6472b-048a-4744-8258-58ec8f1dfe57" />

<img width="944" height="269" alt="image" src="https://github.com/user-attachments/assets/1af6a91b-0c54-439a-8f04-566f4031a0b3" />


**Antes:**
```json
[
    {
        "idReserva": 0,
        "idHerramienta": 0,
        "rutSolicitante": "678910",
        "fecha": "01-09-2026",
        "fechaEntregaEsperada": "05-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 1,
        "idHerramienta": 1,
        "rutSolicitante": "678910",
        "fecha": "30-08-2026",
        "fechaEntregaEsperada": "04-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Aprobado",
        "penalizacion": 0
    }
]
```

**Despues:**
```json
[
    {
        "idReserva": 0,
        "idHerramienta": 0,
        "rutSolicitante": "678910",
        "fecha": "01-09-2026",
        "fechaEntregaEsperada": "05-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 1,
        "idHerramienta": 1,
        "rutSolicitante": "678910",
        "fecha": "30-08-2026",
        "fechaEntregaEsperada": "04-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Aprobado",
        "penalizacion": 0
    },
    {
        "idReserva": 2,
        "idHerramienta": "2",
        "rutSolicitante": "678910",
        "fecha": "12-09-2026",
        "fechaEntregaEsperada": "21-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 3,
        "idHerramienta": "0",
        "rutSolicitante": "678910",
        "fecha": "30-09-2026",
        "fechaEntregaEsperada": "07-10-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
]
```

| Campo | Detalle |
|---|---|
| Resultado obtenido |Se reserva un equipo correctamente para el usuario _Solicitante_, luego se reserva otra herramienta y el sistema lo permite y registra en el `.json` |
| Estado | `FAIL` |
| Issue | #3 |

## TC-06: Reserva exactamente 14 días hacia el futuro
Campo | Detalle
-- | --
ID | TC-06
Requerimiento | REQ-03
Regla de negocio | RN-02
Criterio de aceptación | -
Tipo | Borde
Objetivo | Verificar el límite superior permitido para reservas futuras.
Precondiciones | Usuario habilitado, sin préstamos activos y equipo disponible.
Datos de prueba | Fecha actual + 14 días.
Pasos | 1. Iniciar sesión. 2. Realizar solicitud. 3. Ingresar una fecha exactamente 14 días posterior a la actual.
Resultado esperado | La fecha es aceptada y la solicitud puede continuar.
Estado | Pendiente
Evidencia | Captura y reserva creada.
Issue | `PASS`

### Resultado de ejecución

<img width="941" height="463" alt="image" src="https://github.com/user-attachments/assets/3916194e-19ed-4ec4-b59e-9b7afabc71a1" />

```json
 {
        "idReserva": 2,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "07-09-26",
        "fechaEntregaEsperada": "21-09-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
```

| Campo | Detalle |
|---|---|
| Resultado obtenido |Se reserva un equipo correctamente para el usuario _Solicitante_ con fecha de devolucion 14 días posterior a la fecha de solicitud |
| Estado | `PASS` |
| Issue | - |

## TC-07: Reserva a más de 14 días
Campo | Detalle
-- | --
Requerimiento | REQ-03
Regla de negocio | RN-02
Criterio de aceptación | CA-12
Tipo | Borde / Negativo
Objetivo | Verificar que se rechacen reservas posteriores al límite permitido.
Precondiciones | Usuario habilitado y equipo disponible.
Datos de prueba | Fecha actual + 15 días.
Pasos | 1. Iniciar sesión. 2. Intentar crear solicitud para una fecha 15 días posterior.
Resultado esperado | El sistema rechaza la fecha, informa el motivo y no crea la solicitud.
Estado | `FAIL`
Evidencia | Consola y JSON sin modificaciones.
Issue | #4

### Resultado de ejecución

<img width="949" height="467" alt="image" src="https://github.com/user-attachments/assets/5fc43a9d-7ec0-4e2d-a6fe-6a759ba0a9a6" />

```json
    {
        "idReserva": 2,
        "idHerramienta": "0",
        "rutSolicitante": "678910",
        "fecha": "07-09-2026",
        "fechaEntregaEsperada": "22-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se reserva un equipo correctamente para el usuario _Solicitante_ con fecha de devolucion 15 días posterior a la fecha de solicitud |
| Estado | `FAIL` |
| Issue | #4 |

## TC-08: Dos usuarios solicitan el mismo equipo y fecha
Campo | Detalle
-- | --
Requerimiento | REQ-04
Regla de negocio | RN-06, RN-11
Criterio de aceptación | CA-04
Tipo | Combinado
Objetivo | Verificar que un equipo no pueda quedar comprometido simultáneamente para dos usuarios.
Precondiciones | Usuario S01 posee E01 reservado y Activo para una fecha determinada. Existe usuario S02.
Datos de prueba | E01 y misma fecha para S01 y S02.
Pasos | 1. Confirmar reserva Activa de S01. 2. Login como S02. 3. Consultar la misma fecha. 4. Intentar reservar E01.
Resultado esperado | E01 no debe aparecer disponible y cualquier intento de reservarlo debe ser rechazado. No debe crearse una segunda reserva.
Estado | Pendiente
Evidencia | Consola y contenido de bookings.json.
Issue | -

## TC-09: Solicitante intenta aprobar una solicitud
Campo | Detalle
-- | --
Requerimiento | REQ-05
Regla de negocio | RN-09
Criterio de aceptación | CA-05
Tipo | Negativo
Objetivo | Verificar la separación de permisos entre roles.
Precondiciones | Existe una solicitud Pendiente.
Datos de prueba | Usuario con rol Solicitante y solicitud R01.
Pasos | 1. Login como Solicitante. 2. Intentar acceder o ejecutar la operación de aprobación.
Resultado esperado | La opción no está disponible o la operación es rechazada. La solicitud continúa Pendiente.
Estado | `PASS` 
Evidencia | Consola
Issue | -

### Resultado de la ejecución

<img width="956" height="152" alt="image" src="https://github.com/user-attachments/assets/fe63e02b-7bf6-4b95-88ff-ecd47e4fdd45" />

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se inicia sesión con el usuario _Solicitante_ y no esta disponible la operación de aprobación de solicitud |
| Estado | `PASS` |
| Issue | - |

## TC-10: Rechazo de solicitud libera el equipo
Campo | Detalle
-- | --
Requerimiento | REQ-06
Regla de negocio | RN-10
Criterio de aceptación | CA-06
Tipo | Funcional
Objetivo | Comprobar que una solicitud rechazada deje de bloquear la disponibilidad del equipo.
Precondiciones | Solicitud Pendiente de S01 sobre E01 para una fecha determinada.
Datos de prueba | Solicitud R01, equipo E01, usuario S02.
Pasos | 1. Login como Encargado. 2. Rechazar R01. 3. Login como S02. 4. Consultar E01 para la misma fecha.
Resultado esperado | R01 queda Rechazada y E01 vuelve a aparecer disponible para esa fecha.
Estado | `PASS`
Evidencia | Consola
Issue | -

### Resultado de la ejecución

<img width="933" height="452" alt="image" src="https://github.com/user-attachments/assets/2e8510be-af1d-48ac-8909-c6ecaab83bc9" />

<img width="943" height="408" alt="image" src="https://github.com/user-attachments/assets/1d3526d9-3d44-434d-ba30-b9fe87b6d5e5" />

<img width="945" height="423" alt="image" src="https://github.com/user-attachments/assets/7484c639-c95d-49bb-b963-57f55dfbabe5" />


| Campo | Detalle |
|---|---|
| Resultado obtenido | Se rechaza solicitud de usuario 1 y equipo con id = 0 queda liberado |
| Estado | `PASS` |
| Issue | - |

## TC-14: Préstamo atrasado y veto
Campo | Detalle
-- | --
Requerimiento | REQ-10
Regla de negocio | RN-03
Criterio de aceptación | CA-10
Tipo | Funcional / Combinado
Objetivo | Verificar la identificación de mora y aplicación del veto.
Precondiciones | Existe un préstamo Aceptado cuya fecha límite de devolución ya venció.
Datos de prueba | Usuario S01 con préstamo atrasado.
Pasos | 1. Login como Encargado. 2. Consultar préstamos atrasados. 3. Comprobar presencia de S01. 4. Login como S01. 5. Intentar generar una nueva solicitud.
Resultado esperado | El préstamo aparece como atrasado y S01 no puede crear nuevas solicitudes durante el período de veto establecido.
Estado| `FAIL`
Evidencia | Consulta de mora, mensaje de bloqueo y JSON.
Issue | #6

### Resultado de la ejecución

```json
[
    {
        "idReserva": 0,
        "idHerramienta": 0,
        "rutSolicitante": "678910",
        "fecha": "01-09-2026",
        "fechaEntregaEsperada": "05-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 1,
        "idHerramienta": 1,
        "rutSolicitante": "678910",
        "fecha": "30-08-2026",
        "fechaEntregaEsperada": "04-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Aprobado",
        "penalizacion": 0
    }
]
```

```json
[
    {
        "idReserva": 0,
        "idHerramienta": 0,
        "rutSolicitante": "678910",
        "fecha": "01-09-2026",
        "fechaEntregaEsperada": "05-09-2026",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    },
    {
        "idReserva": 1,
        "idHerramienta": 1,
        "rutSolicitante": "678910",
        "fecha": "30-08-2026",
        "fechaEntregaEsperada": "04-09-2026",
        "fechaDevolucionReal": "07-09-2026",
        "estadoSolicitud": "Devuelto",
        "penalizacion": 0
    },
    {
        "idReserva": 2,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "10-09-26",
        "fechaEntregaEsperada": "20-09-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
]
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | El usuario puede solicitar pedidos nuevos aun cuando ha devuelto con retraso el pedido anterior |
| Estado | `FAIL` |
| Issue | #6 |

## TC-15: Flujo completo: solicitud hasta devolución
Campo | Detalle
-- | --
Requerimiento | REQ-03, REQ-05, REQ-07, REQ-08
Regla de negocio | RN-07, RN-12
Criterio de aceptación | CA-08
Tipo | Escenario completo
Objetivo | Validar el ciclo completo normal de un préstamo.
Precondiciones | Usuario Solicitante y Encargado registrados. Equipo E01 Operativo y disponible.
Datos de prueba | S01, encargado A01 y E01.
Pasos | 1. S01 inicia sesión. 2. Consulta E01. 3. Crea solicitud. 4. Verificar Pendiente. 5. A01 inicia sesión. 6. Aprueba solicitud. 7. Verificar Activa. 8. Registrar entrega. 9. Verificar enEjecución. 10. Registrar devolución. 11. Verificar Devuelta. 12. Consultar nuevamente disponibilidad de E01.
Resultado esperado | Todas las transiciones son válidas y, tras la devolución, la solicitud queda finalizada y E01 vuelve a estar disponible.
Estado | `PASS`
Evidencia | JSON y log.
Issue | -

### Resultado de ejecución

```json
   {
        "idReserva": 3,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "07-09-26",
        "fechaEntregaEsperada": "10-09-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
```

```json
   {
        "idReserva": 3,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "07-09-26",
        "fechaEntregaEsperada": "10-09-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Aprobado",
        "penalizacion": 0
    }
```

```json
   {
        "idReserva": 3,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "07-09-26",
        "fechaEntregaEsperada": "10-09-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Entregado",
        "penalizacion": 0
    }
```

```json
  {
        "idReserva": 3,
        "idHerramienta": "1",
        "rutSolicitante": "678910",
        "fecha": "07-09-26",
        "fechaEntregaEsperada": "10-09-26",
        "fechaDevolucionReal": "07-09-2026",
        "estadoSolicitud": "Devuelto",
        "penalizacion": 0
    }
```

```log
2026-09-07 01:03:47,475 - [INFO] - Inicio de sesión exitoso
2026-09-07 01:04:10,463 - [INFO] - Reserva registrada exitosamente con el id: 2
2026-09-07 01:28:49,666 - [INFO] - Reserva registrada exitosamente con el id: 3
2026-09-07 01:28:53,033 - [INFO] - Sesión finalizada por el usuario
2026-09-07 01:29:04,115 - [INFO] - Inicio de sesión exitoso
2026-09-07 01:29:49,928 - [INFO] - Reserva ID 3 actualizada a estado Aprobado
2026-09-07 01:32:25,354 - [INFO] - Reserva ID 3 actualizada a estado Entregado
2026-09-07 01:32:37,036 - [INFO] - Reserva ID 3 actualizada a estado Devuelto
```


| Campo | Detalle |
|---|---|
| Resultado obtenido | Se realiza el ciclo completo del sistema de forma correcta y con entradas válidas.  |
| Estado | `PASS` |
| Issue | - |

## TC-16: Instalación y ejecución mediante README
Campo | Detalle
-- | --
Requerimiento | -
Regla de negocio | -
Criterio de aceptación | CA-11
Tipo | Funcional
Objetivo | Verificar que una persona sin conocimiento previo del proyecto pueda instalar y ejecutar la aplicación utilizando únicamente el README.
Precondiciones | Ambiente limpio con Python instalado según los requisitos declarados.
Datos de prueba | Repositorio público del proyecto.
Pasos | 1. Clonar repositorio. 2. No solicitar instrucciones adicionales al desarrollador. 3. Seguir exclusivamente el README. 4. Instalar dependencias. 5. Ejecutar aplicación.
Resultado esperado | La aplicación inicia correctamente sin necesitar información no documentada.
Estado | `FAIL`
Evidencia | Captura de comandos ejecutados y aplicación iniciada.
Issue | -

### Resultado de ejecución
| Campo | Detalle |
|---|---|
| Resultado obtenido | No se pudo instalar la dependencia `sentry-sdk` siguiendo las instrucciones del `README.md`. |
| Estado | `FAIL` |
| Issue | #1 |

## TC-17: Manejo de entrada inválida
Campo | Detalle
-- | --
Requerimiento | -
Regla de negocio | -
Criterio de aceptación | CA-12
Tipo | Negativo
Objetivo | Verificar que una entrada inválida no provoque el cierre inesperado de la aplicación ni corrupción de datos.
Precondiciones | Aplicación iniciada correctamente.
Datos de prueba | Opción de menú ABC o 99, ID de equipo ABC, fecha 35-20-2026.
Pasos | 1. Acceder al flujo correspondiente. 2. Ingresar el dato inválido. 3. Observar respuesta. 4. Comprobar que la aplicación siga ejecutándose. 5. Revisar JSON.
Resultado esperado | El sistema muestra un mensaje comprensible, rechaza la entrada, continúa funcionando y no modifica indebidamente los archivos JSON.
Estado | `FAIL`
Evidencia | Captura de consola, JSON antes/después y log del error si corresponde.
Issue | #5

### Resultado de la ejecución 
<img width="944" height="338" alt="image" src="https://github.com/user-attachments/assets/1ec4b4d3-5c35-461a-9164-e9ffeb4b97a3" />

<img width="947" height="302" alt="image" src="https://github.com/user-attachments/assets/c9a1e253-8214-40bb-a2ab-4f836a520fc8" />

<img width="942" height="439" alt="image" src="https://github.com/user-attachments/assets/a17cc3ca-61a5-4cd5-840b-73c0d4f4a79f" />

```json
   {
        "idReserva": 6,
        "idHerramienta": "0",
        "rutSolicitante": "1111",
        "fecha": "35-20-26",
        "fechaEntregaEsperada": "45-90-26",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
```

```json
   {
        "idReserva": 7,
        "idHerramienta": "78",
        "rutSolicitante": "1111",
        "fecha": "20-02-2027",
        "fechaEntregaEsperada": "20-03-2027",
        "fechaDevolucionReal": null,
        "estadoSolicitud": "Solicitud Realizada",
        "penalizacion": 0
    }
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | El sistema permite agendar fechas incoherentes como "45-90-26" o se pueden registrar id de herramientas no existentes. no se generan errores ni logs |
| Estado | `FAIL` |
| Issue | #5 |

## TC-18: Registro de operaciones críticas en log
Campo | Detalle
-- | --
Requerimiento | -
Regla de negocio | -
Criterio de aceptación | CA-13
Tipo | Funcional
Objetivo | Verificar la trazabilidad de operaciones relevantes.
Precondiciones | Archivo de log disponible y aplicación iniciada.
Datos de prueba | Usuario S01 y una operación crítica, por ejemplo crear una solicitud.
Pasos | 1. Registrar estado inicial del log. 2. Login como S01. 3. Ejecutar una operación crítica. 4. Abrir el archivo de log.
Resultado esperado | Existe una nueva entrada que permita identificar fecha/hora, usuario y acción realizada.
Estado | `PASS`
Evidencia | Fragmento del archivo de log.
Issue |  -

### Resultado de la ejecución 

```log
2026-09-07 00:22:03,006 - [INFO] - Inicio de sesión exitoso
2026-09-07 00:22:34,920 - [INFO] - Usuario registrado exitosamente con el id: 4
2026-09-07 00:22:40,175 - [INFO] - Sesión finalizada por el usuario
```

| Campo | Detalle |
|---|---|
| Resultado obtenido | Se registran operaciones, información y errores en el archivo `app.log`  |
| Estado | `PASS` |
| Issue | - |


## TC-19: Eliminación de préstamo propio en estado "Solicitud Realizada"
Campo | Detalle
-- | --
Requerimiento | REQ-09
Regla de negocio | RN-04
Criterio de aceptación | -
Tipo | Funcional
Objetivo | Verificar que un usuario con rol Solicitante pueda eliminar su propia solicitud de préstamo mientras esta se encuentre en estado Solicitud Realizada.
Precondiciones | El usuario debe estar registrado y autenticado con rol Solicitante. Debe existir previamente un préstamo perteneciente al usuario en estado Solicitud Realizada. El préstamo no debe haber sido aprobado ni entregado.
Datos de prueba | Usuario Solicitante S01 y préstamo R01 perteneciente a S01 en estado Solicitud Realizada.
Pasos | 1. Iniciar sesión como S01. 2. Consultar los préstamos o solicitudes propias. 3. Verificar que R01 se encuentre en estado Solicitud Realizada. 4. Seleccionar R01. 5. Ejecutar la opción para eliminar el préstamo. 6. Confirmar la operación, si el sistema solicita confirmación. 7. Consultar nuevamente los préstamos del usuario. 8. Verificar la disponibilidad del equipo asociado a R01.
Resultado esperado | El sistema permite eliminar R01 debido a que pertenece al usuario autenticado y se encuentra en estado Solicitud Realizada. R01 deja de aparecer entre los préstamos activos del usuario y el equipo asociado deja de estar bloqueado por dicha solicitud, quedando nuevamente disponible si no existe otra reserva que lo impida.
Estado | `FAIL`
Evidencia | Captura del préstamo en estado Solicitud Realizada, captura de la operación de eliminación, consulta posterior de los préstamos del usuario y revisión del archivo JSON correspondiente.
Issue | #2

### Resultado de ejecución

<img width="949" height="488" alt="image" src="https://github.com/user-attachments/assets/93c46fcb-750a-4049-8ab5-82be1371db6f" />


| Campo | Detalle |
|---|---|
| Resultado obtenido | Se inicia sesión correctamente del usuario _Solicitante_, se consulta los prestamos y no se visualiza opción para eliminar el préstamo en estado "Solicitud Realizada". |
| Estado | `FAIL` |
| Issue | #2 |
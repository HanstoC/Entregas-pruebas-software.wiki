## Diagrama de Estados
```mermaid
stateDiagram-v2
    [*] --> SolicitudRealizada : Crear (Solicitante)
    SolicitudRealizada --> Aprobado : Aprobar (Encargado)
    SolicitudRealizada --> Rechazado : Rechazar (Encargado)
    SolicitudRealizada --> Cancelado : Cancelar (Solicitante/Encargado)
    
    Aprobado --> Entregado : Entregar (Encargado)
    Aprobado --> Cancelado : Cancelar (Solicitante/Encargado)
    
    Entregado --> Devuelto : Devolver (Encargado)
    Entregado --> Atraso : Vencer Plazo (Sistema Automático)
    
    Atraso --> Devuelto : Devolver con Multa (Encargado)
    
    Rechazado --> [*]
    Cancelado --> [*]
    Devuelto --> [*]
```
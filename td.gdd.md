```mermaid
flowchart TD
    A[Inicio del proceso] --> B{¿Cumple condición?}
    B -- Sí --> C[Ejecutar ruta A]
    B -- No --> D[Ejecutar ruta B]
    C --> E[Proceso secundario]
    D --> E
    E --> F([Fin])
```

```mermaid
erDiagram
    USUARIOS ||--o{ CATEGORIAS : "1-N crea"
    USUARIOS ||--o{ GASTOS : "1-N registra"
    USUARIOS ||--o{ INGRESOS : "1-N registra"
    USUARIOS ||--o{ TRANSFERENCIAS : "1-N registra"
    USUARIOS ||--o| CODIGOS_VINCULACION : "1-1 genera"
    CATEGORIAS ||--o{ GASTOS : "1-N clasifica"

    USUARIOS {
        uuid id PK
        string nombre
        string email
        string password_hash
        string google_id
        string telegram_chat_id
        timestamp creado_en
    }

    CATEGORIAS {
        uuid id PK
        uuid usuario_id FK
        string nombre
        boolean es_predefinida
    }

    GASTOS {
        uuid id PK
        uuid usuario_id FK
        uuid categoria_id FK
        decimal monto
        string cuenta
        string descripcion
        date fecha
    }

    INGRESOS {
        uuid id PK
        uuid usuario_id FK
        decimal monto
        string cuenta
        string descripcion
        date fecha
    }

    TRANSFERENCIAS {
        uuid id PK
        uuid usuario_id FK
        decimal monto
        string cuenta_origen
        string cuenta_destino
        date fecha
    }

    CODIGOS_VINCULACION {
        uuid id PK
        uuid usuario_id FK
        string codigo
        timestamp expira_en
        boolean usado
    }
```
# ERD

Relasi dan Kardinalitas Entity untuk sistem e-Wallet

```mermaid
erDiagram
    USERS }o--||USERS_WALLET : Has
    USERS }o--||USERS_HISTORIES : Has
    USERS {
        int id PK
        string name
        string address
        string phone
        date birth_date
        string password
        date create_at
        string email
        int isLogin
    }
    USERS_WALLET{
        int id_user FK
        int id_wallet FK
    }
    WALLET}o--||USERS_WALLET : Contains
    WALLET ||--o{HISTORIES: Contains
    WALLET{
        int id PK
        int total_values
        date create_at
    }
    HISTORIES {
        int id PK
        int transaction_type FK
        int value
        int id_sender
        int id_receiver
    }
    TRANSACTION_TYPES ||--||HISTORIES : Has
    TRANSACTION_TYPES {
        int id PK
        int type
        date create_at
    }
    USERS_HISTORIES ||--o{HISTORIES : Contains
    USERS_HISTORIES {
        int id_user FK
        int id_histories FK
    }
```

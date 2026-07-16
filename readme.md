# ERD

Relasi dan Kardinalitas Entity untuk sistem e-Wallet

```mermaid
erDiagram
    USERS ||--||WALLET : Has
    USERS ||--||USER_DETAILS : Has
    USERS {
        int id PK
        string password
        string email
        date created_at
        date updated_at
    }
    USER_DETAILS {
        int id PK
        string name
        string address
        string phone
        date birth_date
        string password
        string email
        int status
        date created_at
        date updated_at
    }
  
    WALLET ||--o{HISTORIES: Contains
    WALLET{
        int id PK
        int total_values
        date created_at
        date updated_at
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
        date created_at
    }
```

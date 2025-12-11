**Diagramme de sequence**
Un diagramme de séquence montre comment les objets au composants d'un système interagissent dans le temps. Il représente les messsages échangés entre les participants (acteurs ou systèmes) sous forme de flèches verticales et horizontales.
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```
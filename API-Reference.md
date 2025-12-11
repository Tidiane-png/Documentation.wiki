**DIAGRAMME DE CLASSE**
Un diagramme de classes représente les objets d'un système, leurs attributs, leurs méthodes et les relations entre eux.

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +login()
        +logout()
    }
    class Task {
        +int id
        +string title
        +boolean completed
        +complete()
    }
    User "1" --> "*" Task : owns
```
# Domain Model

This entity diagram represents the core data concepts in the Excalidraw app and editor library. It is a high-level model for drawings, users, sessions, and localization.

```mermaid
erDiagram
  USER {
    string id PK
    string name
    string locale
  }
  DRAWING {
    string id PK
    string title
    string createdAt
    string updatedAt
    string shareLink
  }
  ELEMENT {
    string id PK
    string type
    string shapeData
    string style
  }
  SESSION {
    string id PK
    string drawingId FK
    string status
  }
  LOCALE {
    string code PK
    string name
    boolean enabled
  }

  USER ||--o{ DRAWING : owns
  DRAWING ||--o{ ELEMENT : contains
  DRAWING ||--o{ SESSION : powers
  LOCALE ||--o{ USER : preferred_by
```

### Key things to notice

- Users own drawings and have a preferred locale.
- Drawings contain elements and may be used by collaboration sessions.
- Locale support is a first-class concern for the app and editor.

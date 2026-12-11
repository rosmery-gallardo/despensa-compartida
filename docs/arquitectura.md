# Arquitectura

## Prototipo actual (v0.1)

```mermaid
flowchart LR
  subgraph Movil["Móvil (PWA instalada)"]
    UI["index.html<br/>UI + lógica"]
    SW["sw.js<br/>caché sin conexión"]
    LS[("localStorage")]
  end
  GH["GitHub Pages<br/>(hosting estático)"]
  FS[("Cloud Firestore<br/>hogares/{hogar}/...")]
  AUTH["Firebase Auth<br/>(anónima)"]

  GH -- descarga la app --> SW
  SW --> UI
  UI <--> LS
  UI -- inicia sesión --> AUTH
  UI <-- "tiempo real (onSnapshot)" --> FS
```

## Modelo de datos en Firestore

```mermaid
erDiagram
  HOGAR ||--o{ MARCA : tiene
  HOGAR ||--o{ PRECIO : tiene
  HOGAR ||--o{ RECETA_PROPIA : tiene
  HOGAR ||--o{ EXTRA : tiene
  HOGAR ||--o{ COMPRA : guarda
  HOGAR ||--o{ RECETA_HECHA : guarda
  MARCA { string id "lista_producto" bool done }
  PRECIO { string id "producto" number p }
  EXTRA { string id string l "lista" string n "nombre" string q number p }
  COMPRA { string id string f "fecha" string l "lista" number total array items }
  RECETA_HECHA { string id string r "receta" string f "fecha" number c "coste" }
```

## Arquitectura objetivo (v1)

```mermaid
flowchart LR
  A["Angular<br/>Signals + NgRx · PWA"] -- "REST + JWT (Sanctum)" --> L["API Laravel 11<br/>servicios · validación"]
  A <-- "WebSockets" --> W["Laravel Reverb"]
  L --> DB[("PostgreSQL")]
  L --> Q["Colas<br/>estadísticas y alertas de precios"]
  CI["GitHub Actions<br/>lint · tests · Lighthouse"] -.-> A
  CI -.-> L
```

Las decisiones están explicadas en [`docs/adr`](adr/README.md).

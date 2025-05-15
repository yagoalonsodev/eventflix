# Eventflix

Plataforma full-stack de **gestión de eventos y venta de entradas**, desarrollada en el ciclo **DAM** (La Salle Gràcia). Incluye API REST, cliente web y aplicación Android nativa conectadas al mismo backend.

---

## Arquitectura

```mermaid
flowchart TB
    subgraph clients [Clientes]
        WEB[eventflix-web\nNext.js / React 19]
        AND[eventflix-android\nKotlin + Compose]
    end

    API[eventflix-api\nLaravel 11 REST API]

    subgraph data [Datos]
        DB[(MySQL)]
        FS[Almacenamiento\nimágenes / PDFs]
    end

    WEB -->|HTTPS / JSON| API
    AND -->|Retrofit / JSON| API
    API --> DB
    API --> FS
```

---

## Repositorios

| Repositorio | Descripción | Stack |
|-------------|-------------|-------|
| [**eventflix-api**](https://github.com/yagoalonsodev/eventflix-api) | Backend: auth, eventos, entradas, pagos, roles | Laravel 11, PHP, MySQL |
| [**eventflix-web**](https://github.com/yagoalonsodev/eventflix-web) | Cliente web: exploración, compra, panel organizador | Next.js, React 19 |
| [**eventflix-android**](https://github.com/yagoalonsodev/eventflix-android) | App móvil: mismas funcionalidades en Android | Kotlin, Jetpack Compose, Retrofit |

---

## Funcionalidades principales

- Registro y autenticación (incl. Google OAuth)
- Roles: organizador, participante, administrador
- CRUD de eventos, tipos de entrada y control de aforo
- Compra de entradas y historial
- Favoritos (eventos y organizadores)
- Generación de documentación / tickets

---

## Cómo arrancar (resumen)

1. Levanta **eventflix-api** (Laravel + MySQL) — ver README del repo API.
2. Configura la URL de la API en **eventflix-web** (`.env`) o **eventflix-android** (`Constants.kt` / Retrofit).
3. Arranca el cliente que necesites (web o Android).

---

## Autor

**Yago Alonso** — [GitHub](https://github.com/yagoalonsodev)

Proyecto académico en equipo (DAM, La Salle Gràcia). Repositorios originales de GitHub Classroom del grupo `g6richardstallman`.

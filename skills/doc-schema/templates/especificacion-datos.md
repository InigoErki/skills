# Especificación de Datos del Sistema — `[NOMBRE_APP]`

> Plantilla de Especificación de Datos del Sistema según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar tanto técnicamente como funcionalmente el sistema. Perfiles de usuario, módulos y modelo de datos. Debe ser un reflejo de la funcionalidad del sistema en un documento, explica qué hace y cómo se hace.

---

## Bertsioa aldatu duten proiektuak / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Arquitectura del sistema `[OBLIGATORIO]`

### Diagrama de arquitectura

```mermaid
graph TD
    subgraph "Frontend"
        A[UI / Cliente]
    end
    subgraph "Backend"
        B[Controladores] --> C[Servicios / Facades]
        C --> D[DAOs / Repositorios]
    end
    subgraph "Datos"
        D --> E[(Base de datos)]
        D --> F[Almacenamiento externo]
    end
    C --> G[Servicios externos]
```

*Sustituir por el diagrama real de arquitectura del sistema.*

### Descripción de capas

| Capa | Tecnología | Responsabilidad |
|------|-----------|-----------------|
| Presentación | `[Tecnología]` | `[Renderizado UI, validación de formularios, navegación]` |
| Controladores | `[Tecnología]` | `[Routing, binding de peticiones, manejo de sesión]` |
| Servicios / Facades | `[Tecnología]` | `[Lógica de negocio, orquestación, transacciones]` |
| DAO / Repositorios | `[Tecnología]` | `[Acceso a datos, consultas, persistencia]` |
| Base de datos | `[Tecnología]` | `[Almacenamiento, integridad, backups]` |

---

## 2. Modelo de clases de diseño `[OBLIGATORIO]`

### 2.1 Módulo: `[NOMBRE_MÓDULO_1]`

**Diagrama de clases:**

```mermaid
classDiagram
    class Entidad1 {
        +Long id
        +String nombre
        +Date fecha
    }
    class Entidad2 {
        +Long id
        +String descripcion
    }
    Entidad1 "1" --> "*" Entidad2
```

*Sustituir por el diagrama de clases real.*

**Descripción de entidades:**

| Entidad | Paquete / Archivo | Descripción |
|---------|-------------------|-------------|
| `[Entidad1]` | `[ruta.al.paquete.Clase]` | `[Descripción de la entidad y su propósito]` |
| `[Entidad2]` | `[ruta.al.paquete.Clase]` | `[Descripción de la entidad y su propósito]` |

### 2.2 Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir estructura para cada módulo)*

### 2.3 Catálogo de clases

| Clase | Tipo | Paquete | Descripción | Dependencias |
|-------|------|---------|-------------|-------------|
| `[NombreClase]` | `[Entity / Controller / Service / DAO / DTO / Util]` | `[paquete]` | `[Descripción]` | `[Lista de dependencias]` |

---

## 3. Funcionalidad `[OBLIGATORIO]`

### 3.1 Módulo: `[NOMBRE_MÓDULO_1]`

**Descripción:** `[Qué hace este módulo, qué funcionalidades ofrece al usuario]`

**Pantallas / Vistas:**

| Vista | Ruta / Archivo | Descripción |
|-------|---------------|-------------|
| `[NombreVista]` | `[URL o ruta JSP/HTML]` | `[Descripción de la vista]` |

**Operaciones disponibles:**

| Operación | Método | Controlador | Descripción |
|-----------|--------|-------------|-------------|
| `[Listar]` | `GET /[ruta]` | `[Controlador]` | `[Descripción]` |
| `[Crear]` | `POST /[ruta]` | `[Controlador]` | `[Descripción]` |
| `[Editar]` | `PUT /[ruta]` | `[Controlador]` | `[Descripción]` |
| `[Eliminar]` | `DELETE /[ruta]` | `[Controlador]` | `[Descripción]` |

**Diagrama de flujo:**

```mermaid
flowchart TD
    A[Listado de elementos] --> B{Crear / Editar / Eliminar?}
    B -->|Crear| C[Formulario nuevo]
    B -->|Editar| D[Formulario edición]
    B -->|Eliminar| E[Confirmación]
    C --> F[Validar]
    D --> F
    E --> G[Eliminar]
    F -->|OK| H[Guardar]
    F -->|Error| C
```

### 3.2 Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir estructura para cada módulo)*

---

## 4. Modelo de datos `[OBLIGATORIO]`

### 4.1 Diagrama de tablas

```mermaid
erDiagram
    TABLA1 {
        bigint id PK
        varchar nombre
        timestamp fecha
    }
    TABLA2 {
        bigint id PK
        bigint tabla1_id FK
        varchar descripcion
    }
    TABLA1 ||--o{ TABLA2 : tiene
```

*Sustituir por el diagrama ER real.*

### 4.2 Descripción de tablas

| Tabla | Esquema | Campos clave | Descripción |
|-------|---------|-------------|-------------|
| `[TABLA1]` | `[ESQUEMA]` | `id (PK), nombre, fecha` | `[Descripción de la tabla]` |

**Detalle de columnas para `[TABLA1]`:**

| Columna | Tipo | Nulo | PK/FK | Descripción |
|---------|------|------|-------|-------------|
| `id` | `[TIPO]` | NOT NULL | PK | `[Descripción]` |
| `nombre` | `[TIPO]` | `[NULL / NOT NULL]` | | `[Descripción]` |

*(Repetir para cada tabla)*

### 4.3 Carga inicial de datos

| Tabla | Script / Origen | Descripción |
|-------|----------------|-------------|
| `[TABLA]` | `[Ruta al script SQL]` | `[Datos maestros / catálogos / configuración inicial]` |

---

> **Checklist**: ¿Está completo el diagrama de arquitectura? ¿El modelo de clases cubre todos los módulos? ¿La descripción de funcionalidad incluye todas las operaciones? ¿El modelo de datos tiene todas las tablas y columnas clave? ¿Está documentada la carga inicial?

# Catálogo de Requisitos de Usuario — `[NOMBRE_APP]`

> Plantilla de Catálogo de Requisitos de Usuario según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Recopilar todos los requisitos funcionales y técnicos del proyecto. Debe aportar una definición y alcance del sistema, el entorno tecnológico, los actores, la arquitectura, el catálogo de requisitos y en caso de necesitarlo los casos de uso.

---

## Bertsioa aldatu duten proiektuak / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Descripción del sistema `[OBLIGATORIO]`

### 1.1 Objetivos del sistema `[OBLIGATORIO]`

*¿Qué problema resuelve esta aplicación? ¿Qué objetivos de negocio persigue?*

`[2-3 párrafos describiendo los objetivos principales del sistema.]`

### 1.2 Alcance del sistema `[OBLIGATORIO]`

*¿Qué cubre y qué NO cubre el sistema? Límites funcionales y organizativos.*

| Incluido | Excluido |
|----------|----------|
| `[Funcionalidad incluida]` | `[Funcionalidad excluida]` |
| `[Funcionalidad incluida]` | `[Funcionalidad excluida]` |

### 1.3 Entorno tecnológico del sistema `[OBLIGATORIO]`

| Capa | Tecnología | Versión |
|------|-----------|---------|
| Lenguaje | `[Java / Python / TS / ...]` | `[X.Y]` |
| Framework | `[Spring Boot / FastAPI / React / ...]` | `[X.Y]` |
| Base de datos | `[PostgreSQL / DB2 / MongoDB / ...]` | `[X.Y]` |
| ORM / Driver | `[Hibernate / JDBC / Prisma / ...]` | `[X.Y]` |
| Build / Gestor | `[Maven / Gradle / npm / ...]` | `[X.Y]` |
| Runtime | `[JVM / Node / Python / ...]` | `[X.Y]` |
| Frontend | `[React / Angular / JSP / ...]` | `[X.Y]` |
| Servidor | `[Tomcat / Nginx / Jetty / ...]` | `[X.Y]` |

### 1.4 Normas y estándares aplicables

| Norma / Estándar | Descripción | Aplica a |
|-----------------|-------------|----------|
| `[LOPD / RGPD / ENS]` | `[Descripción]` | `[Ámbito]` |
| `[ISO 27001]` | `[Descripción]` | `[Ámbito]` |

### 1.5 Actores `[OBLIGATORIO]`

| Actor | Descripción | Tipo |
|-------|-------------|------|
| `[NOMBRE]` | `[Quién es, qué hace en el sistema]` | `[Humano / Sistema externo]` |
| `[NOMBRE]` | `[Quién es, qué hace en el sistema]` | `[Humano / Sistema externo]` |

### 1.6 Catálogo de usuarios `[OBLIGATORIO]`

| Perfil / Rol | Actor(es) | Descripción |
|-------------|-----------|-------------|
| `[ROL]` | `[ACTOR]` | `[Descripción del perfil y sus responsabilidades]` |

---

## 2. Diagrama de arquitectura del sistema

```mermaid
graph TD
    A[Usuario] --> B[Frontend]
    B --> C[API / Backend]
    C --> D[Base de datos]
    C --> E[Servicio externo]
```

*Sustituir por el diagrama real de componentes del sistema.*

---

## 3. Catálogo de requisitos `[OBLIGATORIO]`

### 3.1. Catálogo detallado de requisitos

#### 3.1.1 Módulo: `[NOMBRE_MÓDULO_1]`

| ID | Tipo | Descripción | Prioridad | Estado | Dependencias |
|----|------|-------------|-----------|--------|-------------|
| `RF-1.1.01` | `[Funcional / No funcional]` | `[Descripción clara del requisito]` | `[Alta / Media / Baja]` | `[Pendiente / Implementado / En curso]` | `[IDs dependientes]` |
| `RF-1.1.02` | `[Funcional / No funcional]` | `[Descripción clara del requisito]` | `[Alta / Media / Baja]` | `[Pendiente / Implementado / En curso]` | `[IDs dependientes]` |

**Tipos de requisito:**
- `RF`: Requisito Funcional
- `RNF`: Requisito No Funcional
- `RT`: Requisito Técnico
- `RI`: Requisito de Integración
- `RS`: Requisito de Seguridad

#### 3.1.2 Módulo: `[NOMBRE_MÓDULO_N]`

| ID | Tipo | Descripción | Prioridad | Estado | Dependencias |
|----|------|-------------|-----------|--------|-------------|
| `RF-N.1.01` | `[Tipo]` | `[Descripción]` | `[Prioridad]` | `[Estado]` | `[Dependencias]` |

---

## 4. Casos de uso `[OBLIGATORIO]` *(mínimo 3)*

### 4.1 Casos de uso detallados

#### 4.1.1 Módulo: `[NOMBRE_MÓDULO_1]`

### CU-01: `[NOMBRE_CASO_USO]`

| Campo | Valor |
|-------|-------|
| **ID** | `CU-01` |
| **Actor principal** | `[ROL]` |
| **Actor secundario** | `[ROL / Sistema]` |
| **Precondición** | `[Estado inicial del sistema]` |
| **Postcondición** | `[Estado final del sistema]` |
| **Prioridad** | `[Alta / Media / Baja]` |

**Flujo principal:**
1. `[Paso 1: El actor realiza una acción]`
2. `[Paso 2: El sistema responde]`
3. `[Paso 3: ...]`

**Flujos alternativos:**
- **FA-01**: `[Condición]` → `[Acción alternativa]`
- **FA-02**: `[Condición]` → `[Acción alternativa]`

**Excepciones:**
- **EX-01**: `[Condición de error]` → `[Comportamiento del sistema]`

**Requisitos relacionados:** `[RF-X.X.XX, RF-Y.Y.YY]`

### CU-02: `[NOMBRE_CASO_USO]`

| Campo | Valor |
|-------|-------|
| **ID** | `CU-02` |
| **Actor principal** | `[ROL]` |
| **Precondición** | `[Estado inicial]` |
| **Postcondición** | `[Estado final]` |
| **Prioridad** | `[Alta / Media / Baja]` |

**Flujo principal:**
1. `[Paso 1]`
2. `[Paso 2]`

**Flujos alternativos:** *(si aplica)*

**Excepciones:**
- **EX-01**: `[Condición de error]` → `[Comportamiento]`

#### 4.1.2 Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir estructura para cada caso de uso de cada módulo)*

---

## 5. Matriz de requisitos / casos de uso

| Caso de Uso | RF-1.1.01 | RF-1.1.02 | RF-N.1.01 | ... |
|-------------|-----------|-----------|-----------|-----|
| **CU-01** | ✅ | ❌ | ✅ | |
| **CU-02** | ❌ | ✅ | ❌ | |
| **CU-0N** | ✅ | ✅ | ✅ | |

*✅ = Cubierto, ❌ = No cubierto*

---

## 6. Prototipo de interfaz `[OPCIONAL]`

*Descripción o enlaces a prototipos de la interfaz de usuario (wireframes, mockups, Figma, etc.).*

| Pantalla | Descripción | Enlace / Imagen |
|----------|-------------|-----------------|
| `[NOMBRE]` | `[Descripción de la pantalla]` | `[URL o referencia]` |

---

> **Checklist**: ¿Están definidos los objetivos y alcance? ¿Está completo el entorno tecnológico? ¿Están todos los actores identificados? ¿El catálogo de requisitos cubre todos los módulos? ¿Hay al menos 3 casos de uso? ¿La matriz de trazabilidad es consistente?

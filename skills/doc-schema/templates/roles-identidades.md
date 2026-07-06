# Documento de Roles e Identidades — `[NOMBRE_APP]`

> Plantilla de Documento de Roles e Identidades según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar de forma resumida y visual los roles e identidades de la aplicación así como las funciones a las que tiene acceso y no tiene.

---

## Bertsioa aldatu duten proiektuak / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Identificación y descripción de los roles e identidades `[OBLIGATORIO]`

### Resumen visual

```mermaid
graph TD
    A[👤 Usuario Anónimo] -->|Login| B[👤 Usuario Básico]
    B -->|Asignación de rol| C[👤 Editor]
    B -->|Asignación de rol| D[👤 Supervisor]
    B -->|Asignación de rol| E[👤 Administrador]
    C -->|Escalado| D
```

*Sustituir por el diagrama real de roles.*

### Catálogo de roles

| ID | Rol | Descripción | Tipo | Origen |
|----|-----|-------------|------|--------|
| `ROL-01` | `[NOMBRE_ROL]` | `[Descripción detallada del rol y sus responsabilidades]` | `[Sistema / Negocio / Seguridad]` | `[LDAP / BD / Configuración manual]` |
| `ROL-02` | `[NOMBRE_ROL]` | `[Descripción detallada del rol]` | `[Sistema / Negocio / Seguridad]` | `[LDAP / BD / Configuración manual]` |

### Identidades (usuarios concretos o grupos)

| Identidad / Grupo | Rol(es) asociado(s) | Descripción |
|-------------------|--------------------|-------------|
| `[GRUPO_LDAP]` | `[ROL-01]` | `[Todos los miembros del departamento X]` |
| `[GRUPO_LDAP]` | `[ROL-01, ROL-02]` | `[Responsables con permisos ampliados]` |
| `[USUARIO_ESPECIAL]` | `[ROL-03]` | `[Usuario de sistema para integración]` |

### Jerarquía de roles

```mermaid
graph TD
    ADMIN[Administrador] --> SUPERVISOR[Supervisor]
    SUPERVISOR --> EDITOR[Editor]
    EDITOR --> BASICO[Básico]
    BASICO --> ANONIMO[Anónimo]
```

*El rol superior hereda todos los permisos del rol inferior más los suyos propios.*

---

## 2. Matriz de funciones por roles `[OBLIGATORIO]`

### Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Acceso total (lectura + escritura) |
| 👁️ | Solo lectura |
| ❌ | Sin acceso |
| ⚡ | Acceso condicionado (ver notas) |

### Módulo: `[NOMBRE_MÓDULO_1]`

| Función | `[ROL-01]` | `[ROL-02]` | `[ROL-03]` | `[ROL-N]` | Notas |
|---------|-----------|-----------|-----------|-----------|-------|
| **Consultar** | 👁️ | ✅ | ✅ | 👁️ | |
| **Crear** | ❌ | ✅ | ✅ | ❌ | |
| **Editar** | ❌ | ✅ | ✅ | ❌ | Solo registros propios |
| **Eliminar** | ❌ | ❌ | ✅ | ❌ | Requiere confirmación |
| **Exportar** | 👁️ | ✅ | ✅ | ❌ | |
| **Aprobar** | ❌ | ❌ | ✅ | ❌ | Flujo de aprobación |
| **Configurar** | ❌ | ❌ | ✅ | ❌ | Parámetros del módulo |

### Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir matriz para cada módulo)*

### Funciones transversales

| Función | `[ROL-01]` | `[ROL-02]` | `[ROL-03]` | `[ROL-N]` | Notas |
|---------|-----------|-----------|-----------|-----------|-------|
| **Acceso al sistema** | ✅ | ✅ | ✅ | ✅ | |
| **Gestión de usuarios** | ❌ | ❌ | ✅ | ❌ | |
| **Auditoría / Logs** | ❌ | 👁️ | ✅ | ❌ | |
| **Configuración general** | ❌ | ❌ | ✅ | ❌ | |
| **API / Integración** | ❌ | ❌ | ⚡ | ❌ | Solo con API Key |

---

### Notas sobre permisos condicionados

| Función | Rol | Condición |
|---------|-----|-----------|
| `[API / Integración]` | `[ROL-03]` | Requiere API Key específica. Limitado a 100 req/min. Solo lectura. |

---

### Resumen de accesos por rol

| Rol | Total funciones | Acceso total | Solo lectura | Sin acceso | Condicionado |
|-----|----------------|-------------|-------------|------------|-------------|
| `[ROL-01]` | `[N]` | `[X]` | `[Y]` | `[Z]` | `[W]` |
| `[ROL-02]` | `[N]` | `[X]` | `[Y]` | `[Z]` | `[W]` |
| `[ROL-03]` | `[N]` | `[X]` | `[Y]` | `[Z]` | `[W]` |

---

> **Checklist**: ¿Están todos los roles identificados con descripciones claras? ¿Las identidades/grupos están correctamente asignadas a roles? ¿La matriz cubre todas las funciones de todos los módulos? ¿Los permisos condicionados están documentados con sus condiciones? ¿La jerarquía de roles es correcta?

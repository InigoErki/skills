# Manual de Usuario del Sistema — `[NOMBRE_APP]`

> Plantilla de Manual de Usuario del Sistema según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar la funcionalidad de la aplicación para los usuarios. Similar al documento de Especificación de Datos del Sistema pero prescindiendo del detalle técnico y orientándolo al usuario.

---

## Bertsioa aldatu duten proiektuak / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Introducción `[OBLIGATORIO]`

### 1.1 Objetivos del sistema

*¿Para qué sirve esta aplicación? Explicación en lenguaje de usuario, no técnico.*

`[2-3 párrafos describiendo qué puede hacer el usuario con esta aplicación.]`

### 1.2 Acceso y perfiles de usuario

#### Acceso al sistema

| Campo | Valor |
|-------|-------|
| **URL** | `[URL_PRODUCCION]` |
| **Navegadores soportados** | `[Chrome X+, Firefox X+, Edge X+]` |
| **Autenticación** | `[Usuario/contraseña corporativa / LDAP / SSO]` |
| **Requisitos de acceso** | `[VPN requerida / Solo red interna / Acceso público]` |

#### Perfiles de usuario

| Perfil | Descripción | Funcionalidades principales |
|--------|-------------|---------------------------|
| `[PERFIL_1]` | `[Descripción del perfil]` | `[Qué puede hacer]` |
| `[PERFIL_2]` | `[Descripción del perfil]` | `[Qué puede hacer]` |

### 1.3 Funciones y matriz de relación entre perfiles y funciones

| Función | `[PERFIL_1]` | `[PERFIL_2]` | `[PERFIL_N]` |
|---------|-------------|-------------|-------------|
| `[Consulta de X]` | ✅ | ✅ | ❌ |
| `[Creación de Y]` | ✅ | ❌ | ❌ |
| `[Edición de Z]` | ❌ | ✅ | ❌ |
| `[Administración]` | ❌ | ❌ | ✅ |

*✅ = Permitido, ❌ = No permitido*

---

## 2. Glosario `[OPCIONAL]`

| Término | Definición |
|---------|------------|
| `[TÉRMINO]` | `[Definición en lenguaje de usuario]` |

---

## 3. Módulo: `[NOMBRE_MÓDULO_1]` `[OBLIGATORIO]`

### Pantalla principal

*Descripción de la pantalla principal y sus elementos.*

| Elemento | Descripción |
|----------|-------------|
| Menú de navegación | `[Descripción]` |
| Barra de búsqueda | `[Descripción]` |
| Tabla de resultados | `[Descripción]` |
| Botones de acción | `[Descripción]` |

### Operaciones

#### 3.1 Consultar / Listar

**Paso a paso:**
1. `[Navegar a la pantalla X]`
2. `[Introducir criterios de búsqueda]`
3. `[Pulsar el botón "Buscar"]`
4. `[Revisar los resultados en la tabla]`

#### 3.2 Crear nuevo registro

**Paso a paso:**
1. `[Pulsar el botón "Nuevo" o "Crear"]`
2. `[Rellenar el formulario con los datos requeridos]`
3. `[Los campos marcados con * son obligatorios]`
4. `[Pulsar "Guardar"]`
5. `[El sistema mostrará un mensaje de confirmación]`

**Validaciones:**
- `[Campo X]: formato YYYY-MM-DD`
- `[Campo Y]: máximo N caracteres`
- `[Campo Z]: valor numérico entre M y N`

#### 3.3 Editar registro

**Paso a paso:**
1. `[Localizar el registro en la tabla/listado]`
2. `[Pulsar el icono/botón de editar (✏️)]`
3. `[Modificar los campos necesarios]`
4. `[Pulsar "Guardar cambios"]`

#### 3.4 Eliminar registro

**Paso a paso:**
1. `[Localizar el registro en la tabla/listado]`
2. `[Pulsar el icono/botón de eliminar (🗑️)]`
3. `[Confirmar la eliminación en el diálogo]`

**⚠️ Precaución:** `[La eliminación es irreversible / requiere confirmación adicional / ...]`

### Errores comunes y soluciones

| Error | Causa | Solución |
|-------|-------|----------|
| `[Mensaje de error]` | `[Causa probable]` | `[Qué debe hacer el usuario]` |

---

## 4. Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir la estructura de la sección 3 para cada módulo adicional)*

---

### Navegación general

**Menú principal:**
- `[Opción 1]` → `[Descripción breve]`
- `[Opción 2]` → `[Descripción breve]`
- `[Opción N]` → `[Descripción breve]`

**Atajos de teclado:**

| Atajo | Acción |
|-------|--------|
| `[Ctrl + N]` | `[Nuevo registro]` |
| `[Ctrl + F]` | `[Buscar]` |
| `[Esc]` | `[Cerrar modal / Cancelar]` |

---

> **Checklist**: ¿La introducción está en lenguaje de usuario? ¿Están todos los perfiles definidos? ¿La matriz de permisos es correcta? ¿Cada módulo tiene documentadas todas las operaciones? ¿Están descritos los errores comunes? ¿El glosario cubre la terminología de negocio?

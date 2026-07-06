---
name: doc-schema
description: "Genera documentación estandarizada para aplicaciones software usando plantillas predefinidas alineadas con el estándar DTIK (UAP0520). Usar cuando el usuario pida: documentar una app, crear documentación técnica/funcional/operaciones, generar ficha de proyecto, o seguir un esquema de documentación. Cubre 7 documentos: catálogo de requisitos, especificación de datos, implantación, manual de usuario, roles, arquitectura y parametrización."
argument-hint: "tipo de plantilla (requisitos/datos/implantacion/usuario/roles/arquitectura/parametrizacion/rapida/todas) y nombre de la app"
---

# Esquema de Documentación v3 — Estándar DTIK

Skill que aplica el esquema de documentación DTIK (UAP0520) a cualquier aplicación software. Genera documentación en Markdown (convertible a DOCX con la skill `docx`).

## Cuándo usar

- Documentar una app nueva o existente según el estándar DTIK
- Normalizar documentación dispersa
- Generar cualquiera de los 7 documentos del estándar
- Preparar entregables para auditoría, traspaso o puesta en producción
- Crear documentación para ApliMant

## Los 7 documentos del estándar DTIK

| # | Documento | Archivo | Obligatorio | Pregunta que responde |
|---|-----------|---------|-------------|----------------------|
| 1 | Catálogo de Requisitos de Usuario | `catalogo-requisitos.md` | ✅ Sí | ¿Qué necesita el sistema y quién lo usa? |
| 2 | Especificación de Datos del Sistema | `especificacion-datos.md` | ✅ Sí | ¿Cómo está diseñado técnicamente? |
| 3 | Manual de Implantación del Sistema | `implantacion.md` | ✅ Sí | ¿Cómo se despliega en producción? |
| 4 | Manual de Usuario del Sistema | `manual-usuario.md` | ✅ Sí | ¿Cómo se usa la aplicación? |
| 5 | Documento de Roles e Identidades | `roles-identidades.md` | ✅ Sí | ¿Quién puede hacer qué? |
| 6 | Hoja de Especificación de Arquitectura | `arquitectura.md` | ✅ Sí | ¿Cómo se organizan los componentes? |
| 7 | Hoja de Parametrización y Configuración | `parametrizacion.md` | ✅ Sí | ¿Qué se puede configurar y cómo? |

### Modo rápido (3 documentos)

Para proyectos pequeños o cuando no se requiere el estándar completo, existe el modo rápido con 3 documentos:

| # | Documento | Archivo |
|---|-----------|---------|
| R1 | Ficha Técnica | `tecnica.md` |
| R2 | Documentación Funcional | `funcional.md` |
| R3 | Operaciones | `operaciones.md` |

## Procedimiento

### Paso 1: Elegir tipo de plantilla

Preguntar al usuario qué necesita:
- `requisitos` → Catálogo de Requisitos de Usuario
- `datos` → Especificación de Datos del Sistema
- `implantacion` → Manual de Implantación
- `usuario` → Manual de Usuario
- `roles` → Documento de Roles e Identidades
- `arquitectura` → Hoja de Arquitectura
- `parametrizacion` → Hoja de Parametrización y Configuración
- `rapida` → Modo rápido (3 documentos: técnica, funcional, operaciones)
- `todas` → Los 7 documentos completos (recomendado para documentar desde cero)

### Paso 2: Recopilar información

Para cada documento, extraer del código fuente y preguntar al usuario:

| Documento | Fuentes de información |
|-----------|----------------------|
| **Requisitos** | README, issues, entrevistas con stakeholders, análisis funcional |
| **Datos** | Modelo de clases, esquema BD, DAOs, entidades JPA, ficheros SQL |
| **Implantación** | Dockerfiles, docker-compose, scripts deploy, CI/CD, web.xml, pom.xml |
| **Usuario** | Manuales existentes, capturas de pantalla, flujos de la UI |
| **Roles** | Security config, RBAC, Spring Security, anotaciones de permisos |
| **Arquitectura** | Diagramas, estructura de módulos, dependencias entre servicios |
| **Parametrización** | .properties, .env, application.yml, variables de entorno |

### Paso 3: Rellenar la plantilla

Usar la plantilla correspondiente de `templates/`:
- [Catálogo de Requisitos](./templates/catalogo-requisitos.md)
- [Especificación de Datos](./templates/especificacion-datos.md)
- [Manual de Implantación](./templates/implantacion.md)
- [Manual de Usuario](./templates/manual-usuario.md)
- [Roles e Identidades](./templates/roles-identidades.md)
- [Arquitectura](./templates/arquitectura.md)
- [Parametrización](./templates/parametrizacion.md)
- [Ficha Técnica (rápida)](./templates/tecnica.md)
- [Funcional (rápida)](./templates/funcional.md)
- [Operaciones (rápida)](./templates/operaciones.md)

### Paso 4: Exportar (opcional)

Usar la skill `docx` para convertir el Markdown a un documento Word profesional con portada, índice, encabezados y numeración de página.

## Reglas

- **Obligatoriedad**: los campos marcados con `[OBLIGATORIO]` deben rellenarse siempre. Si no aplica, indicar "N/A" con justificación.
- **Formato**: Markdown con tablas, listas, bloques de código y diagramas Mermaid cuando aplique.
- **Extensibilidad**: se pueden añadir secciones extra si la app lo requiere (ej: seguridad, rendimiento, cumplimiento normativo).
- **Idioma**: castellano por defecto; euskera si el usuario lo pide.
- **Trazabilidad**: cada documento debe incluir la tabla de versiones (Bertsioa aldatu duten proiektuak).
- **Cada documento es autocontenido**: incluye su propio índice (TOC) generado automáticamente.

## Checklist de aceptación

Una app está «documentada» según el estándar DTIK si:
- [ ] Tiene Catálogo de Requisitos con objetivos, alcance, actores y matriz requisitos/CU
- [ ] Tiene Especificación de Datos con modelo de clases, funcionalidad y modelo de datos
- [ ] Tiene Manual de Implantación con arquitectura SW y requisitos de despliegue
- [ ] Tiene Manual de Usuario con introducción, glosario y descripción de módulos
- [ ] Tiene Documento de Roles con identificación de roles y matriz de funciones
- [ ] Tiene Hoja de Arquitectura con capas, servidores y servicios transversales
- [ ] Tiene Hoja de Parametrización con parámetros, efectos y configuraciones
- [ ] Todos los documentos siguen el formato de las plantillas
- [ ] Cada documento incluye su tabla de versiones
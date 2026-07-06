---
description: "Al editar archivos de código que coincidan con los patrones del hook doc-sync, el agente DEBE revisar el hook y sugerir actualizar la documentación incrementalmente."
alwaysApply: true
enabled: true
---

# Doc-Sync Agent Instruction

## Regla obligatoria

Después de CADA uso de `replace_string_in_file`, `insert_edit_into_file`, o `create_file` que modifique un archivo cuyo path coincida con alguno de estos patrones:

- `**/controller/**/*.java`
- `**/controller/impl/**/*.java`
- `**/webapp/WEB-INF/jsp/**/*.jsp`
- `**/webapp/WEB-INF/*.xml`
- `**/webapp/WEB-INF/tiles-def.xml`
- `**/core/dao/**/*.java`
- `**/core/dao/jdbc/**/*.java`
- `**/core/facade/**/*.java`
- `**/core/facade/impl/**/*.java`
- `**/resources/META-INF/*.xml`
- `**/resources/META-INF/*DAOQueries.xml`
- `**/resources/log4j2.xml`
- `**/pom.xml`
- `**/src/main/resources/**/*.properties`
- `**/src/main/resources/**/*.xml`

El agente DEBE:

1. **Leer** `.github/hooks/doc-sync.json` para obtener el `docMapping` y `promptTemplate`.
2. **Determinar** qué documentos están afectados según el tipo de archivo modificado.
3. **Mostrar** un resumen al usuario con:
   - El archivo modificado
   - Los documentos y secciones afectadas
   - La pregunta: "¿Quieres que actualice incrementalmente la documentación?"
4. **Si el usuario dice sí**: editar SOLO la sección afectada del `.md` con `replace_string_in_file`, y luego regenerar el `.docx` con la skill `docx`.

## Mapeo rápido (sin necesidad de leer el JSON cada vez)

| Tipo de archivo | Documentos afectados |
|----------------|---------------------|
| Controlador (`*Controller*.java`) | `manual-usuario.md` + `especificacion-datos.md` |
| JSP | `manual-usuario.md` |
| `web.xml`, `tiles-def.xml` | `implantacion.md` + `arquitectura.md` |
| DAO / Facade | `especificacion-datos.md` |
| `*DAOQueries.xml` | `especificacion-datos.md` |
| `springFacades.xml`, `META-INF/*` | `arquitectura.md` + `implantacion.md` |
| `pom.xml` | `implantacion.md` + `arquitectura.md` |
| `log4j2.xml` | `implantacion.md` + `parametrizacion.md` |
| `*.properties` | `parametrizacion.md` |

# Hoja de Parametrización y Configuración — `[NOMBRE_APP]`

> Plantilla de Hoja de Parametrización y Configuración según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar de forma resumida y visual las diferentes opciones de parametrización y configuración de la aplicación y sus módulos para una identificación rápida de las opciones.

---

## Bertsioa aldatu duten proyectos / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Parámetros y efectos `[OBLIGATORIO]`

### Parámetros de aplicación

| Parámetro | Archivo / Fuente | Valor por defecto | Descripción | Efecto del cambio |
|-----------|-----------------|-------------------|-------------|-------------------|
| `[NOMBRE_PARAM]` | `[application.properties / .env / BD]` | `[VALOR]` | `[Descripción del parámetro]` | `[Qué ocurre si se modifica]` |

### Parámetros de base de datos

| Parámetro | Fuente | Valor por defecto | Descripción |
|-----------|--------|-------------------|-------------|
| `[spring.datasource.url]` | `[application.properties]` | `[jdbc:db2://...]` | `[URL de conexión JDBC]` |
| `[spring.datasource.username]` | `[application.properties / Vault]` | `[USUARIO]` | `[Usuario de conexión a BD]` |
| `[spring.datasource.password]` | `[Vault / Secreto]` | `[***]` | `[Contraseña de conexión a BD]` |
| `[spring.datasource.max-active]` | `[application.properties]` | `[20]` | `[Número máximo de conexiones en el pool]` |
| `[spring.datasource.max-idle]` | `[application.properties]` | `[10]` | `[Número máximo de conexiones inactivas]` |

### Parámetros de seguridad

| Parámetro | Fuente | Valor por defecto | Descripción |
|-----------|--------|-------------------|-------------|
| `[app.auth.type]` | `[Configuración]` | `[LDAP / SSO / Basic]` | `[Tipo de autenticación]` |
| `[app.session.timeout]` | `[web.xml]` | `[30]` (minutos) | `[Timeout de sesión]` |
| `[app.csrf.enabled]` | `[Configuración]` | `[true]` | `[Protección CSRF habilitada]` |
| `[app.cors.allowed-origins]` | `[Configuración]` | `[*]` | `[Orígenes CORS permitidos]` |
| `[app.audit.enabled]` | `[Configuración]` | `[true]` | `[Auditoría de accesos habilitada]` |

### Parámetros de integración

| Parámetro | Fuente | Valor por defecto | Descripción |
|-----------|--------|-------------------|-------------|
| `[app.integration.X.url]` | `[Configuración]` | `[https://...]` | `[URL del servicio externo X]` |
| `[app.integration.X.timeout]` | `[Configuración]` | `[5000]` (ms) | `[Timeout de conexión al servicio X]` |
| `[app.integration.X.retry]` | `[Configuración]` | `[3]` | `[Número de reintentos]` |
| `[app.integration.X.api-key]` | `[Vault / Secreto]` | `[***]` | `[API Key para el servicio X]` |

### Parámetros de logging

| Parámetro | Fuente | Valor por defecto | Descripción |
|-----------|--------|-------------------|-------------|
| `[app.log.level]` | `[log4j2.xml / logback.xml]` | `[INFO]` | `[Nivel de log de la aplicación]` |
| `[app.log.folder]` | `[log4j2.xml / variable entorno]` | `[/var/log/app]` | `[Directorio de logs]` |
| `[app.log.retention]` | `[log4j2.xml]` | `[30]` (días) | `[Retención de logs]` |

### Parámetros de negocio

| Parámetro | Fuente | Valor por defecto | Descripción | Efecto del cambio |
|-----------|--------|-------------------|-------------|-------------------|
| `[app.business.max-items-per-page]` | `[Configuración / BD]` | `[25]` | `[Número máximo de elementos por página en listados]` | `[Afecta al rendimiento de las consultas]` |
| `[app.business.upload-max-size]` | `[Configuración]` | `[10MB]` | `[Tamaño máximo de fichero subido]` | `[Limita el tamaño de adjuntos]` |
| `[app.business.notification.enabled]` | `[BD / Configuración]` | `[true]` | `[Notificaciones por correo habilitadas]` | `[Activa/desactiva todos los correos]` |

---

## 2. Configuraciones posibles `[OBLIGATORIO]`

### Configuración por entorno

| Parámetro | Desarrollo | Preproducción | Producción | Notas |
|-----------|-----------|---------------|------------|-------|
| `[app.url]` | `[http://localhost:8080]` | `[https://pre.app.eus]` | `[https://app.eus]` | |
| `[app.db.url]` | `[jdbc:db2://dev:50000/DB]` | `[jdbc:db2://pre:50000/DB]` | `[jdbc:db2://pro:50000/DB]` | |
| `[app.log.level]` | `[DEBUG]` | `[INFO]` | `[WARN]` | Menos verboso en PRO |
| `[app.cache.ttl]` | `[60]` (seg) | `[300]` (seg) | `[3600]` (seg) | Mayor caché en PRO |
| `[app.email.enabled]` | `[false]` | `[true]` | `[true]` | No enviar correos en DEV |
| `[app.scheduler.enabled]` | `[false]` | `[true]` | `[true]` | No ejecutar batchs en DEV |

### Archivos de configuración

| Archivo | Ruta | Entorno | Descripción |
|---------|------|---------|-------------|
| `[application.properties]` | `[WEB-INF/classes/]` | Todos | `[Configuración principal de Spring]` |
| `[application-dev.properties]` | `[WEB-INF/classes/]` | Desarrollo | `[Sobrescritura para desarrollo]` |
| `[application-pro.properties]` | `[WEB-INF/classes/]` | Producción | `[Sobrescritura para producción]` |
| `[web.xml]` | `[WEB-INF/]` | Todos | `[Descriptor de despliegue Servlet]` |
| `[log4j2.xml]` | `[WEB-INF/classes/]` | Todos | `[Configuración de logging]` |
| `[springFacades.xml]` | `[META-INF/]` | Todos | `[Configuración Spring de Facades]` |
| `[private.xml]` | `[META-INF/]` | Todos | `[Configuración privada del módulo]` |
| `[.env]` | `[Raíz del proyecto]` | Desarrollo | `[Variables de entorno locales]` |

### Configuraciones de módulo

#### Módulo: `[NOMBRE_MÓDULO_1]`

| Configuración | Opciones disponibles | Valor actual | Descripción |
|--------------|---------------------|-------------|-------------|
| `[modulo1.modo]` | `[normal / avanzado / simplificado]` | `[normal]` | `[Modo de funcionamiento del módulo]` |
| `[modulo1.wizard.pasos]` | `[3 / 4 / 5 / 6]` | `[6]` | `[Número de pasos del wizard]` |
| `[modulo1.adjuntos.habilitado]` | `[true / false]` | `[true]` | `[Permitir adjuntar ficheros]` |

#### Módulo: `[NOMBRE_MÓDULO_N]`

*(Repetir para cada módulo configurable)*

### Configuraciones de funcionalidad (feature flags)

| Feature Flag | Descripción | Activado | Entornos | Fecha activación |
|-------------|-------------|----------|----------|-----------------|
| `[FEATURE_NUEVA]` | `[Descripción de la funcionalidad]` | `[Sí / No]` | `[DEV / PRE / PRO]` | `[FECHA]` |
| `[FEATURE_BETA]` | `[Descripción de la funcionalidad]` | `[No]` | `[DEV]` | `[FECHA]` |

### Procedimiento de cambio de configuración

```bash
# 1. Identificar el archivo de configuración a modificar
# 2. Hacer backup del archivo actual
cp [ARCHIVO] [ARCHIVO].bak.$(date +%Y%m%d)

# 3. Editar el archivo con los nuevos valores
vi [ARCHIVO]

# 4. Validar la sintaxis (si aplica)
[COMANDO_VALIDACION]

# 5. Reiniciar la aplicación para aplicar cambios
[COMANDO_REINICIO]

# 6. Verificar que la aplicación funciona correctamente
curl -f http://localhost:[PUERTO]/[CONTEXTO]/health
```

---

> **Checklist**: ¿Están todos los parámetros documentados con su efecto? ¿Los valores por entorno son correctos? ¿Los parámetros de seguridad están identificados? ¿Los feature flags están al día? ¿Las configuraciones de cada módulo están completas? ¿El procedimiento de cambio está documentado?

# Manual de Implantación del Sistema — `[NOMBRE_APP]`

> Plantilla de Manual de Implantación del Sistema según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar la arquitectura del sistema y especificar los requisitos de implantación. Enumera las herramientas o sistemas horizontales que utilice o las relaciones con otros sistemas.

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

*Resumen ejecutivo del sistema: qué hace, para quién, contexto organizativo.*

`[1-2 párrafos describiendo el sistema en su contexto de producción.]`

---

## 2. Información sobre el sistema `[OBLIGATORIO]`

### 2.1 Arquitectura SW

#### Diagrama de despliegue

```mermaid
graph TD
    subgraph "Servidor Web"
        A[Apache / Nginx :80/443]
    end
    subgraph "Servidor de Aplicaciones"
        B[Tomcat / WebSphere :8080]
        B --> C[WAR / EAR]
    end
    subgraph "Servidor de Base de Datos"
        D[(DB2 / PostgreSQL :5432)]
    end
    subgraph "Servicios Externos"
        E[API REST]
        F[LDAP / Active Directory]
    end
    A --> B
    C --> D
    C --> E
    C --> F
```

*Sustituir por el diagrama de despliegue real.*

#### Componentes software

| Componente | Tipo | Versión | Puerto | Descripción |
|------------|------|---------|--------|-------------|
| `[NOMBRE]` | `[WAR / JAR / Servicio]` | `[X.Y]` | `[PUERTO]` | `[Descripción]` |

### 2.2 Relación con otras aplicaciones

| Aplicación / Sistema | Tipo de integración | Protocolo | Datos intercambiados |
|---------------------|--------------------|-----------|---------------------|
| `[NOMBRE]` | `[API / SOAP / Fichero / Cola]` | `[HTTP / JMS / SFTP]` | `[Descripción]` |

### 2.3 Otras relaciones

| Relación | Descripción | Dependencia |
|----------|-------------|-------------|
| `[Infraestructura compartida]` | `[Descripción]` | `[Crítica / No crítica]` |
| `[Servicio transversal]` | `[Descripción]` | `[Crítica / No crítica]` |

### 2.4 Capacidad

| Métrica | Valor estimado | Observaciones |
|---------|---------------|---------------|
| Usuarios concurrentes | `[N]` | `[Notas]` |
| Transacciones / segundo | `[N]` | `[Notas]` |
| Volumen de datos (crecimiento anual) | `[XX GB]` | `[Notas]` |
| Tiempo de respuesta esperado | `[X ms]` | `[Notas]` |

### 2.5 Seguridad

| Aspecto | Medida |
|---------|--------|
| Autenticación | `[LDAP / SSO / JWT / OAuth2 / Basic Auth]` |
| Autorización | `[RBAC / ABAC / ACL]` |
| Cifrado en tránsito | `[TLS 1.2 / 1.3]` |
| Cifrado en reposo | `[AES-256 / Transparente BD]` |
| Auditoría | `[Logs de acceso / LOPD / Trazabilidad]` |
| Protección de datos | `[LOPD / RGPD / ENS]` |

### 2.6 Otras Características

| Característica | Descripción |
|---------------|-------------|
| Alta disponibilidad | `[Activo-Pasivo / Clúster / Balanceador]` |
| Tolerancia a fallos | `[Descripción]` |
| Escalabilidad | `[Horizontal / Vertical]` |
| Backup / Recovery | `[Estrategia, RPO, RTO]` |
| Monitorización | `[Herramientas, dashboards]` |

---

## 3. Requisitos de Implantación `[OBLIGATORIO]`

### 3.1 Datos Generales

| Campo | Valor |
|-------|-------|
| **Nombre de la aplicación** | `[NOMBRE_APP]` |
| **Código / Siglas** | `[CODIGO]` |
| **Área responsable** | `[ÁREA]` |
| **Responsable funcional** | `[NOMBRE / EMAIL]` |
| **Responsable técnico** | `[NOMBRE / EMAIL]` |
| **Criticidad** | `[Alta / Media / Baja]` |
| **Horario de servicio** | `[24x7 / L-V 8:00-18:00 / ...]` |
| **Ventana de mantenimiento** | `[Domingos 02:00-06:00 / ...]` |

### 3.2 Datos Aplicación

#### Requisitos de servidor

| Recurso | Desarrollo | Preproducción | Producción |
|---------|-----------|---------------|------------|
| CPU | `[X cores]` | `[X cores]` | `[X cores]` |
| RAM | `[X GB]` | `[X GB]` | `[X GB]` |
| Disco | `[X GB]` | `[X GB]` | `[X GB]` |
| SO | `[Linux / Windows]` | `[Linux / Windows]` | `[Linux / Windows]` |

#### Requisitos de base de datos

| Campo | Valor |
|-------|-------|
| Motor BD | `[DB2 / PostgreSQL / Oracle / ...]` |
| Versión | `[X.Y]` |
| Esquema(s) | `[NOMBRE_ESQUEMA]` |
| Tablespace | `[NOMBRE_TABLESPACE]` |
| Usuario aplicativo | `[USUARIO_BD]` |

#### Requisitos de red

| Origen | Destino | Puerto | Protocolo | Propósito |
|--------|---------|--------|-----------|-----------|
| `[Servidor APP]` | `[Servidor BD]` | `[5432]` | `[TCP]` | `[Conexión JDBC]` |
| `[Balanceador]` | `[Servidor APP]` | `[8080]` | `[HTTP]` | `[Tráfico web]` |

### 3.3 Instrucciones de despliegue

#### Prerrequisitos

```bash
# Software necesario en el servidor destino
[LISTA_DE_SOFTWARE_NECESARIO]
```

#### Procedimiento de despliegue

```bash
# 1. Detener la versión anterior (si aplica)
[COMANDO_STOP]

# 2. Backup de la versión actual
[COMANDO_BACKUP]

# 3. Desplegar el nuevo artefacto
[COMANDO_DESPLIEGUE]

# 4. Configurar parámetros específicos del entorno
[COMANDO_CONFIGURACION]

# 5. Ejecutar scripts de migración de BD (si aplica)
[COMANDO_MIGRACION]

# 6. Arrancar la aplicación
[COMANDO_START]

# 7. Verificar health check
curl -f http://localhost:[PUERTO]/[CONTEXTO]/health
```

#### Rollback

```bash
# En caso de fallo, restaurar la versión anterior
[COMANDO_STOP]
[COMANDO_RESTORE_BACKUP]
[COMANDO_START]
```

#### Configuración de logs

| Archivo | Ruta | Rotación | Nivel |
|---------|------|----------|-------|
| `[log4j2.xml / logback.xml]` | `[RUTA]` | `[Diaria / Tamaño]` | `[INFO / DEBUG / WARN]` |

#### Variables de entorno / Propiedades

| Variable / Propiedad | Entorno | Valor | Descripción |
|---------------------|---------|-------|-------------|
| `[NOMBRE]` | `[DEV / PRE / PRO]` | `[VALOR]` | `[Descripción]` |

---

> **Checklist**: ¿Está completo el diagrama de despliegue? ¿Están documentadas todas las integraciones? ¿Los requisitos de servidor son realistas? ¿El procedimiento de despliegue se ha probado? ¿Está documentado el rollback?

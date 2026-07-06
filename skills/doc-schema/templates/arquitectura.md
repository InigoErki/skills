# Hoja de Especificación de la Arquitectura del Sistema — `[NOMBRE_APP]`

> Plantilla de Hoja de Especificación de la Arquitectura del Sistema según estándar DTIK (UAP0520). Rellena todos los campos marcados con `[OBLIGATORIO]`.

**Objetivo:** Detallar de forma resumida y visual la arquitectura de la aplicación para una puesta en producción eficiente de la aplicación tras las modificaciones.

---

## Bertsioa aldatu duten proiektuak / Proyectos que han generado cambios en las versiones

| Versión | Proyecto | Fecha | Descripción del cambio |
|---------|----------|-------|----------------------|
| `[X.Y]` | `[NOMBRE_PROYECTO]` | `[FECHA]` | `[Descripción]` |

---

## Índice

<!-- TOC generado automáticamente -->

---

## 1. Capas `[OBLIGATORIO]`

### Diagrama de capas

```mermaid
graph TD
    subgraph "Capa de Presentación"
        UI[Interfaz de Usuario]
    end
    subgraph "Capa de Aplicación"
        CTRL[Controladores]
        SVC[Servicios / Facades]
    end
    subgraph "Capa de Dominio"
        ENT[Entidades]
        REPO[Repositorios / DAOs]
    end
    subgraph "Capa de Infraestructura"
        DB[(Base de Datos)]
        FS[Almacenamiento]
        EXT[Servicios Externos]
    end
    UI --> CTRL
    CTRL --> SVC
    SVC --> ENT
    SVC --> REPO
    REPO --> DB
    REPO --> FS
    SVC --> EXT
```

*Sustituir por el diagrama real de capas de la arquitectura.*

### Descripción de cada capa

| Capa | Propósito | Tecnología | Artefacto |
|------|-----------|-----------|-----------|
| **Presentación** | `[Renderizado de UI, interacción con el usuario, validación de formularios]` | `[Tecnología]` | `[WAR / JAR / Bundle]` |
| **Aplicación** | `[Orquestación de casos de uso, control de transacciones, seguridad]` | `[Tecnología]` | `[WAR / JAR / Bundle]` |
| **Dominio** | `[Lógica de negocio, entidades, reglas de validación]` | `[Tecnología]` | `[JAR / Paquete]` |
| **Infraestructura** | `[Persistencia, comunicaciones externas, sistema de ficheros]` | `[Tecnología]` | `[JAR / Paquete]` |

### Comunicación entre capas

| Origen | Destino | Protocolo | Tipo |
|--------|---------|-----------|------|
| `[Presentación]` | `[Aplicación]` | `[HTTP / REST]` | `[Síncrono]` |
| `[Aplicación]` | `[Dominio]` | `[Llamada directa / RMI]` | `[Síncrono]` |
| `[Aplicación]` | `[Infraestructura]` | `[JDBC / HTTP / SOAP]` | `[Síncrono / Asíncrono]` |

### Dependencias entre módulos

```mermaid
graph TD
    A[Módulo Web] --> B[Módulo Core]
    B --> C[Módulo Datos]
    B --> D[Módulo Integración]
    C --> E[BD]
    D --> F[API Externa]
```

*Sustituir por el grafo real de dependencias entre módulos/artefactos.*

---

## 2. Servidores, interrelaciones e interoperabilidad `[OBLIGATORIO]`

### Diagrama de infraestructura

```mermaid
graph TD
    subgraph "DMZ"
        LB[Balanceador :443]
    end
    subgraph "Capa Web"
        WEB1[Servidor Web 1 :80/443]
        WEB2[Servidor Web 2 :80/443]
    end
    subgraph "Capa Aplicación"
        APP1[Servidor APP 1 :8080]
        APP2[Servidor APP 2 :8080]
    end
    subgraph "Capa Datos"
        DB_PRIM[(BD Primaria :5432)]
        DB_SEC[(BD Secundaria :5432)]
    end
    LB --> WEB1
    LB --> WEB2
    WEB1 --> APP1
    WEB2 --> APP2
    APP1 --> DB_PRIM
    APP2 --> DB_PRIM
    DB_PRIM -.->|Replicación| DB_SEC
```

*Sustituir por el diagrama de infraestructura real.*

### Inventario de servidores

| Servidor | Entorno | IP / Hostname | SO | CPU | RAM | Disco |
|----------|---------|--------------|----|-----|-----|-------|
| `[NOMBRE]` | `[DEV / PRE / PRO]` | `[IP]` | `[SO]` | `[X]` | `[X GB]` | `[X GB]` |

### Servicios desplegados por servidor

| Servidor | Servicio | Puerto | Versión | Configuración |
|----------|----------|--------|---------|--------------|
| `[NOMBRE]` | `[Apache / Tomcat / App Java]` | `[PUERTO]` | `[X.Y]` | `[Ruta config]` |

### Interoperabilidad

| Componente A | Componente B | Protocolo | Formato | Frecuencia |
|-------------|-------------|-----------|---------|------------|
| `[APP]` | `[BD]` | `[JDBC / TCP]` | `[Binario]` | `[Continua]` |
| `[APP]` | `[API Externa]` | `[HTTPS / REST]` | `[JSON / XML]` | `[Bajo demanda]` |
| `[APP]` | `[LDAP]` | `[LDAPS]` | `[Binario]` | `[Login + periódica]` |

---

## 3. Servicios y conexiones con otras aplicaciones transversales `[OBLIGATORIO]`

### Servicios transversales corporativos

| Servicio | Propósito | Dependencia | Impacto si no disponible |
|----------|-----------|-------------|------------------------|
| `[LDAP / Active Directory]` | `[Autenticación centralizada]` | `[Crítica]` | `[No se puede iniciar sesión]` |
| `[Correo / SMTP]` | `[Envío de notificaciones]` | `[Media]` | `[No se envían correos]` |
| `[Gestor documental]` | `[Almacenamiento de documentos]` | `[Media]` | `[No se pueden adjuntar ficheros]` |
| `[Firma electrónica]` | `[Firma de documentos]` | `[Baja]` | `[No se pueden firmar documentos]` |

### Aplicaciones con las que se integra

| Aplicación | Tipo de integración | Dirección | Datos | Protocolo |
|------------|--------------------|-----------|-------|-----------|
| `[NOMBRE]` | `[API / SOAP / Fichero / Cola]` | `[Entrada / Salida / Bidireccional]` | `[Descripción]` | `[Protocolo]` |

### Diagrama de integraciones

```mermaid
graph LR
    A[Sistema Principal] -->|REST| B[Sistema Externo 1]
    A -->|SOAP| C[Sistema Externo 2]
    D[LDAP] -->|LDAPS| A
    A -->|SMTP| E[Servidor de Correo]
```

*Sustituir por el diagrama real de integraciones.*

### Requisitos de conectividad (firewall)

| Origen | Destino | Puerto | Protocolo | Justificación |
|--------|---------|--------|-----------|---------------|
| `[Servidor APP]` | `[Servidor BD]` | `[5432]` | `[TCP]` | `[Conexión JDBC a base de datos]` |
| `[Servidor APP]` | `[API Externa]` | `[443]` | `[TCP]` | `[Consumo de API REST externa]` |
| `[Balanceador]` | `[Servidor APP]` | `[8080]` | `[TCP]` | `[Tráfico web]` |

---

> **Checklist**: ¿El diagrama de capas refleja la arquitectura real? ¿Están todos los servidores inventariados? ¿Las dependencias entre módulos están claras? ¿Los servicios transversales están identificados con su impacto? ¿Los requisitos de firewall están completos?

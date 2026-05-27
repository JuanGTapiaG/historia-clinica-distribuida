# 🏥 ClinixFlow — Historia Clínica Distribuida

> **Sistema distribuido de gestión de historia clínica electrónica**, construido sobre una arquitectura de microservicios con mensajería asíncrona, base de datos fragmentada horizontalmente y estándar FHIR R4.

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Arquitectura](#-arquitectura)
- [Stack Tecnológico](#-stack-tecnológico)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Servicios y Puertos](#-servicios-y-puertos)
- [Base de Datos Distribuida](#-base-de-datos-distribuida)
- [Integración FHIR R4](#-integración-fhir-r4)
- [Monitoreo](#-monitoreo)
- [Despliegue Rápido](#-despliegue-rápido)
- [Variables de Entorno](#-variables-de-entorno)
- [API Reference](#-api-reference)
- [Tolerancia a Fallos](#-tolerancia-a-fallos)
- [Comandos Make](#-comandos-make)

---

## 🌐 Descripción General

**ClinixFlow** es un sistema de Historia Clínica Electrónica (HCE) de arquitectura distribuida diseñado para entornos hospitalarios multi-sede. Sus características principales son:

- 📡 **Microservicios desacoplados** — Gateway, Patient, Clinical y Sync Service.
- 🗄️ **Fragmentación horizontal (sharding)** — 3 nodos PostgreSQL con enrutamiento por `documento_id`.
- 🐇 **Mensajería asíncrona** — RabbitMQ con patrón Outbox + idempotencia.
- 🏥 **Estándar FHIR R4** — Integración completa con HAPI FHIR Server.
- 📊 **Observabilidad** — Prometheus + Grafana con dashboards en tiempo real.
- 🔐 **Autenticación JWT** — Middleware en el API Gateway.

---

## 🏗️ Arquitectura

```
                        ┌─────────────────────────────────────────────────┐
                        │              Navegador / Cliente                 │
                        └───────────────────┬─────────────────────────────┘
                                            │ HTTP :8001
                        ┌───────────────────▼─────────────────────────────┐
                        │           API Gateway (FastAPI)                  │
                        │   • JWT Auth Middleware                          │
                        │   • Proxy a microservicios                      │
                        │   • Prometheus /metrics                          │
                        └──────┬───────────────────┬───────────────────────┘
                               │                   │
              ┌────────────────▼───┐    ┌──────────▼──────────────┐
              │  Patient Service   │    │   Clinical Service       │
              │  (FastAPI :8002)   │    │   (FastAPI :8003)        │
              │  • CRUD Pacientes  │    │   • Atenciones           │
              │  • FHIR Patient    │    │   • Diagnósticos         │
              └──────────┬─────────┘    │   • Tecnologías salud    │
                         │              └────────────┬──────────────┘
                         │  RabbitMQ                 │
              ┌──────────▼───────────────────────────▼──────────────┐
              │              Sync Service (FastAPI :8004)             │
              │   • Consumers: patient / clinical / sync             │
              │   • Outbox Poller (idempotencia)                     │
              │   • Sincronización entre nodos                       │
              └──────────────────────────────────────────────────────┘

              ┌──────────────────────────────────────────────────────┐
              │             HAPI FHIR Server (:8080)                 │
              │   • Estándar HL7 FHIR R4                             │
              │   • Recursos: Patient, Encounter, Observation…       │
              └──────────────────────────────────────────────────────┘

              ┌──────────┐   ┌──────────┐   ┌──────────┐
              │ pg_nodo1 │   │ pg_nodo2 │   │ pg_nodo3 │
              │  :5433   │   │  :5434   │   │  :5435   │
              │  doc_id  │   │  doc_id  │   │  doc_id  │
              │  < 4B    │   │ 4B – 7B  │   │  ≥ 7B    │
              └──────────┘   └──────────┘   └──────────┘
```

### Patrón de Fragmentación (Sharding)

Los datos se distribuyen entre los 3 nodos **por rango de `documento_id`**:

| Nodo | Rango documento_id | Puerto |
|------|-------------------|--------|
| `pg_nodo1` | `< 4,000,000,000` | 5433 |
| `pg_nodo2` | `4,000,000,000 – 6,999,999,999` | 5434 |
| `pg_nodo3` | `≥ 7,000,000,000` | 5435 |

El middleware de enrutamiento en `middleware.py` selecciona el nodo correcto de forma automática en cada operación de lectura/escritura.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| **API Gateway** | FastAPI 0.109 + JWT + Prometheus Instrumentator |
| **Microservicios** | FastAPI (Patient, Clinical, Sync) |
| **Base de datos** | PostgreSQL 15 × 3 nodos (sharding horizontal) |
| **Mensajería** | RabbitMQ 3 (exchanges, consumers, outbox) |
| **FHIR** | HAPI FHIR Server (hapiproject/hapi:latest) — HL7 R4 |
| **Monitoreo** | Prometheus + Grafana + Postgres Exporter × 3 |
| **Frontend** | HTML/CSS/JS (dark mode, NexoClínico theme) |
| **Contenedores** | Docker Compose v3 |
| **Lenguaje** | Python 3.11+ |

---

## 📁 Estructura del Proyecto

```
historia-clinica-distribuida/
├── app.py                          # App principal FastAPI (standalone / desarrollo)
├── middleware.py                   # Middleware de sharding y multi-nodo
├── docker-compose.yml              # Orquestación completa
├── Makefile                        # Comandos de operación
├── Dockerfile                      # Imagen del app standalone
│
├── backend/                        # Módulo FHIR backend
│   └── fhir_app/
│       ├── models/                 # Modelos de datos Pydantic
│       ├── services/               # FHIRService (HTTP a HAPI FHIR)
│       └── transformers/           # Transformación datos → recursos FHIR
│
├── services/                       # Microservicios independientes
│   ├── gateway_service/            # API Gateway (JWT, proxy, métricas)
│   ├── patient_service/            # Gestión de pacientes + FHIR
│   ├── clinical_service/           # Atenciones, diagnósticos, egresos
│   └── sync_service/               # Bus de eventos RabbitMQ + Outbox
│
├── database/
│   ├── nodo1.sql                   # Esquema nodo 1
│   ├── nodo2.sql                   # Esquema nodo 2
│   ├── nodo3.sql                   # Esquema nodo 3
│   ├── init-pg_nodo1.sh            # Init script nodo 1
│   └── events/                     # Scripts de eventos/outbox
│
├── frontend/
│   ├── templates/                  # Páginas HTML del sistema
│   │   ├── login.html              # Autenticación (NexoClínico dark theme)
│   │   ├── index.html              # Dashboard principal
│   │   ├── registro-paciente.html  # Formulario de registro FHIR
│   │   ├── consulta-hc.html        # Consulta de historias clínicas
│   │   ├── detalle-paciente.html   # Detalle de paciente
│   │   ├── carga-hc.html           # Carga masiva de HC (FIRH)
│   │   └── firh.html               # Formulario FIRH
│   └── static/                     # Assets estáticos
│
├── monitoring/
│   ├── prometheus/
│   │   └── prom.yml                # Configuración de scraping
│   └── grafana/
│       ├── dashboards/
│       │   └── ClinixFlow.json     # Dashboard principal
│       └── provisioning/           # Auto-provisioning de datasources
│
└── scripts/
    ├── init-databases.sh           # Inicialización de DBs
    └── verificar-docker.sh         # Verificación del cluster
```

---

## 🔌 Servicios y Puertos

| Servicio | Container | Puerto Host | Descripción |
|---------|-----------|-------------|-------------|
| API Gateway | `gateway_service` | **8001** | Punto de entrada principal, JWT, proxy |
| Patient Service | `patient_service` | **8002** | CRUD pacientes + integración FHIR |
| Clinical Service | `clinical_service` | **8003** | Atenciones, diagnósticos, egresos |
| Sync Service | `sync_service` | **8004** | Bus de eventos, consumers RabbitMQ |
| HAPI FHIR | `hapi_fhir_server` | **8080** | Servidor HL7 FHIR R4 |
| RabbitMQ | `rabbitmq` | **5672** / **15672** | Broker + UI de administración |
| PostgreSQL Nodo 1 | `pg_nodo1` | **5433** | Shard doc_id < 4B |
| PostgreSQL Nodo 2 | `pg_nodo2` | **5434** | Shard doc_id 4B–7B |
| PostgreSQL Nodo 3 | `pg_nodo3` | **5435** | Shard doc_id ≥ 7B |
| Prometheus | `prometheus` | **9090** | Recolección de métricas |
| Grafana | `grafana` | **3000** | Dashboards de monitoreo |
| PG Exporter Nodo 1 | `postgres_exporter_nodo1` | **9187** | Métricas PostgreSQL nodo 1 |
| PG Exporter Nodo 2 | `postgres_exporter_nodo2` | **9188** | Métricas PostgreSQL nodo 2 |
| PG Exporter Nodo 3 | `postgres_exporter_nodo3` | **9189** | Métricas PostgreSQL nodo 3 |

---

## 🗄️ Base de Datos Distribuida

### Esquema de Tablas

Cada nodo PostgreSQL contiene el mismo esquema relacional:

```sql
-- Paciente (tabla principal, clave de sharding)
usuario          (documento_id PK, nombre_completo, fecha_nacimiento, sexo, ...)

-- Atenciones médicas
atencion         (atencion_id PK, documento_id FK, entidad_salud, fecha_ingreso, ...)

-- Tecnologías en salud (medicamentos, procedimientos)
tecnologia_salud (tecnologia_id UUID PK, atencion_id FK, descripcion_medicamento, ...)

-- Diagnósticos
diagnostico      (diagnostico_id PK, atencion_id FK, diagnostico_ingreso, ...)

-- Egresos
egreso           (egreso_id PK, atencion_id FK, fecha_salida, condicion_salida, ...)

-- Profesionales de salud
profesional_salud (id_personal_salud UUID PK, nombre, especialidad)
```

### Campos FIRH (57 campos)

El sistema implementa el **Formulario de Información de Referencia Hospitalaria (FIRH)** con los 57 campos estipulados por la normativa colombiana, distribuidos en 6 módulos:

| Módulo | # Campos | Descripción |
|--------|----------|-------------|
| `usuario` | 15 | Identificación del paciente |
| `atencion` | 9 | Datos de ingreso y triage |
| `tecnologia_salud` | 11 | Medicamentos y procedimientos |
| `diagnostico` | 9 | Diagnósticos de ingreso/egreso |
| `egreso` | 13 | Condiciones de salida |
| `profesional_salud` | 3 | Datos del profesional |

---

## 🏥 Integración FHIR R4

El sistema se integra con **HAPI FHIR Server** implementando el estándar HL7 FHIR R4:

### Endpoints FHIR disponibles

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/v1/fhir/patient` | Crear paciente (recurso FHIR Patient) |
| `GET` | `/api/v1/fhir/patient/{id}` | Obtener paciente por ID FHIR |
| `GET` | `/api/v1/fhir/patient/search/{identifier}` | Buscar por número de documento |
| `GET` | `/api/v1/fhir/patients` | Listar pacientes (paginado) |
| `GET` | `/api/v1/fhir/patients/search?q=` | Búsqueda por nombre o documento |
| `GET` | `/api/v1/fhir/health` | Estado del servidor HAPI FHIR |

### Transformación de datos

```
Formulario web (15 campos)
        ↓  FHIRTransformer.to_fhir_patient()
Recurso FHIR Patient (HL7 R4)
        ↓  FHIRService.create_patient()
HAPI FHIR Server → PostgreSQL (fhir_db en pg_nodo1)
```

---

## 📊 Monitoreo

### Grafana — Dashboard ClinixFlow

- **URL:** http://localhost:3000 (usuario: `admin` / contraseña: `admin`)
- Dashboard preconfigurado: `ClinixFlow.json`

### Métricas custom del Outbox

| Métrica | Tipo | Descripción |
|---------|------|-------------|
| `his_outbox_pending_total` | Gauge | Eventos pendientes de sincronización |
| `his_outbox_processed_total` | Gauge | Eventos procesados exitosamente |
| `his_outbox_failed_total` | Gauge | Eventos con error |
| `his_outbox_pending_by_node` | Gauge | Pendientes por sede (Sincelejo/Bogotá/Medellín) |
| `his_outbox_last_sync_timestamp` | Gauge | Timestamp del último sync |

### Prometheus — URL: http://localhost:9090

Recolecta métricas de:
- Los 4 microservicios (`/metrics` via `prometheus-fastapi-instrumentator`)
- Los 3 nodos PostgreSQL (via `postgres-exporter`)
- RabbitMQ (via plugin `rabbitmq_prometheus` en puerto `15692`)

---

## 🚀 Despliegue Rápido

### Prerrequisitos

- Docker Engine 24+
- Docker Compose v2.20+
- 8 GB RAM disponible (recomendado)

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/historia-clinica-distribuida.git
cd historia-clinica-distribuida
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
# Editar .env según el entorno si es necesario
```

### 3. Construir y levantar todos los servicios

```bash
docker compose up -d --build
```

O usando Make:

```bash
make build
make up
```

### 4. Verificar que todos los servicios estén activos

```bash
make ps
# o
docker compose ps
```

Todos los servicios deben aparecer como `healthy` o `running`.

### 5. Acceder al sistema

| Interfaz | URL |
|---------|-----|
| 🖥️ Aplicación principal | http://localhost:8001 |
| 🔐 Login | http://localhost:8001/login |
| 📝 Registro de pacientes | http://localhost:8001/registro-paciente |
| 📋 Consulta de HC | http://localhost:8001/consulta-hc |
| 📊 Grafana | http://localhost:3000 |
| 🐇 RabbitMQ Management | http://localhost:15672 |
| 🏥 HAPI FHIR | http://localhost:8080/fhir |
| 🔍 Prometheus | http://localhost:9090 |

---

## 🔧 Variables de Entorno

| Variable | Valor por defecto | Descripción |
|---------|-------------------|-------------|
| `DATABASE_URL` | `postgresql://admin:admin@pg_nodo1:5432/historia_clinica` | Conexión a la base de datos principal |
| `RABBITMQ_HOST` | `rabbitmq` | Host del broker de mensajes |
| `FHIR_BASE_URL` | `http://hapi-fhir:8080/fhir` | URL del servidor HAPI FHIR |
| `PATIENT_SERVICE_URL` | `http://patient-service:8002` | URL interna del Patient Service |
| `CLINICAL_SERVICE_URL` | `http://clinical-service:8003` | URL interna del Clinical Service |
| `USE_DOCKER_NAMES` | `false` | `true` para usar nombres de contenedor, `false` para localhost |
| `AUTO_SYNC_ENABLED` | `true` | Habilitar el outbox poller automático |

---

## 📡 API Reference

### Health Checks

```bash
# Gateway
curl http://localhost:8001/health

# Patient Service
curl http://localhost:8002/health

# Clinical Service
curl http://localhost:8003/health

# Sync Service
curl http://localhost:8004/health
```

### Crear un paciente (FHIR)

```bash
curl -X POST http://localhost:8001/api/v1/fhir/patient \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -d '{
    "documento_id": 1234567890,
    "nombre_completo": "Juan Pérez López",
    "fecha_nacimiento": "1990-05-15",
    "sexo": "male",
    "pais_nacionalidad": "Colombia",
    "municipio_residencia": "Bogotá"
  }'
```

### Listar pacientes (paginado)

```bash
curl "http://localhost:8001/api/v1/fhir/patients?page=1&size=10" \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

### Buscar por nombre o documento

```bash
curl "http://localhost:8001/api/v1/fhir/patients/search?q=Juan" \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

### Insertar registro FIRH

```bash
curl -X POST http://localhost:8001/api/firh/cargar \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -d '{
    "tabla": "atencion",
    "datos": {
      "documento_id": 1234567890,
      "entidad_salud": "Hospital General",
      "fecha_ingreso": "2025-05-26T10:00:00",
      "via_ingreso": "Urgencias",
      "causa_atencion": "Dolor abdominal agudo"
    }
  }'
```

### Consultar estado de nodos

```bash
curl http://localhost:8001/api/nodes
```

---

## 🛡️ Tolerancia a Fallos

### Simulación de caída de un nodo

Para demostrar la resiliencia del sistema:

```bash
# 1. Detener un nodo de base de datos
docker compose stop pg_nodo2

# 2. Intentar registrar un paciente cuyo doc_id va al nodo 2
# El sistema enruta a nodo 1 o 3 según el rango

# 3. Verificar que los demás nodos siguen respondiendo
curl http://localhost:8001/api/nodes

# 4. Restaurar el nodo
docker compose start pg_nodo2

# 5. Verificar reintegración
docker compose ps
```

### Patrón Outbox (Garantía de entrega)

El **Sync Service** implementa el patrón Outbox para garantizar que ningún evento se pierda:

1. Al ocurrir un cambio, se escribe en `event_outbox` (mismo nodo, misma transacción)
2. El **Outbox Poller** lee periódicamente los eventos `pending`
3. Publica en RabbitMQ con **idempotencia** (evita duplicados)
4. Marca el evento como `processed` o `failed`

### Healthchecks configurados

Todos los servicios tienen healthchecks en Docker Compose:

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:{port}/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 20s
```

---

## ⚙️ Comandos Make

```bash
make help          # Mostrar todos los comandos disponibles
make build         # Construir todas las imágenes Docker
make up            # Levantar todos los servicios en background
make down          # Detener todos los servicios
make logs          # Seguir logs de todos los servicios
make ps            # Mostrar estado de los servicios
make clean         # Detener todo y limpiar volúmenes

# Logs por servicio
make gateway       # Logs del API Gateway
make patient       # Logs del Patient Service
make clinical      # Logs del Clinical Service
make sync          # Logs del Sync Service

# Shell interactivo
make shell-gateway
make shell-patient
make shell-clinical
make shell-sync
```

---

## 🔬 Verificación del Sistema

### Verificar conectividad a los 3 nodos

```bash
bash scripts/verificar-docker.sh
```

### Inicializar bases de datos manualmente

```bash
bash scripts/init-databases.sh
```

### Ejecutar query en todos los nodos simultáneamente

```bash
curl -X POST http://localhost:8001/api/execute-query \
  -H "Content-Type: application/json" \
  -d '{"query": "SELECT COUNT(*) FROM usuario"}'
```

---

## 📜 Licencia

Proyecto académico — Sistema de Historia Clínica Distribuida  
Basado en el estándar colombiano FIRH y HL7 FHIR R4.

---

<div align="center">
  <strong>NexoClínico v3.0</strong> · Microservicios · FHIR R4 · PostgreSQL Sharding · RabbitMQ · Prometheus + Grafana
</div>

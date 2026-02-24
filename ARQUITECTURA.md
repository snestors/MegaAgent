# MegaAgent - Arquitectura Tecnica

## Principio Arquitectonico

> **Go es el esqueleto. Python es el bisturi. React es la cara.**
>
> Go corre siempre, nunca se reinicia, nunca crece en RAM.
> Python se lanza bajo demanda, ejecuta, muere, libera toda la RAM.
> React presenta la informacion al mundo.

---

## Diagrama General

```
+====================================================================+
|                     MEGAAGENT CORE (Go binary)                      |
|                     ~30-50 MB RAM estable                           |
|  +--------------------------------------------------------------+  |
|  |                  ORQUESTADOR PRINCIPAL                        |  |
|  |  - Ciclo de vida de agentes    - Permisos jerarquicos        |  |
|  |  - Enrutamiento de mensajes    - Reuniones de alineacion     |  |
|  |  - Budget/costos LLM           - Circuit breaker             |  |
|  +--------------------------------------------------------------+  |
|                              |                                      |
|  +-------------+ +----------+--------+ +------------------------+  |
|  | MOTOR DE    | | SISTEMA DE        | | MOTOR SGC              |  |
|  | AGENTES     | | MEMORIAS          | | (ISO 9001)             |  |
|  | - Claude API| | - Caliente(Redis) | | - Procedimientos       |  |
|  |   via SDK Go| | - Tibia (PgSQL)   | | - Auditorias auto      |  |
|  | - Identidad | | - Fria (PgSQL+fs) | | - No Conformidades     |  |
|  |   por rol   | |                   | | - Acciones correctivas |  |
|  +-------------+ +-------------------+ +------------------------+  |
|                              |                                      |
|  +--------------------------------------------------------------+  |
|  |              BUS DE COMUNICACION (Go channels + Redis pub/sub)|  |
|  |  Interno: entre agentes (mensajeria estructurada)            |  |
|  |  Externo: hacia empleados (via MCP adapters)                 |  |
|  +--------------------------------------------------------------+  |
|                              |                                      |
|  +--------------------------------------------------------------+  |
|  |              CRON SCHEDULER (robfig/cron + goroutines)        |  |
|  |  Reuniones | Auditorias | Recordatorios | Migracion memorias |  |
|  +--------------------------------------------------------------+  |
|                              |                                      |
|  +--------------------------------------------------------------+  |
|  |              OBSERVABILIDAD (Tracing distribuido)             |  |
|  |  Trace ID por decision | Logs estructurados | Metricas       |  |
|  +--------------------------------------------------------------+  |
|                              |                                      |
|  +--------------------------------------------------------------+  |
|  |              HTTP SERVER + WEBSOCKET SERVER                   |  |
|  |  API REST (Gin/Fiber) | WebSockets (gorilla) | Auth (JWT)    |  |
|  +--------------------------------------------------------------+  |
+====================================================================+
          |                    |                      |
          v                    v                      v
+------------------+ +------------------+ +--------------------+
| MCP Go (nativos) | | MCP Python       | | FRONTEND (React)   |
| - WhatsApp       | | (subprocess)     | | - Dashboard        |
|   (whatsmeow)    | | - Word (docx)    | | - Carteleras       |
| - Telegram       | | - Tools generados| | - Login (JWT)      |
| - Email (SMTP)   | |   por agentes    | | - WebSocket client |
| - Excel          | | - Lanza, ejecuta | | - Graficos/KPIs    |
| - PDF            | |   muere, libera  | |                    |
| - Database       | |   RAM            | |                    |
+------------------+ +------------------+ +--------------------+
```

---

## Stack Tecnologico Definitivo

### Core (Go)
- **Lenguaje**: Go 1.22+
- **HTTP/API**: Gin o Fiber (evaluaremos)
- **WebSockets**: gorilla/websocket
- **Cron**: robfig/cron v3
- **LLM**: anthropic-sdk-go (SDK oficial de Anthropic para Go)
- **ORM/DB**: sqlx o GORM (evaluaremos) + pgx (driver PostgreSQL)
- **Redis**: go-redis/redis
- **Auth**: JWT (golang-jwt)
- **Logging**: zerolog o zap (structured logging)
- **Tracing**: OpenTelemetry Go SDK
- **Config**: Viper (env + YAML)

### Base de Datos
- **PostgreSQL**: Memoria tibia, memoria fria, datos estructurados, usuarios
- **Redis**: Memoria caliente, pub/sub entre agentes, cache, sesiones

### MCP Servers en Go (nativos, alto rendimiento)
- **WhatsApp**: whatsmeow (protocolo WhatsApp Web nativo en Go)
- **Telegram**: telebot o gotgbot
- **Email**: net/smtp (envio) + go-imap (recepcion)
- **Excel**: excelize
- **PDF**: maroto o gofpdf
- **Database**: acceso directo via sqlx/pgx

### MCP Servers en Python (subprocess bajo demanda)
- **Word**: python-docx
- **Tools generados**: creados por agentes via MCP Tool-Creator
- **Casos especiales**: cualquier libreria que solo exista en Python
- **Ciclo de vida**: Go lanza → Python ejecuta → retorna resultado → muere → RAM liberada

### Frontend
- **Framework**: React
- **Comunicacion**: API REST + WebSockets al backend Go
- **Auth**: JWT (login, roles, permisos)
- **Tiempo real**: WebSocket client para carteleras en vivo

### Infraestructura
- **Contenedores**: Docker + Docker Compose (desarrollo)
- **Produccion**: Docker o binario directo (Go compila a un solo ejecutable)
- **CI/CD**: GitHub Actions
- **Secretos**: Variables de entorno en desarrollo, vault en produccion

---

## Componentes Principales

### 1. Orquestador Principal
El cerebro del sistema. Coordina todo.

**Responsabilidades:**
- Inicializar y gestionar el ciclo de vida de cada agente
- Enrutar mensajes respetando la jerarquia
- Programar y ejecutar reuniones de alineacion
- Validar que las acciones respeten la cadena de mando
- Gestionar permisos y niveles de acceso
- **Control de costos LLM** (budget por agente, circuit breaker)

### 2. Motor de Agentes
Crea, entrena y ejecuta los agentes via Claude API.

**Responsabilidades:**
- Instanciar agentes con su rol y personalidad (Identity Pattern)
- Cargar el entrenamiento especifico del rol desde training/ (6 capas)
- Mantener el contexto acumulado de cada agente
- Gestionar la ejecucion concurrente via semaforo (max 3 simultaneos)
- Llamar a Claude API via anthropic-sdk-go
- Seleccionar modelo por agente (Haiku/Sonnet/Opus segun tarea)
- Cola con prioridad (CEO > Gerentes > Coordinadores > Asistentes)

**Semaforo de concurrencia:**
```go
semaphore := make(chan struct{}, 3) // max 3 agentes simultaneos

func (e *Engine) Execute(agent *Agent, task *Task) {
    semaphore <- struct{}{}        // espera si ya hay 3
    defer func() { <-semaphore }() // libera slot al terminar
    model := e.SelectModel(agent, task) // Haiku, Sonnet u Opus
    agent.Run(task, model)
}
```

**Resiliencia ante fallos de API:**
```
Falla → Reintento (2s, 5s, 10s) → Encolar tarea → Notificar admin
- Sin fallback a otro proveedor (prompts son especificos para Claude)
- Tareas encoladas se procesan automaticamente cuando API vuelve
- Dashboard muestra estado de API en tiempo real
```

### 3. Sistema de Memorias
Almacenamiento en tres niveles.

**Implementacion:**
- **Caliente** (Redis): datos urgentes, tiempo real, sesiones activas
- **Tibia** (PostgreSQL): importante no urgente, semanal/quincenal
- **Fria** (PostgreSQL + filesystem): historico, resultados, lecciones

**Migracion automatica:**
- Cron mueve datos de caliente a tibia cada X horas
- Cron mueve datos de tibia a fria segun antigüedad
- Backups automaticos de memoria fria

### 4. Motor SGC (ISO 9001)
Sistema de gestion de calidad integrado.

**Responsabilidades:**
- Mantener procedimientos documentados y versionados
- Ejecutar auditorias automaticas (cron)
- Gestionar no conformidades y acciones correctivas
- Auto-aprendizaje basado en hallazgos
- Reportes de cumplimiento

### 5. Bus de Comunicacion
Canal de mensajeria interno y externo.

**Interno (entre agentes):**
- Go channels para comunicacion sincrona
- Redis pub/sub para comunicacion asincrona
- Mensajeria estructurada (SOLICITUD, INFORME, CONSULTA, etc.)
- Respeta jerarquia

**Externo (hacia empleados):**
- MCP adapters para cada canal (WhatsApp, Telegram, Email, Chat Web)
- Formato de mensaje unificado
- Tracking de entrega y lectura

### 6. Cron Scheduler
Tareas programadas via goroutines.

**Jobs programados:**
- **Heartbeat** (cada 30s): monitoreo de salud de todos los componentes
- **Ciclo autonomo** (cada 30m): cada agente despierta y revisa su mundo
- Reuniones de alineacion (daily, semanal, mensual, trimestral)
- Auditorias SGC periodicas
- Migracion de memorias entre niveles
- Reportes automaticos

```go
c := cron.New()
// Heartbeat - monitoreo de salud
c.AddFunc("@every 30s", func() { go monitor.CheckHealth() })
// Ciclos autonomos de agentes
c.AddFunc("@every 30m", func() { go orchestrator.RunAutonomousCycles() })
// CEO tiene ciclo mas largo
c.AddFunc("@every 60m", func() { go agents.CEO.RunCycle() })
// Reuniones
c.AddFunc("0 8 * * *", func() { go orchestrator.RunDailyMeeting() })
c.AddFunc("0 9 * * MON", func() { go sgc.RunWeeklyAudit() })
// Migracion de memorias
c.AddFunc("0 */6 * * *", func() { go memory.MigrateHotToWarm() })
c.Start()
```

### 7. Observabilidad
Tracing distribuido para debugear agentes en produccion.

**Implementacion:**
- Trace ID por cada decision de agente
- Logs estructurados (JSON) con zerolog/zap
- Metricas: tokens consumidos, tiempo de respuesta, costos
- Dashboard de monitoreo
- Reconstruccion completa: evento → razonamiento → tool calls → resultado

### 8. Capa de Herramientas (MCP)
Tools via Model Context Protocol.

**Tres niveles:**
```
1. Tools internos Go (funciones directas, sin MCP, maximo rendimiento)
   - Acceso a DB, Redis, logica interna

2. MCP Servers en Go (procesos separados, protocolo JSON-RPC)
   - WhatsApp, Telegram, Email, Excel, PDF
   - Pueden reiniciarse sin afectar el core

3. MCP Servers en Python (subprocess bajo demanda)
   - Tools generados por agentes
   - Librerías especificas de Python
   - Se lanzan, ejecutan y mueren
```

**MCP Tool-Creator:**
- MCP especial que puede crear otros MCPs
- Llama a Claude API para generar codigo
- Genera scripts Python (prototipo) o Go (permanente)
- Requiere aprobacion del CEO antes de registrar

---

## Flujo de Datos Principal

```
1. EVENTO (tarea nueva, mensaje de empleado, deadline, cron)
        |
2. ORQUESTADOR recibe y clasifica
        |
3. COST CHECK: Verifica budget disponible del agente
        |
4. JERARQUIA: Determina que agente(s) deben actuar
        |
5. AGENTE ejecuta via Claude API (anthropic-sdk-go)
   - Carga: rol + objetivo + historia + memoria + contexto
   - Respeta procedimientos SGC
        |
6. TOOLS: Si necesita herramienta → llama MCP (Go o Python subprocess)
        |
7. COMUNICACION: Empleado → MCP externo | Agente → Bus interno
        |
8. RESULTADO: Se registra en memoria (caliente/tibia/fria)
        |
9. EVALUACION: Metricas, efectividad, trace completo
        |
10. APRENDIZAJE: Auto-correccion si aplica (con aprobacion)
        |
11. CARTELERAS: Se actualizan tableros via WebSocket
        |
12. TRACE: Todo queda en el log con trace_id
```

---

## Flujo: Go lanza Python (subprocess)

```
Go Core                          Python subprocess
   |                                   |
   |-- exec.Command("python3",        |
   |   "tools/generated/clima.py",    |
   |   inputJSON)                     |
   |                                   |
   |   ================================>
   |                                   | Python arranca
   |                                   | Procesa
   |                                   | Retorna JSON a stdout
   |   <================================
   |                                   | Python muere
   |-- Lee stdout                      | RAM liberada
   |-- Procesa resultado               |
   |-- Go sigue intacto               X (proceso terminado)
   |
```

---

## Seguridad y Autenticacion

### Dashboard React
- Login con JWT (usuario + password)
- Roles: admin, gerente, coordinador, empleado
- Cada rol ve solo lo que le corresponde segun jerarquia
- Tokens con expiracion, refresh tokens

### Canales de comunicacion
- WhatsApp/Telegram: verificacion de identidad por numero registrado
- Email: verificacion por direccion registrada
- Chat Web: autenticacion JWT (misma que dashboard)
- Proteccion contra suplantacion de identidad

### API
- Todas las rutas protegidas con JWT
- Rate limiting por usuario y por agente
- CORS configurado para el frontend

### Secretos
- Desarrollo: .env files (nunca en git)
- Produccion: variables de entorno o vault de secretos
- API keys de Anthropic, credenciales WhatsApp, SMTP → nunca hardcodeados

---

## Modelos de IA por Agente (Escalonado con Upgrade Dinamico)

### Principio
No todos los agentes necesitan el mismo modelo. El 80% del trabajo es seguimiento
operativo (Haiku es suficiente). Solo se usa modelo superior cuando la tarea lo requiere.

### Distribucion de Modelos

| Agente | Modelo Base | Upgrade | Cuando hace upgrade |
|--------|-------------|---------|---------------------|
| **CEO** | Sonnet | Opus | Decisiones criticas, crisis, aprobaciones estrategicas |
| **Gerente Ops** | Sonnet | - | Siempre Sonnet (es el motor del sistema) |
| **Gerente Admin** | Haiku | Sonnet | Cierre contable, decisiones financieras |
| **Gerente RRHH** | Haiku | Sonnet | Conflictos laborales, evaluaciones complejas |
| **IT Support** | Haiku | Sonnet | Diagnosticos complejos, incidentes de seguridad |
| **Ing. Calidad** | Haiku | Sonnet | Auditorias, analisis de no conformidades, revision SGC |
| **Coordinadores** (todos) | Haiku | Sonnet | Planificacion, analisis de avance, reportes consolidados |
| **Asistentes** (todos) | Haiku | - | Siempre Haiku (seguimiento puro) |

### Patron de Uso Real (dia tipico de un Coordinador)

```
08:00 - Enviar recordatorios a empleados ............ [Haiku]
09:00 - Seguimiento: "Juan, como va la tarea X?" .... [Haiku]
10:00 - Registrar respuesta de empleado .............. [Haiku]
11:00 - Analizar avance del proyecto Y ............... [Sonnet] ← upgrade
12:00 - Planificar tareas de la proxima semana ....... [Sonnet] ← upgrade
14:00 - "Maria, recuerda que vence manana" ........... [Haiku]
16:00 - Consolidar reporte diario para gerente ....... [Sonnet] ← upgrade
17:00 - Registrar novedades en cartelera ............. [Haiku]

~60% Haiku / ~40% Sonnet en un coordinador activo
```

### Frecuencia de Uso Real por Area

```
OPERACIONES (80% del trafico):
  Coordinador Ops ... 60-80 llamadas/dia  [Haiku + Sonnet]  ← CABALLO DE BATALLA
  Asistente Ops ..... 30-50 llamadas/dia  [Haiku]
  Gerente Ops ....... 10-20 llamadas/dia  [Sonnet]

ADMINISTRACION (10% del trafico):
  Coordinador Admin . 5-15 llamadas/dia   [Haiku + Sonnet upgrades]
  Asistente Admin ... 5-10 llamadas/dia   [Haiku]
  Gerente Admin ..... 2-5 llamadas/dia    [Haiku + Sonnet upgrades]

RRHH (5% del trafico):
  Coordinador RRHH .. 3-10 llamadas/dia   [Haiku + Sonnet upgrades]
  Asistente RRHH .... 3-8 llamadas/dia    [Haiku]
  Gerente RRHH ...... 1-3 llamadas/dia    [Haiku + Sonnet upgrades]

IT SUPPORT (3% del trafico):
  IT Support ........ 0-5 llamadas/dia    [Haiku + Sonnet upgrades]

CEO (2% del trafico):
  CEO ............... 1-5 llamadas/dia    [Sonnet + Opus upgrades]
```

### Costos Estimados (~$92/mes)

```
OPERACIONES:
  Coordinador Ops:  45 Haiku + 30 Sonnet = $0.36 + $0.90 = $1.26/dia
  Asistente Ops:    40 Haiku             = $0.32/dia
  Gerente Ops:      15 Sonnet            = $0.45/dia
                                    Subtotal: ~$2.03/dia

ADMIN + RRHH + IT:
  Coordinadores:    Haiku + Sonnet upgrades = ~$0.40/dia
  Asistentes:       Haiku                   = ~$0.16/dia
  Gerentes:         Haiku + Sonnet upgrades = ~$0.15/dia
  IT Support:       Haiku + Sonnet upgrades = ~$0.08/dia
                                    Subtotal: ~$0.79/dia

CEO:
  Sonnet base + Opus esporadico:    Subtotal: ~$0.24/dia

TOTAL: ~$3.06/dia = ~$92/mes (10+ agentes)
```

### Comparacion: Si todo fuera Opus → ~$2,700/mes. Ahorro: 96%.

### Configuracion (config/models.yaml)

```yaml
defaults:
  model: "claude-haiku-4-5-20251001"
  max_tokens: 2048
  temperature: 0.3

overrides:
  ceo:
    model: "claude-sonnet-4-6"
    upgrade_model: "claude-opus-4-6"
    upgrade_triggers: ["crisis", "strategic_decision", "budget_approval"]

  manager_ops:
    model: "claude-sonnet-4-6"

  manager_admin:
    upgrade_model: "claude-sonnet-4-6"
    upgrade_triggers: ["financial_closing", "budget_analysis"]

  manager_rrhh:
    upgrade_model: "claude-sonnet-4-6"
    upgrade_triggers: ["labor_conflict", "performance_review"]

  it_support:
    upgrade_model: "claude-sonnet-4-6"
    upgrade_triggers: ["complex_diagnosis", "security_incident"]

  quality_engineer:
    upgrade_model: "claude-sonnet-4-6"
    upgrade_triggers: ["audit", "non_conformity_analysis", "sgc_review"]

  coordinators:
    upgrade_model: "claude-sonnet-4-6"
    upgrade_triggers: ["planning", "analysis", "consolidated_report"]

  assistants:
    model: "claude-haiku-4-5-20251001"
    # Sin upgrade - siempre Haiku
```

### Notas
- **Reuniones**: Cada agente usa SU modelo base. No se upgradan para reuniones.
- **Auditorias SGC**: Corren con Sonnet (requieren analisis de calidad).
- **Tool-Creator**: Usa Opus (crear herramientas requiere razonamiento alto).
- **Futuro**: Cuando salgan modelos nuevos, solo se cambia model_id en el YAML.

---

## Control de Costos LLM

### Problema
10+ agentes llamando a Claude API en paralelo, con ciclos de verificacion,
reuniones donde todos hablan. Los costos pueden escalar rapidamente.

### Solucion
- **Budget por agente**: cada agente tiene un limite de tokens/dia
- **Budget global**: limite total del sistema por periodo
- **Token counting**: estimar tokens antes de enviar (evitar prompts enormes)
- **Circuit breaker**: si se supera el 80% del budget, solo el CEO puede actuar
- **Aislamiento de contexto**: subordinados retornan resumenes, no historiales completos
- **Metricas**: dashboard de consumo por agente, por dia, por tipo de operacion

---

## Versionado de Prompts/Training

### Problema
El auto-aprendizaje puede degradar un agente si aprende de un caso excepcional.

### Solucion
- Cada version de prompt/training se versiona (v1, v2, v3...)
- Historico completo en Git (directorio training/)
- Metricas de calidad por version de prompt
- Rollback inmediato si la calidad degrada
- A/B testing entre versiones antes de aplicar a produccion
- Cambios en training requieren aprobacion del CEO (via SGC)

---

## Estructura de Directorios

```
MegaAgent/
|
|-- cmd/                         # Punto de entrada Go
|   |-- megaagent/
|       |-- main.go              # main() - arranca todo
|
|-- internal/                    # Codigo Go interno (no exportable)
|   |-- orchestrator/            # Orquestador principal
|   |-- agents/                  # Motor de agentes
|   |   |-- base.go              # Interfaz base de todos los agentes
|   |   |-- ceo.go               # Agente CEO
|   |   |-- manager.go           # Agentes Gerentes
|   |   |-- assistant.go         # Agentes Asistentes
|   |   |-- coordinator.go       # Agentes Coordinadores
|   |   |-- it_support.go        # Agente IT Support (transversal)
|   |   |-- quality_engineer.go  # Ingeniero de Calidad (transversal, SGC)
|   |-- memory/                  # Sistema de memorias (3 niveles)
|   |   |-- hot.go               # Memoria caliente (Redis)
|   |   |-- warm.go              # Memoria tibia (PostgreSQL)
|   |   |-- cold.go              # Memoria fria (PostgreSQL + fs)
|   |   |-- compressor.go        # Compresion trimestral de lecciones
|   |   |-- rag.go               # RAG para busqueda en memoria fria
|   |-- sgc/                     # Motor SGC (ISO 9001)
|   |-- bus/                     # Bus de comunicacion
|   |-- scheduler/               # Cron scheduler
|   |-- tasks/                   # Gestor de tareas
|   |-- boards/                  # Carteleras/Tableros
|   |-- tools/                   # Registro y ejecucion de tools
|   |-- auth/                    # Autenticacion JWT
|   |-- tracing/                 # Observabilidad y tracing
|   |-- costs/                   # Control de costos LLM
|   |-- http/                    # HTTP handlers y rutas
|   |-- ws/                      # WebSocket handlers
|   |-- config/                  # Carga de configuracion
|   |-- onboarding/              # Wizard de onboarding (setup empresa)
|   |-- permissions/             # Permisos granulares por agente
|   |-- notifications/           # Notificaciones al admin (fallos, alertas)
|   |-- heartbeat/               # Heartbeat (salud) + ciclo autonomo
|
|-- mcp/                         # MCP Servers
|   |-- whatsapp/                # MCP WhatsApp (Go + whatsmeow)
|   |-- telegram/                # MCP Telegram (Go)
|   |-- email/                   # MCP Email (Go)
|   |-- documents/               # MCP Excel/PDF (Go)
|   |-- tool-creator/            # MCP que crea otros MCPs
|
|-- tools/                       # Tools generados (Python)
|   |-- generated/               # Creados por agentes
|   |-- external/                # Librerías especificas (python-docx, etc.)
|
|-- training/                    # Material de entrenamiento (versionado)
|   |-- ceo/                     # identity.md, knowledge.md, procedures.md, hierarchy.md
|   |-- manager_admin/           # Gerente Administracion
|   |-- manager_rrhh/            # Gerente RRHH
|   |-- manager_ops/             # Gerente Operaciones
|   |-- it_support/              # IT Support (transversal)
|   |-- quality_engineer/        # Ingeniero de Calidad (transversal, SGC)
|   |-- assistant_admin/         # Asistente Administracion
|   |-- assistant_rrhh/          # Asistente RRHH
|   |-- assistant_ops/           # Asistente Operaciones
|   |-- coordinator_admin/       # Coordinador Administracion
|   |-- coordinator_rrhh/        # Coordinador RRHH
|   |-- coordinator_ops/         # Coordinador Operaciones
|
|-- procedures/                  # Procedimientos SGC (ISO 9001)
|   |-- manual_calidad.md
|   |-- procedures/
|   |-- work_instructions/
|   |-- templates/
|   |-- records/
|
|-- frontend/                    # React app
|   |-- src/
|   |-- public/
|   |-- package.json
|
|-- config/                      # Archivos de configuracion
|   |-- hierarchy.yaml           # Jerarquia de agentes
|   |-- roles.yaml               # Roles y permisos
|   |-- channels.yaml            # Canales de comunicacion
|   |-- budgets.yaml             # Presupuestos LLM por agente
|   |-- models.yaml              # Modelos por agente (base + upgrade)
|   |-- permissions.yaml         # Permisos granulares por agente
|
|-- migrations/                  # Migraciones de base de datos
|-- tests/                       # Tests
|-- docker-compose.yml           # Desarrollo local
|-- Dockerfile                   # Build del binario Go
|-- go.mod                       # Dependencias Go
|-- go.sum
|
|-- VISION.md
|-- ARQUITECTURA.md
|-- PATRONES.md
|-- SKILLS.md
|-- DECISIONES.md
|-- PROGRESO.md
|-- CLAUDE.md
```

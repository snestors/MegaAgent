# MegaAgent - Registro de Decisiones

## DEC-001: Arquitectura sin dependencia de frameworks
- **Fecha**: 2026-02-20
- **Contexto**: Evaluamos LangGraph, CrewAI, AutoGen, Swarm y Claude Agent SDK
- **Decision**: No depender de ningun framework. Construir sistema propio tomando
  los mejores patrones de cada uno como inspiracion.
- **Justificacion**: La complejidad de MegaAgent (jerarquia estricta, 3 niveles de
  memoria, SGC ISO 9001, carteleras, reuniones) requiere control total.
  Los frameworks son limitados para customizar a este nivel.
- **Patrones adoptados**: 11 patrones documentados en PATRONES.md

## DEC-002: Stack tecnologico definitivo (Go + Python + React)
- **Fecha**: 2026-02-20 (actualizado)
- **Decision**:
  - **Core**: Go 1.22+ (binario unico: HTTP, WebSocket, Cron, Bus, Orquestador)
  - **HTTP/API**: Gin o Fiber
  - **WebSockets**: gorilla/websocket
  - **Cron**: robfig/cron v3 (goroutines, sin procesos extra)
  - **LLM**: anthropic-sdk-go (SDK oficial de Anthropic)
  - **ORM/DB**: sqlx o GORM + pgx (PostgreSQL) + go-redis (Redis)
  - **Auth**: JWT (golang-jwt)
  - **MCP nativos**: Go (WhatsApp/whatsmeow, Telegram, Email, Excel, PDF)
  - **MCP generados**: Python subprocess (tools creados por agentes)
  - **Frontend**: React (dashboard, carteleras)
  - **Config**: Viper (env + YAML)
  - **Observabilidad**: zerolog/zap + OpenTelemetry
- **Justificacion**: Go como core resuelve el problema de memory leaks de Python
  con procesamiento pesado de texto. Un solo binario con goroutines reemplaza
  FastAPI + Celery + Beat (4 procesos → 1). Python queda solo para subprocess
  de tools especificos que mueren al terminar (0 impacto en RAM del core).

## DEC-003: Sistema de memorias en 3 niveles
- **Fecha**: 2026-02-20
- **Decision**: Tres niveles de memoria: caliente (urgente/presente),
  tibia (importante no urgente), fria (historico/resultados)
- **Justificacion**: Los agentes necesitan acceso rapido a lo urgente,
  revision periodica de lo importante, y consulta historica para aprendizaje.
  Similar a como funciona la memoria humana.

## DEC-004: SGC basado en ISO 9001
- **Fecha**: 2026-02-20
- **Decision**: El sistema de gestion de calidad se basa en los 7 principios
  de ISO 9001: enfoque al cliente, liderazgo, participacion, procesos,
  mejora continua, decisiones basadas en evidencia, gestion de relaciones.
- **Justificacion**: ISO 9001 es el estandar mundial de gestion de calidad.
  Provee un marco probado para procedimientos, auditorias y mejora continua.

## DEC-005: Entrenamiento profundo de cada agente
- **Fecha**: 2026-02-20
- **Decision**: Cada agente debe ser entrenado en su rol especifico antes de operar.
  No basta con asignar un titulo: deben aprender que significa ser CEO, gerente, etc.
- **Justificacion**: Un agente con historia, contexto y conocimiento profundo de su
  rol se comporta radicalmente mejor que uno con instrucciones superficiales.
  (Patron de Identidad por Rol, inspirado en CrewAI)

## DEC-006: Reuniones de alineacion periodicas
- **Fecha**: 2026-02-20
- **Decision**: Los agentes se reunen periodicamente (daily, semanal, mensual,
  trimestral) para alinear contextos sin danarse entre si.
- **Justificacion**: Evitar silos de informacion. Cada agente comparte su
  perspectiva y actualiza su propia memoria con lo relevante.

## DEC-007: Skills de desarrollo seleccionadas
- **Fecha**: 2026-02-20
- **Decision**: 10 skills esenciales instaladas desde skills.sh que cubren
  los componentes criticos de MegaAgent.
- **Justificacion**: Solo las necesarias. Ver SKILLS.md para el detalle.

## DEC-008: Go core + Python subprocess (reemplaza DEC anterior)
- **Fecha**: 2026-02-20
- **Contexto**: Experiencia previa con Celery + Django demostro que Python no libera
  RAM despues de procesamiento pesado de texto. Workers de Celery crecen a 1GB+ y
  nunca bajan. Con 10+ agentes procesando texto constantemente, esto es insostenible.
- **Decision**: Go como lenguaje del core. Python solo como subprocess para tools
  especificos (python-docx, tools generados por agentes). Go lanza Python,
  Python ejecuta, muere, libera toda la RAM.
- **Justificacion**: Go tiene SDK oficial de Anthropic (anthropic-sdk-go). El core
  del sistema (HTTP, WebSocket, Cron, Bus, Agent brain) es I/O + JSON + strings,
  que Go maneja perfectamente. Go libera memoria correctamente. Un solo binario
  reemplaza 4 procesos Python. Python queda como bisturi para casos especificos.

## DEC-009: MCP como protocolo de herramientas
- **Fecha**: 2026-02-20
- **Decision**: Las herramientas del sistema usan MCP (Model Context Protocol)
  como interfaz estandar. Tres niveles: funciones Go internas (sin MCP),
  MCP servers en Go (procesos separados), MCP en Python (subprocess).
- **Justificacion**: MCP desacopla el core de las herramientas. Un MCP puede
  ser Go, Python o Node sin que el core cambie. Permite reemplazar, agregar
  o quitar herramientas sin modificar el core. Los agentes pueden crear
  nuevos MCPs (Tool-Creator) con aprobacion del CEO.

## DEC-010: Observabilidad obligatoria
- **Fecha**: 2026-02-20
- **Decision**: Tracing distribuido con trace_id por cada decision de agente.
  Logs estructurados JSON. Metricas de tokens/costos por agente.
- **Justificacion**: Con 10+ agentes autonomos, sin tracing es imposible
  debugear por que un agente tomo una decision incorrecta en produccion.

## DEC-011: Control de costos LLM (TAREA PENDIENTE)
- **Fecha**: 2026-02-20
- **Estado**: Pendiente de implementacion. Se definira cuando el sistema
  este funcional y se puedan medir costos reales.
- **Ideas iniciales**: Budget por agente, circuit breaker, token counting.

## DEC-012: Autenticacion con HTTP-only cookies
- **Fecha**: 2026-02-20
- **Decision**: Autenticacion via cookies HTTP-only. No JWT en localStorage.
- **Justificacion**: Las cookies HTTP-only no son accesibles desde JavaScript,
  lo que previene ataques XSS. Si un script malicioso se inyecta en la pagina,
  no puede robar el token de sesion. Con JWT en localStorage, si puede.
- **Implementacion**:
  - Login: Go setea cookie HTTP-only con token de sesion
  - Cada request: el browser envia la cookie automaticamente
  - CSRF protection: token CSRF en header personalizado
  - SameSite=Strict para prevenir ataques cross-site
  - Secure=true en produccion (solo HTTPS)

## DEC-013: Deploy con Docker Compose
- **Fecha**: 2026-02-20
- **Decision**: Docker Compose como entorno de desarrollo Y produccion.
  Todos los servicios en contenedores.
- **Implementacion**:
  ```yaml
  services:
    megaagent:     # Go binary (core)
    postgres:      # Base de datos
    redis:         # Memoria caliente + pub/sub
    frontend:      # React app (nginx en prod)
    # MCP servers se lanzan desde el core Go
  ```
- **Justificacion**: Un solo `docker-compose up` levanta todo.
  Mismo entorno en desarrollo y produccion. Sin "funciona en mi maquina".

## DEC-014: Skills instaladas (12 finales)
- **Fecha**: 2026-02-20
- **Decision**: 12 skills instaladas: golang-pro y react-expert agregadas
  al set original de 10 para cubrir los lenguajes del stack definitivo.
- **Lista completa**: Ver SKILLS.md

## DEC-015: IT Support como agente transversal
- **Fecha**: 2026-02-20
- **Decision**: Agregar agente IT Support que reporta directamente al CEO
  y sirve a todos los departamentos como soporte tecnico.
- **Justificacion**: Ningun departamento cubria soporte tecnico/informatico.
  IT Support es transversal por naturaleza: no pertenece a Admin, RRHH ni Ops,
  sino que los sirve a todos. Reporta al CEO para independencia operativa.

## DEC-016: Training de agentes en 6 capas con versionado
- **Fecha**: 2026-02-20
- **Decision**: El training de cada agente se estructura en 6 capas:
  4 estaticas (identity, knowledge, procedures, hierarchy) +
  2 dinamicas (memory, lessons). Cada version se guarda en training/{rol}/versions/.
- **Justificacion**: Permite rollback si un cambio de training degrada al agente.
  Metricas por version permiten A/B testing. Todo cambio requiere aprobacion CEO.

## DEC-018: Modelos de IA escalonados con upgrade dinamico
- **Fecha**: 2026-02-21
- **Decision**: Cada agente tiene un modelo base (barato/rapido) y puede hacer
  upgrade a un modelo superior segun el tipo de tarea. No todos usan el mismo modelo.
- **Distribucion**:
  - Coordinadores: Haiku base, upgrade a Sonnet para planificacion/analisis
  - Asistentes: Haiku siempre (seguimiento puro)
  - Gerente Ops: Sonnet siempre (es el motor del sistema)
  - Gerente Admin/RRHH: Haiku base, upgrade a Sonnet para decisiones complejas
  - IT Support: Haiku base, upgrade a Sonnet para diagnosticos complejos
  - Ing. Calidad: Haiku base, upgrade a Sonnet para auditorias y analisis
  - CEO: Sonnet base, upgrade a Opus para decisiones criticas/crisis
- **Justificacion**: El 80% del trabajo es seguimiento operativo (Haiku es suficiente).
  Solo se usa modelo superior cuando la tarea lo requiere. Esto reduce costos de
  ~$2,700/mes (todo Opus) a ~$92/mes (escalonado). El upgrade es automatico segun
  el tipo de tarea configurado en models.yaml.
- **Costo estimado**: ~$92/mes para 10+ agentes con uso mixto.

## DEC-017: Sostenibilidad a largo plazo (compresion + RAG + rebuild anual)
- **Fecha**: 2026-02-20
- **Decision**: Tres mecanismos para manejar crecimiento de contexto:
  1. Compresion trimestral (lecciones individuales → patrones consolidados)
  2. RAG para memoria fria (buscar relevante, no cargar todo)
  3. Rebuild anual (reconstruir training desde cero con toda la experiencia)
- **Justificacion**: Sin estos mecanismos, despues de 6-12 meses el sistema
  tendria demasiado contexto acumulado, los prompts serian enormes y costosos,
  y la calidad de respuesta degradaria por exceso de informacion.

## DEC-019: Ingeniero de Calidad como agente transversal
- **Fecha**: 2026-02-21
- **Decision**: Agregar agente Ingeniero de Calidad que reporta al CEO y opera
  todo el SGC basado en ISO 9001. Audita a TODOS los departamentos con
  independencia total. Haiku base, upgrade a Sonnet para auditorias.
- **Justificacion**: El SGC existia como motor tecnico pero no tenia un agente
  dedicado operandolo. El Ingeniero de Calidad es quien crea procedimientos,
  ejecuta auditorias, gestiona no conformidades y propone mejoras. Su independencia
  (reporta directo al CEO) es requisito de ISO 9001 para auditorias imparciales.

## DEC-020: Semaforo de 3 agentes simultaneos maximo
- **Fecha**: 2026-02-21
- **Decision**: Maximo 3 agentes ejecutando llamadas a Claude API al mismo tiempo.
  Los demas esperan en cola con prioridad (CEO > Gerentes > Coordinadores > Asistentes).
- **Justificacion**: Evita rate limits de Anthropic, controla costos (sin picos de
  10 llamadas simultaneas), y es predecible. Si la API falla, solo afecta 3 tareas.

## DEC-021: Resiliencia con reintentos y notificaciones (sin fallback a otro proveedor)
- **Fecha**: 2026-02-21
- **Decision**: Ante fallo de Claude API: reintentos exponenciales (2s, 5s, 10s),
  luego encolar tarea y notificar al admin humano. NO hay fallback a OpenAI/Google.
- **Justificacion**: Los prompts estan diseñados para Claude. Cambiar de modelo
  en caliente cambiaria el comportamiento. Mejor encolar y esperar que degradar
  la calidad. Las tareas no se pierden, se procesan cuando la API vuelve.

## DEC-022: Permisos granulares en 3 niveles
- **Fecha**: 2026-02-21
- **Decision**: Tres niveles de permisos:
  1. Sistema (definido en onboarding, solo admin humano modifica)
  2. Operativo (CEO administra con aprobacion humana)
  3. Automatico (por jerarquia, no se configura)
- **Justificacion**: Equilibra control humano con autonomia del sistema. El admin
  define las reglas base, el CEO las opera, y la jerarquia hace el resto.

## DEC-023: Override humano con 3 modos de operacion
- **Fecha**: 2026-02-21
- **Decision**: Dashboard muestra TODAS las decisiones en tiempo real. Admin puede
  revertir, pausar agentes, o forzar acciones. Tres modos progresivos:
  Supervisado → Semi-autonomo → Autonomo.
- **Justificacion**: El admin empieza supervisando TODO hasta que confia. Va
  soltando control gradualmente. Siempre puede volver a modo supervisado.

## DEC-025: Heartbeat + Ciclo Autonomo
- **Fecha**: 2026-02-21
- **Decision**: Dos mecanismos complementarios:
  1. **Heartbeat (pasivo, cada 30s)**: Cada componente reporta "estoy vivo" con
     estado, tarea actual, RAM, cola y ultimo error. Si no responde en 90s,
     IT Support actua y se notifica al admin.
  2. **Ciclo autonomo (activo, cada 30m)**: Cada agente despierta, revisa su mundo
     (tareas vencidas, carteleras, KPIs, no conformidades) y actua si hay algo
     pendiente. CEO cada 60m. Configurable por agente en heartbeat.yaml.
- **Justificacion**: El heartbeat detecta componentes muertos. El ciclo autonomo
  hace que los agentes sean proactivos sin esperar ordenes. Juntos son el sistema
  nervioso de MegaAgent: el heartbeat es el pulso, el ciclo autonomo es el cerebro
  revisando periodicamente que todo este en orden.

## DEC-024: Onboarding como wizard de configuracion inicial
- **Fecha**: 2026-02-21
- **Decision**: MegaAgent no sabe nada al nacer. Un wizard de onboarding de 6 pasos
  alimenta todo el contexto: empresa, empleados, servicios/clientes, procesos,
  SGC completo (el paso mas denso), y canales/preferencias. El sistema genera
  automaticamente el training de cada agente y toda la configuracion inicial.
- **Justificacion**: Sin onboarding, el sistema no sabe que empresa gestiona, quien
  trabaja ahi, ni que procesos seguir. El paso 5 (SGC) es el mas denso porque
  construye en paralelo todo el sistema de gestion de calidad: politica, mapa de
  procesos, procedimientos, KPIs, riesgos, programa de auditorias y reglas.

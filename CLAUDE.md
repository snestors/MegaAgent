# MegaAgent - Instrucciones del Proyecto

## Que es MegaAgent
Sistema multi-agente de gestion empresarial que replica la estructura organizacional
de una empresa real. Agentes inteligentes con jerarquia (CEO, Gerentes, Asistentes,
Coordinadores) que gestionan, controlan y optimizan operaciones, interactuando
directamente con empleados humanos via WhatsApp, Telegram, Email, Chat Web.

## Documentos del Proyecto
- `VISION.md` - Vision completa: jerarquia, memorias, SGC, reuniones, carteleras
- `ARQUITECTURA.md` - Arquitectura tecnica, componentes, stack, estructura de directorios
- `PATRONES.md` - 11 patrones de diseno inspirados en LangGraph, CrewAI, Swarm, Claude SDK
- `SKILLS.md` - 10 skills instaladas organizadas por componente
- `DECISIONES.md` - Registro de decisiones tomadas durante el desarrollo
- `PROGRESO.md` - Registro cronologico de avances del proyecto

## Stack Tecnologico
- **Core**: Go 1.22+ (binario unico: HTTP, WebSocket, Cron, Bus, Orquestador)
- **API**: Gin o Fiber
- **WebSockets**: gorilla/websocket
- **Cron**: robfig/cron v3
- **LLM**: anthropic-sdk-go (SDK oficial Anthropic)
- **DB**: PostgreSQL (sqlx/GORM) + Redis (go-redis)
- **Auth**: JWT (golang-jwt)
- **MCP nativos**: Go (WhatsApp/whatsmeow, Telegram, Email, Excel/excelize, PDF/maroto)
- **MCP generados**: Python subprocess (tools creados por agentes, python-docx)
- **Frontend**: React
- **Observabilidad**: zerolog/zap + OpenTelemetry
- **Config**: Viper (env + YAML)

## Principio Arquitectonico
> Go es el esqueleto (siempre corriendo, nunca crece en RAM).
> Python es el bisturi (subprocess bajo demanda, muere al terminar).
> React es la cara (dashboard, carteleras).

## Principios de Desarrollo
1. **Sin dependencia de frameworks AI**: Patrones propios inspirados en LangGraph, CrewAI, Swarm, Claude SDK
2. **Go** como lenguaje principal del core
3. **Python** solo como subprocess para tools especificos
4. **PostgreSQL** para memoria tibia y fria, **Redis** para memoria caliente
5. **ISO 9001** como base del SGC
6. **Jerarquia estricta**: CEO > Gerentes > Asistentes > Coordinadores > Empleados
7. **MCP** como protocolo estandar de herramientas

## Patrones Clave (ver PATRONES.md para detalles)
- Grafo de Estado (flujos con condiciones y ciclos)
- Identidad por Rol (rol + objetivo + historia para cada agente)
- Delegacion Jerarquica (superior descompone y delega)
- Handoffs (traspasos de control entre agentes)
- Blackboard (carteleras como pizarras compartidas)
- Pub/Sub (eventos desacoplados)
- Verificacion en Bucle (observar-decidir-ejecutar-verificar-registrar)
- Aislamiento de Contexto (subordinados retornan resumenes, no detalles)
- Rutinas/Procedimientos (SGC en lenguaje natural)
- Mensajeria Estructurada (SOLICITUD, INFORME, CONSULTA, PROPUESTA...)
- Checkpointing (guardar estado para reanudar)

## Estructura de Memorias
- **Caliente** (Redis): urgente, presente, tiempo real
- **Tibia** (PostgreSQL): importante no urgente, semanal/quincenal
- **Fria** (PostgreSQL + archivos): historico, resultados, lecciones aprendidas

## Convenciones
- Codigo en ingles, documentacion en espanol
- Commits descriptivos en espanol
- Estructura Go estandar: cmd/, internal/, mcp/, tools/
- Cada agente tiene su entrenamiento en training/ (versionado)
- Procedimientos SGC en procedures/

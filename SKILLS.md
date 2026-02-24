# MegaAgent - Skills Instaladas

## Resumen

12 skills esenciales instaladas para el desarrollo de MegaAgent.

---

## Skills Instaladas (12)

| # | Skill | Repositorio | Componente MegaAgent |
|---|-------|-------------|---------------------|
| 1 | **golang-pro** | Jeffallan/claude-skills | **Go: lenguaje del core (concurrencia, interfaces, channels)** |
| 2 | **react-expert** | Jeffallan/claude-skills | **React: frontend dashboard y carteleras** |
| 3 | python-performance-optimization | wshobson/agents | Python subprocess: rendimiento en tools |
| 4 | mcp-builder | anthropics/skills | Herramientas custom que los agentes pueden usar (tools) |
| 5 | fastapi-expert | Jeffallan/claude-skills | Referencia de API design (patrones aplican a Go) |
| 6 | architecture-designer | Jeffallan/claude-skills | Arquitectura del orquestador y agentes |
| 7 | websocket-engineer | Jeffallan/claude-skills | Comunicacion tiempo real: carteleras, chat web, bus |
| 8 | quality-documentation-manager | alirezarezvani/claude-skills | SGC ISO 9001: procedimientos, auditorias, registros |
| 9 | risk-management-specialist | alirezarezvani/claude-skills | Gestion de riesgos y no conformidades |
| 8 | frontend-design | anthropics/skills | Dashboard de carteleras y tableros |
| 9 | context-engineering | mrgoonie/claudekit-skills | Sistema de memorias 3 niveles, aislamiento de contexto |
| 10 | backend-development | mrgoonie/claudekit-skills | Bus de eventos pub/sub, Redis Streams, CQRS/Saga |

---

## Mapa: Skill --> Componente

```
MegaAgent
|
+-- Orquestador ............. architecture-designer
|
+-- Motor Backend ........... python-performance-optimization, fastapi-expert,
|                             backend-development
|
+-- Sistema de Memorias ..... context-engineering
|
+-- Bus de Comunicacion ..... websocket-engineer, backend-development
|
+-- Carteleras/Dashboard .... frontend-design, websocket-engineer
|
+-- SGC (ISO 9001) ......... quality-documentation-manager, risk-management-specialist
|
+-- Herramientas/Tools ...... mcp-builder
|
+-- Arquitectura Global ..... architecture-designer
```

---

## Comandos de Instalacion (referencia)

```bash
npx skills add https://github.com/wshobson/agents --skill python-performance-optimization -y
npx skills add https://github.com/anthropics/skills --skill mcp-builder -y
npx skills add https://github.com/Jeffallan/claude-skills --skill fastapi-expert -y
npx skills add https://github.com/Jeffallan/claude-skills --skill architecture-designer -y
npx skills add https://github.com/Jeffallan/claude-skills --skill websocket-engineer -y
npx skills add https://github.com/alirezarezvani/claude-skills --skill quality-documentation-manager -y
npx skills add https://github.com/alirezarezvani/claude-skills --skill risk-management-specialist -y
npx skills add https://github.com/anthropics/skills --skill frontend-design -y
npx skills add https://github.com/mrgoonie/claudekit-skills --skill context-engineering -y
npx skills add https://github.com/mrgoonie/claudekit-skills --skill backend-development -y
```

---

## Fuentes

- https://skills.sh
- https://github.com/anthropics/skills
- https://github.com/alirezarezvani/claude-skills
- https://github.com/wshobson/agents
- https://github.com/mrgoonie/claudekit-skills
- https://github.com/Jeffallan/claude-skills

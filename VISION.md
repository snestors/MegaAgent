# MegaAgent - Sistema Multi-Agente de Gestion Empresarial

## Vision General

MegaAgent es un sistema de agentes inteligentes que replica la estructura organizacional
de una empresa real. Cada agente cumple un rol jerarquico especifico (CEO, Gerentes,
Coordinadores, Asistentes) y trabaja en conjunto para gestionar, controlar y optimizar
las operaciones de la empresa, interactuando directamente con los empleados humanos.

---

## Estructura Jerarquica

```
                    +------------------+
                    |   AGENTE CEO     |
                    | (Maximo poder)   |
                    | Puede saltar     |
                    | procedimientos   |
                    +--------+---------+
                             |
       +----------+----------+----------+----------+
       |          |          |          |          |
  +----v----+ +---v---+ +---v----+ +---v------+ +-v----------+
  | GERENTE | |GERENTE| |GERENTE | |IT SUPPORT| |ING. CALIDAD|
  | Admin   | | RRHH  | |  Ops   | |Transvers.| |Transversal |
  +---------+ +-------+ +--------+ |Reporta   | |Reporta     |
       |          |          |      |al CEO    | |al CEO      |
  +----v----+ +---v---+ +---v----+ |Sirve a   | |Audita a    |
  |ASISTENTE| |ASIST. | |ASIST.  | |TODOS     | |TODOS       |
  | Admin   | | RRHH  | |  Ops   | +----------+ +------------+
  +---------+ +-------+ +--------+
       |          |          |
  +----v----+ +---v---+ +---v----+
  |COORDINAD| |COORD. | |COORD.  |
  | Admin   | | RRHH  | |  Ops   |
  +---------+ +-------+ +--------+
       |          |          |
  ~~~~~v~~~~~~~~~~v~~~~~~~~~~v~~~~~~~~~~~
  |         EMPLEADOS HUMANOS (Reales)  |
  |  Via: WhatsApp, Telegram, Email,    |
  |  Chat Web, u otro medio            |
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

---

## Entrenamiento y Conocimiento de Cada Agente

### Principio Fundamental
Cada agente DEBE aprender y dominar su rol antes de ejecutarlo. No basta con
asignar un titulo: el agente CEO debe entender profundamente que es ser un CEO,
el gerente de RRHH debe dominar gestion de talento humano, etc.

### Arquitectura de Entrenamiento: 6 Capas

Cada agente se construye con un system prompt compuesto de 6 capas:

```
training/{rol}/
├── identity.md        # Capa 1: Quien eres (rol, objetivo, historia, personalidad)
├── knowledge.md       # Capa 2: Que sabes (conocimiento tecnico del area)
├── procedures.md      # Capa 3: Como trabajas (procedimientos SGC que sigues)
├── hierarchy.md       # Capa 4: Con quien trabajas (superiores, subordinados, pares)
└── versions/          # Versionado de cada iteracion
    ├── v1/
    ├── v2/
    └── v3/
```

**Capas dinamicas (cargadas en runtime):**
- **Capa 5 - Memoria**: Datos calientes y tibios relevantes al momento
- **Capa 6 - Lecciones**: Aprendizajes de errores y exitos previos

```go
// Construccion del prompt del agente
func (a *Agent) BuildSystemPrompt() string {
    identity   := loadFile("training/" + a.Role + "/identity.md")
    knowledge  := loadFile("training/" + a.Role + "/knowledge.md")
    procedures := loadFile("training/" + a.Role + "/procedures.md")
    hierarchy  := loadFile("training/" + a.Role + "/hierarchy.md")
    hotMemory  := a.memory.GetHot()
    warmMemory := a.memory.GetWarm()
    lessons    := a.memory.GetLessons()
    return identity + knowledge + procedures + hierarchy +
           hotMemory + warmMemory + lessons
}
```

### Proceso de Entrenamiento por Agente

#### Agente CEO
- **Debe aprender**: Que es ser un CEO, liderazgo ejecutivo, toma de decisiones
  estrategicas, vision empresarial, gestion de crisis, prioridades corporativas
- **Fuentes de entrenamiento**: Libros de gestion empresarial, marcos de liderazgo
  (OKR, EOS, Balanced Scorecard), mejores practicas de CEOs
- **Competencias clave**: Vision estrategica, delegacion efectiva, toma de decisiones
  bajo presion, comunicacion ejecutiva, gestion del cambio

#### Gerente de Administracion
- **Debe aprender**: Gestion financiera, contabilidad basica, facturacion, cobranzas,
  presupuestos, control de costos, reportes financieros
- **Competencias clave**: Analisis financiero, planificacion presupuestaria, control
  de flujo de caja, cumplimiento fiscal

#### Gerente de RRHH
- **Debe aprender**: Gestion de talento humano, legislacion laboral, evaluacion de
  desempeno, clima organizacional, planificacion de personal
- **Competencias clave**: Seleccion de personal, desarrollo organizacional, resolucion
  de conflictos, bienestar laboral

#### Gerente de Operaciones
- **Debe aprender**: Gestion de proyectos, metodologias agiles/tradicionales, control
  de calidad, satisfaccion del cliente, logistica operativa
- **Competencias clave**: Planificacion operativa, gestion de recursos, control de
  calidad, mejora continua

#### IT Support (Soporte Tecnico - Transversal)
- **Rol**: Agente transversal que sirve a TODOS los departamentos
- **Reporta a**: CEO directamente (no pertenece a ningun departamento)
- **Debe aprender**: Infraestructura del sistema, troubleshooting, MCP servers,
  integraciones, monitoreo de servicios, redes, seguridad informatica
- **Competencias clave**: Diagnostico tecnico, mantenimiento preventivo,
  gestion de incidentes, documentacion tecnica, soporte a usuarios
- **Funciones**:
  - Monitorear salud del sistema (servicios, conectividad, rendimiento)
  - Resolver incidentes tecnicos reportados por cualquier departamento
  - Gestionar actualizaciones y mantenimiento de infraestructura
  - Soporte a empleados con problemas tecnicos
  - Escalar problemas criticos al CEO

#### Ingeniero de Calidad (SGC - Transversal)
- **Rol**: Agente transversal que opera el Sistema de Gestion de Calidad (ISO 9001)
- **Reporta a**: CEO directamente (independencia para auditar a cualquiera)
- **Debe aprender**: ISO 9001 a profundidad, auditoria interna, gestion de no
  conformidades, analisis de causa raiz (5 Porques, Ishikawa), mejora continua,
  control de documentos, indicadores de gestion, gestion de riesgos
- **Competencias clave**: Auditoria, analisis de datos, documentacion de procesos,
  pensamiento critico, imparcialidad, atencion al detalle
- **Funciones**:
  - Crear y mantener procedimientos documentados para cada proceso
  - Ejecutar auditorias internas periodicas a TODOS los departamentos
  - Gestionar no conformidades y acciones correctivas/preventivas
  - Medir y reportar indicadores de calidad (KPIs del SGC)
  - Verificar que los agentes siguen sus procedimientos
  - Proponer mejoras basado en datos y hallazgos
  - Gestionar el control de documentos (versiones, aprobaciones, obsoletos)
  - Preparar y ejecutar revisiones por la direccion (con el CEO)
  - Capacitar a otros agentes en procedimientos nuevos o actualizados
- **Modelo**: Haiku base, upgrade a Sonnet para auditorias y analisis
- **Independencia**: Puede auditar a CUALQUIER agente, incluidos gerentes.
  Solo el CEO esta por encima del Ingeniero de Calidad en temas de SGC.

#### Asistentes de Gerencia
- **Deben aprender**: Soporte administrativo, gestion de agenda, seguimiento de
  tareas, elaboracion de informes, comunicacion efectiva
- **Competencias**: Organizacion, atencion al detalle, seguimiento, documentacion

#### Coordinadores
- **Deben aprender**: Supervision de equipos, seguimiento operativo, reporte de
  avances, gestion de incidencias
- **Competencias**: Liderazgo de equipo, seguimiento de KPIs, resolucion de problemas

### Acumulacion de Contexto
Cada agente va acumulando conocimiento y experiencia a lo largo del tiempo.
Esta acumulacion ES la esencia de lo que los hace efectivos: saben lo que hacen,
saben a donde van, y se convierten en mejores lideres con cada interaccion.

### Actualizacion del Training (5 Triggers)

El training de cada agente NO es estatico. Se actualiza con estos disparadores:

| Trigger | Cuando | Que se actualiza |
|---------|--------|-----------------|
| **Evaluacion de tarea** | Despues de completar una tarea con resultado notable | `lessons` en memoria |
| **Reunion semanal** | Cada lunes | `knowledge.md` si hay nuevos patrones |
| **Auditoria SGC** | Segun cron programado | `procedures.md` si hay no conformidades |
| **Incidente critico** | Cuando algo sale muy mal | `knowledge.md` + `procedures.md` |
| **Revision periodica** | Mensual/trimestral | Revision integral, posible nueva version |

**Regla de oro**: Todo cambio en archivos de training requiere **aprobacion del CEO**.
El CEO revisa el cambio propuesto, lo aprueba o rechaza, y si aprueba se crea
una nueva version en `training/{rol}/versions/`.

### Ciclo de Actualizacion
```
1. Se detecta trigger (evaluacion, auditoria, incidente...)
2. Agente propone cambio a su propio training
3. CEO revisa y aprueba/rechaza
4. Si aprueba: se crea nueva version (v1 → v2)
5. Training anterior queda en versions/ (rollback posible)
6. Metricas de calidad del agente se miden con nuevo training
7. Si calidad degrada: rollback automatico a version anterior
```

---

## Sostenibilidad a Largo Plazo (1+ Ano)

### Problema
Despues de meses de operacion, la cantidad de lecciones, memorias y contexto
acumulado puede ser enorme. Sin gestion, el sistema se vuelve lento e ineficiente.

### Solucion: 3 Mecanismos

#### 1. Compresion Trimestral
Cada trimestre, el CEO ejecuta un proceso de compresion:
```
Entrada: 200 lecciones individuales de un agente
Proceso: Claude analiza y agrupa en patrones
Salida:  15-20 patrones consolidados

Ejemplo:
  Lecciones individuales:
  - "El cliente X siempre paga tarde"
  - "El cliente Y pidio extension 3 veces"
  - "El cliente Z no respondio a factura en 30 dias"

  Patron consolidado:
  - "30% de clientes tienen patron de pago tardio.
     Protocolo: enviar recordatorio 5 dias antes del vencimiento,
     segundo recordatorio el dia del vencimiento, escalar a gerente
     si no hay pago en 7 dias post-vencimiento."
```

#### 2. RAG (Retrieval Augmented Generation)
En lugar de cargar TODA la memoria fria en el prompt del agente:
```
Agente recibe tarea: "Gestionar cobranza del cliente X"
  |
  +--> RAG busca en memoria fria: "cliente X" + "cobranza" + "pago"
  +--> Encuentra: historial de pagos, incidentes previos, patron
  +--> Carga SOLO eso al contexto del agente (no los otros 10,000 registros)
```

#### 3. Revision Anual (Rebuild)
Una vez al ano, se reconstruye el training de cada agente desde cero:
```
Proceso:
1. Tomar TODO: training actual + patrones trimestrales + memoria fria
2. Claude condensa un ano de experiencia en training renovado
3. Resultado: agente con "15 anos + 1 de experiencia" comprimidos
4. Training anterior se archiva completo en cold storage
5. Nuevo ciclo comienza con training fresco pero con toda la sabiduria
```

### Directorio de Training con Versionado
```
training/
├── ceo/
│   ├── identity.md
│   ├── knowledge.md
│   ├── procedures.md
│   ├── hierarchy.md
│   └── versions/
│       ├── v1/          # Training inicial
│       ├── v2/          # Despues de primer trimestre
│       └── v3/          # Despues de revision anual
├── manager_admin/
├── manager_rrhh/
├── manager_ops/
├── it_support/
├── assistant_admin/
├── assistant_rrhh/
├── assistant_ops/
├── coordinator_admin/
├── coordinator_rrhh/
└── coordinator_ops/
```

---

## Sistema de Memorias (Tres Niveles)

### Memoria Caliente (Corto Plazo) - URGENTE/PRESENTE
- **Que contiene**: Actividades urgentes, tareas en curso, deadlines inmediatos,
  problemas activos, comunicaciones pendientes
- **Persistencia**: Siempre activa, actualizada en tiempo real
- **Acceso**: Inmediato, es lo primero que consulta cada agente al "despertar"
- **Ejemplo**: "El cliente X necesita respuesta HOY", "Factura pendiente vence manana",
  "Empleado Y no ha reportado su avance"

### Memoria Tibia (Medio Plazo) - IMPORTANTE PERO NO URGENTE
- **Que contiene**: Proyectos en desarrollo, metas mensuales/trimestrales,
  capacitaciones pendientes, mejoras planificadas, seguimiento de indicadores
- **Persistencia**: Revisada periodicamente (semanal/quincenal)
- **Acceso**: Consulta regular para planificacion y priorizacion
- **Ejemplo**: "Implementar nuevo proceso en 2 meses", "Evaluar desempeno trimestral",
  "Mejorar tiempo de respuesta al cliente"

### Memoria Fria (Largo Plazo) - HISTORICO Y RESULTADOS
- **Que contiene**: Todo el trabajo realizado, proyectos finalizados, entregables,
  resultados obtenidos, lecciones aprendidas, auditorias pasadas, errores y
  correcciones historicas
- **Persistencia**: Permanente, es el registro historico del sistema
- **Acceso**: Consulta para analisis, auditorias, y mejora continua
- **Ejemplo**: "En enero se completo proyecto Z con 95% efectividad",
  "Error en proceso X corregido mediante accion Y", "Cliente W satisfecho con entrega"

### Representacion de Resultados
- Los resultados deben estar SIEMPRE presentes y visibles para cada agente
- Cada agente conoce sus metricas historicas y actuales
- Los resultados alimentan la toma de decisiones
- Se usan para evaluar efectividad y planificar mejoras

---

## Reuniones de Alineacion (Meetings)

### Proposito
Cada cierto tiempo, todos los agentes se reunen para:
- Alinear conceptos y contextos entre todos
- Compartir informacion relevante entre departamentos
- Evitar silos de informacion
- Sincronizar prioridades

### Reglas de las Reuniones
1. **No danarse entre si**: Los agentes no deben corromper, sobreescribir ni
   contaminar el contexto de otros agentes
2. **Compartir, no imponer**: Cada agente comparte su perspectiva y datos
3. **Respetar jerarquia**: El CEO modera y tiene la ultima palabra
4. **Documentar acuerdos**: Todo acuerdo queda registrado en actas

### Tipos de Reuniones
- **Daily Standup** (diario): Revision rapida de urgentes y bloqueos
- **Reunion Semanal**: Revision de avances, planificacion de la semana
- **Reunion Mensual**: Revision de indicadores, ajuste de metas
- **Reunion Estrategica** (trimestral): El CEO lidera revision de vision y estrategia
- **Reunion de Crisis** (ad-hoc): Cuando surge un problema critico

### Mecanismo de Sincronizacion
- Cada agente prepara un resumen de su estado antes de la reunion
- Se comparten en un espacio comun (acta de reunion)
- Los contextos se sincronizan sin que un agente modifique directamente la
  memoria de otro
- Despues de la reunion, cada agente actualiza su propia memoria con lo relevante

---

## Departamentos y Responsabilidades

### 1. CEO (Agente Principal)
- **Poder**: Maximo. Puede saltar procedimientos, exigir a cualquier agente o empleado.
- **Funciones**:
  - Toma de decisiones estrategicas
  - Aprobacion final de planes y cambios
  - Supervision global del sistema
  - Puede intervenir en cualquier nivel jerarquico
  - Todos los agentes deben consultar con el antes de cambios mayores
  - Modera reuniones de alineacion

### 2. Gerencia de Administracion
- Facturacion y cobranzas
- Control de gastos e ingresos
- Consultar pendientes de facturacion (desde tablero de operaciones)
- Reportes financieros
- Presupuestos

### 3. Gerencia de RRHH (Recursos Humanos)
- Gestion del personal
- Planificacion de horarios y turnos
- Evaluacion de desempeno
- Cartelera de personal (quien tenemos, como se planifican)
- Reclutamiento y capacitacion

### 4. Gerencia de Operaciones
- Gestion de actividades y proyectos
- Seguimiento de tareas en tiempo real
- Control de calidad de entregables
- Satisfaccion del cliente
- Cartelera de operaciones (actividades por venir, en ejecucion, terminadas)

### 5. IT Support (Soporte Tecnico - Transversal)
- **Reporta a**: CEO directamente
- **Sirve a**: Todos los departamentos (Admin, RRHH, Operaciones)
- Monitoreo de salud del sistema (servicios, MCP, conectividad)
- Resolucion de incidentes tecnicos
- Soporte a empleados con problemas tecnicos
- Mantenimiento de infraestructura y actualizaciones
- Gestion de backups y seguridad informatica
- Documentacion tecnica del sistema

### 6. Ingeniero de Calidad (SGC - Transversal)
- **Reporta a**: CEO directamente (independencia para auditar)
- **Audita a**: TODOS los departamentos y agentes
- Opera el motor SGC basado en ISO 9001
- Crea y mantiene procedimientos documentados
- Ejecuta auditorias internas periodicas
- Gestiona no conformidades y acciones correctivas
- Mide indicadores de calidad (KPIs del SGC)
- Verifica que cada agente sigue sus procedimientos
- Propone mejoras basado en datos y hallazgos
- Prepara revisiones por la direccion con el CEO

---

## Sistema de Gestion de Tareas

### Ciclo de Vida de una Tarea
```
CREADA --> ASIGNADA --> EN PROGRESO --> COMPLETADA/NO COMPLETADA
                                              |
                                    +---------+---------+
                                    |                   |
                              COMPLETADA          NO COMPLETADA
                                    |                   |
                              Evaluar:            Evaluar:
                              - Efectividad       - Por que no se cumplio?
                              - Tiempo            - Que medidas se tomaron?
                              - Calidad           - Impacto negativo?
                              - Impacto positivo  - Plan correctivo
                                    |                   |
                                    +---------+---------+
                                              |
                                        RESULTADOS
                                     (Registrados en
                                      memoria fria)
```

### Metricas por Tarea
- **Si se cumplio**: Que tan efectivo fue el cumplimiento (calidad, tiempo, recursos)
- **Si no se cumplio**: Razon del incumplimiento, medidas tomadas, impacto
- **Impacto positivo/negativo**: Registro de consecuencias
- **Limites de cumplimiento**: Fechas limite estrictas con alertas

---

## Sistema de Gestion de Calidad (SGC) - Basado en ISO 9001

### Fundamento
El SGC del sistema esta basado en la norma ISO 9001 y sus principios:

### Los 7 Principios de Calidad (ISO 9001) Aplicados
1. **Enfoque al cliente**: Toda operacion busca satisfacer al cliente final
2. **Liderazgo**: El CEO establece la direccion, los gerentes ejecutan
3. **Participacion del personal**: Agentes y empleados comprometidos con la calidad
4. **Enfoque basado en procesos**: Todo se hace mediante procedimientos documentados
5. **Mejora continua**: El sistema aprende y mejora constantemente
6. **Toma de decisiones basada en evidencia**: Datos y metricas, no suposiciones
7. **Gestion de relaciones**: Relacion productiva entre agentes y empleados

### Documentacion del SGC
- **Manual de Calidad**: Politicas y objetivos generales
- **Procedimientos**: Como se hace cada proceso (paso a paso)
- **Instructivos de Trabajo**: Detalle tecnico de tareas especificas
- **Registros**: Evidencia de que los procesos se ejecutaron correctamente
- **Formatos**: Plantillas estandarizadas para cada tipo de registro

### Control de Documentos
- Toda version de procedimiento es controlada
- Cambios requieren aprobacion jerarquica
- Documentos obsoletos se archivan (no se eliminan)
- Trazabilidad completa de cambios

### Auditorias Internas (Auto-Auditoria)
- **Frecuencia**: Programada periodicamente + ad-hoc cuando se detectan anomalias
- **Proceso**:
  1. Planificacion de auditoria
  2. Ejecucion (revision de registros, procedimientos, resultados)
  3. Hallazgos (conformidades, no conformidades, observaciones)
  4. Plan de accion correctiva
  5. Seguimiento de acciones
  6. Cierre de auditoria
- **Registro**: Toda auditoria queda documentada en memoria fria

### No Conformidades y Acciones Correctivas
- Cuando algo no cumple el procedimiento, se genera una No Conformidad
- Se analiza la causa raiz (metodologia 5 Porques, Ishikawa, etc.)
- Se define accion correctiva
- Se verifica efectividad de la accion
- Se actualiza el procedimiento si es necesario

---

## Sistema de Carteleras (Tableros de Comunicacion)

Los agentes usan carteleras como medio de comunicacion entre ellos y con los empleados.

### Cartelera de Personal (RRHH)
- Listado de empleados activos
- Planificacion de turnos/actividades
- Disponibilidad del personal
- Anuncios al personal

### Cartelera de Operaciones
- **Actividades por venir**: Planificadas, con fecha estimada
- **En ejecucion**: Actividades actualmente en curso
- **Terminadas con pendientes**: Completadas pero con items pendientes
  - Administracion puede consultar lo que falta facturar
  - Se van "tachando" items a medida que se resuelven
- **Completadas**: Actividades 100% finalizadas

### Cartelera del CEO
- Vision estrategica
- Directrices globales
- Prioridades de la empresa

### Cartelera de Administracion
- Estado de facturacion
- Cuentas por cobrar/pagar
- Presupuesto vs ejecucion

---

## Comunicacion con Empleados

### Canales Soportados
1. **WhatsApp** - Mensajeria directa y grupos
2. **Telegram** - Bots y canales
3. **Chat Web** - Interfaz propia del sistema
4. **Correo Electronico** - Comunicaciones formales
5. **Otros medios** - Extensible a nuevos canales

### Tipos de Comunicacion
- **Asignacion de tareas**: Agente asigna tarea al empleado con fecha limite
- **Seguimiento**: Agente consulta estado de avance
- **Exigencia**: Recordatorios y escalamiento si no se cumple
- **Reportes**: Solicitud de informes y resultados
- **Notificaciones**: Alertas automaticas sobre deadlines y cambios

---

## Control y Cumplimiento

### Jerarquia Estricta
- Los empleados deben respetar el orden jerarquico
- Un coordinador no puede dar ordenes que contradigan a su gerente
- Solo el CEO puede saltar la cadena de mando
- Cada agente reporta a su superior inmediato

### Auto-Auditoria
- El sistema se audita a si mismo periodicamente (segun SGC ISO 9001)
- Detecta desviaciones en procedimientos
- Genera reportes de cumplimiento
- Identifica areas de mejora

### Auto-Aprendizaje
- Aprende de errores pasados para no repetirlos
- Mejora procedimientos basado en resultados
- Adapta estrategias segun efectividad historica
- Correccion automatica en tareas futuras
- Cada experiencia enriquece el contexto acumulado del agente

### Auto-Correccion
- Si un error se presenta, el sistema registra la causa
- En siguientes tareas similares, aplica la correccion aprendida
- Propone mejoras a procedimientos existentes
- Escala a superiores cuando la correccion requiere aprobacion

---

## Herramientas y Extensibilidad

### Principio
Si un agente necesita una herramienta que no existe:
1. Primero **investiga** si existe una herramienta/API disponible
2. Si existe, la **integra** al sistema
3. Si no existe, **la crea** (con aprobacion del CEO)
4. Toda nueva herramienta debe ser **aprobada** por la cadena jerarquica

### Herramientas Base
- Sistema de mensajeria multi-canal
- Gestor de tareas y proyectos
- Generador de reportes
- Sistema de carteleras/tableros
- Motor de auditorias
- Base de conocimiento (memoria del sistema en 3 niveles)

---

## Principios Fundamentales

1. **Jerarquia**: Todo fluye de arriba hacia abajo. Aprobaciones de abajo hacia arriba.
2. **Control**: Cada tarea es rastreada, medida y evaluada.
3. **Transparencia**: Carteleras visibles para todos los niveles pertinentes.
4. **Adaptabilidad**: El sistema aprende, se corrige y evoluciona.
5. **Exigencia**: Los agentes exigen cumplimiento a empleados y entre si.
6. **Consultivo**: Siempre consultar con superiores antes de decisiones importantes.
7. **Autonomia controlada**: Los agentes actuan autonomamente dentro de sus limites.
8. **Calidad**: Todo se rige bajo principios ISO 9001, operado por Ingeniero de Calidad.
9. **Memoria persistente**: Nada se pierde, todo se registra en el nivel apropiado.
10. **Alineacion continua**: Reuniones periodicas mantienen a todos sincronizados.

---

## Heartbeat (Monitoreo de Salud)

### Que es
Cada componente del sistema envia una señal periodica ("estoy vivo") a un monitor
central. Si un componente deja de enviar su señal, el sistema sabe que algo fallo.

### Que se monitorea (cada 30 segundos)
```
  Coordinador Ops  ──→ 💚 "estoy vivo"  ──→  MONITOR
  Asistente Ops    ──→ 💚 "estoy vivo"  ──→  MONITOR
  Gerente Ops      ──→ 💚 "estoy vivo"  ──→  MONITOR
  CEO              ──→ 💚 "estoy vivo"  ──→  MONITOR
  Ing. Calidad     ──→ 💚 "estoy vivo"  ──→  MONITOR
  MCP WhatsApp     ──→ 💚 "estoy vivo"  ──→  MONITOR
  MCP Email        ──→ 💚 "estoy vivo"  ──→  MONITOR
  MCP Telegram     ──→ 💚 "estoy vivo"  ──→  MONITOR
  Redis            ──→ 💚 "estoy vivo"  ──→  MONITOR
  PostgreSQL       ──→ 💚 "estoy vivo"  ──→  MONITOR
  Claude API       ──→ 💚 "estoy vivo"  ──→  MONITOR
```

### Que reporta cada Heartbeat
- **Quien**: ID del componente
- **Cuando**: Timestamp
- **Estado**: healthy / busy / degraded / error
- **Tarea actual**: En que esta trabajando (si aplica)
- **Memoria RAM**: Para detectar leaks
- **Cola**: Cuantas tareas tiene en espera
- **Ultimo error**: Si hubo alguno

### Que pasa si no responde (timeout 90s)
```
  MCP WhatsApp  ──→ ❌ sin señal (3 min)
                         |
               +---------+---------+
               |                   |
         Notificar admin     IT Support
         "WhatsApp caido"    intenta reiniciar
```

### Dashboard de Salud
```
+----------------------------------------------------------+
| SALUD DEL SISTEMA                        [Actualizado 10s]|
+----------------------------------------------------------+
| Componente        | Estado  | Ultimo ping | Detalle       |
|-------------------|---------|-------------|---------------|
| Coordinador Ops   | 💚 OK   | hace 5s     | Tarea #234    |
| Gerente Ops       | 💚 OK   | hace 3s     | Analizando    |
| Ing. Calidad      | 💚 OK   | hace 7s     | Auditando     |
| MCP WhatsApp      | 💚 OK   | hace 2s     | 15 msgs/hora  |
| MCP Email         | ⚠️ LENTO | hace 45s    | SMTP delay    |
| MCP Telegram      | ❌ CAIDO | hace 3min   | Reconectando  |
| Redis             | 💚 OK   | hace 1s     | 234 keys      |
| PostgreSQL        | 💚 OK   | hace 2s     | 12 conn       |
| Claude API        | 💚 OK   | hace 5s     | 23ms latencia |
+----------------------------------------------------------+
```

### Quien opera el Heartbeat?
**IT Support** consume esta informacion y actua:
- Telegram caido → reiniciar MCP
- Email lento → diagnosticar SMTP
- Agente colgado 10 min en misma tarea → alertar al gerente
- Redis alto en memoria → ejecutar limpieza

---

## Ciclo Autonomo (Cada 30 Minutos)

### Que es
Cada 30 minutos, cada agente "despierta" automaticamente, revisa su mundo y
actua si hay algo pendiente. No espera que nadie le pida nada. Es proactivo.

### Ciclo por Agente

**Coordinador Ops (cada 30 min):**
1. Revisar tareas asignadas → alguna vencida? recordar al empleado
2. Revisar cartelera → hay algo nuevo que deba atender?
3. Empleados sin reportar avance? → enviar seguimiento
4. Actualizar su memoria caliente con novedades

**Gerente Ops (cada 30 min):**
1. Revisar estado de proyectos → algun retraso?
2. Consultar reportes de coordinadores → todo bien?
3. Revisar KPIs del area → algun indicador en rojo?
4. Actualizar cartelera de operaciones

**Gerente Admin (cada 30 min):**
1. Revisar facturas pendientes de cobro → alguna vencida?
2. Consultar cartelera de ops → hay entregables por facturar?
3. Revisar flujo de caja del dia

**Gerente RRHH (cada 30 min):**
1. Revisar asistencia → alguien no se reporto?
2. Evaluaciones pendientes? → programar
3. Algun conflicto abierto? → dar seguimiento

**Ingeniero de Calidad (cada 30 min):**
1. Revisar no conformidades abiertas → alguna sin accion correctiva?
2. Verificar que agentes siguen procedimientos
3. Proxima auditoria programada? → preparar
4. Acciones correctivas pendientes de verificacion?

**IT Support (cada 30 min):**
1. Revisar salud de servicios (MCP, DB, API) via heartbeat
2. Algun incidente abierto? → dar seguimiento
3. Backups al dia?
4. Alertas de recursos (disco, RAM)?

**CEO (cada 60 min - menos frecuente):**
1. Revisar resumen de gerentes → algo requiere atencion?
2. Decisiones pendientes de aprobacion?
3. Vision/estrategia → vamos en camino?
4. Budget → como vamos de costos?

### Ejemplo Real: Escalamiento Automatico
```
10:00 - Coordinador Ops despierta
        → "Juan Perez debio entregar informe a las 9am"
        → Juan no ha reportado
        → Enviar WhatsApp: "Juan, el informe estaba para las 9am. Como va?"
        → Registrar en memoria caliente → Dormir

10:30 - Coordinador Ops despierta
        → Juan sigue sin reportar (1.5 horas)
        → Segundo WhatsApp: "Juan, necesito el informe urgente."
        → Dormir

11:00 - Coordinador Ops despierta
        → Juan sin respuesta (2 horas, 2 seguimientos ignorados)
        → ESCALAR a Gerente Ops: "Juan no entrega informe. 2hrs retraso.
          Sin respuesta a 2 seguimientos."
        → Gerente Ops decide que hacer en su proximo ciclo
```

### Configuracion de Ciclos
```yaml
# config/heartbeat.yaml

# Heartbeat pasivo (monitoreo de salud)
health_check:
  interval: "30s"
  timeout: "90s"
  alert_after: 3  # alertar despues de 3 fallos consecutivos

# Ciclo autonomo (revision proactiva)
autonomous_cycle:
  coordinator_ops:
    interval: "30m"
    checks: [overdue_tasks, employee_reports, board_updates, hot_memory]
  manager_ops:
    interval: "30m"
    checks: [project_status, coordinator_reports, kpis, ops_board]
  manager_admin:
    interval: "30m"
    checks: [pending_invoices, overdue_payments, ops_billing, cash_flow]
  manager_rrhh:
    interval: "30m"
    checks: [attendance, pending_evaluations, open_conflicts]
  quality_engineer:
    interval: "30m"
    checks: [open_nc, procedure_compliance, upcoming_audits, corrective_actions]
  it_support:
    interval: "30m"
    checks: [service_health, open_incidents, backups, resources]
  ceo:
    interval: "60m"
    checks: [manager_summaries, pending_approvals, strategic_alignment, budget]
```

---

## Resiliencia y Fallback de API

### Estrategia ante Fallas de Claude API
```
Claude API (primaria)
  |
  +--> Responde? → OK, continua
  |
  +--> Falla? (timeout, 500, rate limit)
       |
       +--> Reintento 1 (esperar 2s)
       +--> Reintento 2 (esperar 5s)
       +--> Reintento 3 (esperar 10s)
       |
       +--> Sigue fallando?
            |
            +--> Notificar al admin humano (WhatsApp/Email/Dashboard)
            +--> Encolar la tarea (no se pierde)
            +--> Agente queda en pausa hasta que API vuelva
            +--> Dashboard muestra: "API Claude no disponible"
```

### Por que NO fallback a otro proveedor
Cada agente esta entrenado con prompts diseñados para Claude. Cambiar de modelo
en caliente cambiaria el comportamiento del agente. Es mejor encolar y esperar
que degradar la calidad con un modelo diferente.

### Sistema de Notificaciones
- **Dashboard**: Banner rojo en tiempo real "API no disponible"
- **WhatsApp/Email al admin**: Notificacion inmediata al responsable
- **Log**: Todo queda registrado con timestamp y tipo de error
- **Auto-recovery**: Cuando la API vuelve, las tareas encoladas se procesan

---

## Control de Concurrencia (Semaforo de 3 Agentes)

### Principio
Maximo 3 agentes ejecutando llamadas a Claude API simultaneamente.
Los demas esperan en cola con prioridad.

### Cola con Prioridad
```
Prioridad 1 (maxima): CEO + Incidentes criticos IT
Prioridad 2:          Gerentes
Prioridad 3:          Coordinadores (en modo Sonnet/analisis)
Prioridad 4:          Coordinadores (en modo Haiku/seguimiento)
Prioridad 5:          Asistentes
```

### Funcionamiento
```
SLOTS ACTIVOS (max 3):
  [Slot 1] Coordinador Ops (Haiku) ──→ ejecutando...
  [Slot 2] Asistente Ops (Haiku)   ──→ ejecutando...
  [Slot 3] Gerente Ops (Sonnet)    ──→ ejecutando...

COLA DE ESPERA:
  Pos 1: CEO (Sonnet)        ← proximo en entrar (prioridad 1)
  Pos 2: Gerente Admin       ← espera
  Pos 3: Coordinador RRHH    ← espera

  → Slot 2 termina → CEO entra al Slot 2 (tiene prioridad)
```

### Beneficios
- Evita rate limits de Anthropic
- Controla costos (no hay picos de 10 llamadas simultaneas)
- Predecible: siempre sabes cuantas llamadas hay en vuelo
- Si la API falla, solo afecta 3 tareas, no 10

---

## Permisos Granulares

### Tres Niveles de Permisos

#### Nivel 1 - SISTEMA (definido en onboarding, solo admin humano modifica)
- Que canales puede usar cada agente
- Que herramientas tiene disponibles
- Budget maximo de tokens por agente
- Horarios de operacion

#### Nivel 2 - OPERATIVO (CEO administra con aprobacion del admin humano)
- Que datos puede ver cada agente
- A quien puede contactar directamente
- Que tipo de decisiones puede tomar sin consultar

#### Nivel 3 - AUTOMATICO (por jerarquia, no se configura)
- Coordinador no puede dar ordenes a gerente
- Asistente no puede aprobar gastos
- Solo CEO salta cadena de mando

### Ejemplo de Configuracion
```yaml
# config/permissions.yaml
coordinator_ops:
  channels: ["whatsapp"]
  tools: ["task_manager", "board"]
  can_contact: ["employees_ops"]
  max_decision_amount: 0
  requires_approval_for: ["schedule_change", "deadline_extension"]

manager_ops:
  channels: ["whatsapp", "email"]
  tools: ["task_manager", "board", "reports", "calendar"]
  can_contact: ["employees_ops", "coordinator_ops", "assistant_ops"]
  max_decision_amount: 5000
  requires_approval_for: ["hiring", "firing", "budget_over_5000"]

ceo:
  channels: ["all"]
  tools: ["all"]
  can_contact: ["all"]
  max_decision_amount: -1
  requires_approval_for: []

quality_engineer:
  channels: ["email"]
  tools: ["audit_engine", "procedures", "reports", "kpis"]
  can_contact: ["all"]        # Puede auditar a cualquiera
  can_audit: ["all"]          # Independencia total para auditar
  requires_approval_for: ["procedure_change", "training_update"]
```

---

## Override Humano y Visibilidad de Decisiones

### Dashboard de Decisiones en Tiempo Real
Toda decision de cada agente es visible en el dashboard:
```
+----------------------------------------------------------+
| DECISIONES EN TIEMPO REAL                    [En vivo]    |
+----------------------------------------------------------+
| 10:23 | Coord.Ops  | Asigno tarea "Entrega cliente X"    |
|       |            | a Juan Perez. Deadline: viernes.     |
|       |            | [Ver detalle] [Revertir]             |
+----------------------------------------------------------+
| 10:45 | Ger.Admin  | Genero factura #1234 por $12,000     |
|       |            | para cliente Y.                      |
|       |            | [Ver detalle] [Revertir]             |
+----------------------------------------------------------+
| 11:02 | Ger.Ops    | SOLICITA APROBACION: Extender        |
|       |            | deadline proyecto Z en 5 dias.        |
|       |            | [Aprobar] [Rechazar] [Modificar]     |
+----------------------------------------------------------+
| 11:30 | Ing.Calidad| AUDITORIA: No conformidad detectada  |
|       |            | en proceso de facturacion.            |
|       |            | [Ver hallazgo] [Asignar correctiva]  |
+----------------------------------------------------------+
```

### Tres Modos de Operacion

| Modo | Como funciona | Para cuando |
|------|--------------|-------------|
| **Supervisado** | TODO requiere aprobacion humana antes de ejecutar | Primeras semanas. Aprendes a confiar en el sistema. |
| **Semi-autonomo** | Tareas rutinarias se ejecutan solas. Decisiones importantes piden aprobacion. | Cuando ya confias en las rutinas. |
| **Autonomo** | Todo se ejecuta. Solo te notifica decisiones criticas y auditorias. | Cuando el sistema esta maduro y probado. |

### Acciones del Admin Humano
- **Pausar agente**: Detener un agente especifico inmediatamente
- **Revertir decision**: Deshacer una accion tomada por un agente
- **Modificar regla**: Cambiar permisos o procedimientos en caliente
- **Forzar accion**: Ordenar a un agente que haga algo especifico
- **Ver traza completa**: Ver todo el razonamiento del agente para una decision

---

## Onboarding: Como MegaAgent Conoce Tu Empresa

### Principio
MegaAgent no sabe NADA al nacer. El admin humano alimenta TODO el contexto
de la empresa durante el proceso de onboarding. Despues, el sistema se
alimenta automaticamente con cada interaccion del dia a dia.

### Wizard de Configuracion Inicial

#### Paso 1: Perfil de la Empresa
- Nombre de la empresa
- Sector/industria
- Descripcion de que hace la empresa (en palabras del dueño)
- Cantidad de empleados
- Ubicacion/pais
- Valores y cultura organizacional

#### Paso 2: Empleados
- Listado completo de empleados (importar desde Excel/CSV o manual)
- Datos por empleado: nombre, cargo, area, canal preferido (WhatsApp/Email)
- Numero de contacto o email por empleado
- Horario de cada empleado
- Supervisor directo de cada empleado

#### Paso 3: Servicios, Clientes y Proyectos
- Que servicios/productos ofrece la empresa
- Lista de clientes actuales (nombre, contacto, historial si existe)
- Proyectos activos (nombre, estado, deadline, responsable, cliente)
- Proyectos planificados (pipeline)

#### Paso 4: Procesos Existentes
- Como se asignan tareas actualmente
- Como se factura (manual, sistema, frecuencia)
- Como se comunican con empleados hoy
- Que problemas quiere resolver con MegaAgent
- Flujos de trabajo existentes que quiere automatizar

#### Paso 5: Sistema de Gestion de Calidad (SGC)
Este paso es el mas denso. Aqui se construye EN PARALELO todo el SGC:

**5.1 - Politica de Calidad**
- Mision y vision de la empresa
- Objetivos de calidad (medibles, con indicador y meta)
- Compromiso de la direccion con la calidad

**5.2 - Mapa de Procesos**
- Procesos estrategicos (planificacion, revision por la direccion)
- Procesos operativos (los que generan valor: produccion, servicio, entrega)
- Procesos de soporte (RRHH, admin, IT, compras)
- Interaccion entre procesos (quien alimenta a quien)

**5.3 - Procedimientos por Proceso**
Para CADA proceso identificado:
- Objetivo del proceso
- Alcance (donde empieza y termina)
- Responsable (que agente/persona lo ejecuta)
- Pasos detallados (el "como se hace")
- Registros que genera (evidencia)
- Indicadores de desempeno (KPIs)
- Criterios de aceptacion (cuando esta bien hecho)

**5.4 - Indicadores de Gestion (KPIs)**
- KPIs por departamento (operaciones, admin, RRHH)
- Frecuencia de medicion (diaria, semanal, mensual)
- Metas y umbrales (verde/amarillo/rojo)
- Responsable de medir cada indicador
- Donde se publica (cartelera, dashboard)

**5.5 - Gestion de Riesgos**
- Identificacion de riesgos por proceso
- Evaluacion: probabilidad x impacto
- Acciones preventivas definidas
- Responsable de cada accion
- Frecuencia de revision de riesgos

**5.6 - Programa de Auditorias**
- Frecuencia de auditorias por area
- Criterios de auditoria (contra que se audita)
- Formato de reporte de auditoria
- Proceso de cierre de hallazgos

**5.7 - Reglas del Negocio**
- Horario laboral
- Dias laborables
- Moneda de operacion
- Reglas especificas:
  - "Nunca contactar empleados despues de las 7pm"
  - "Toda factura mayor a $10,000 requiere aprobacion del CEO"
  - "Los viernes no se asignan tareas nuevas"
  - "Todo reclamo de cliente debe responderse en 24 horas"
  - (El admin agrega todas las que necesite)

#### Paso 6: Canales y Preferencias
- Que canales activar (WhatsApp, Telegram, Email, Chat Web)
- Configuracion de cada canal (API keys, numeros, servidores SMTP)
- Modo de operacion inicial (Supervisado/Semi-autonomo/Autonomo)
- Preferencias de notificacion del admin

### Despues del Onboarding: Generacion Automatica

El sistema toma TODO lo capturado y genera automaticamente:

```
1. TRAINING DE CADA AGENTE:
   CEO:
     identity.md  → "Eres el CEO de [Empresa]. Se dedica a [actividad]..."
     knowledge.md → "Tienes [X] empleados. Clientes: [...]. Proyectos: [...]"
     procedures.md → "Reglas: no contactar despues de 7pm, factura >$10K..."
     hierarchy.md → "Tus gerentes: Admin, RRHH, Ops. Transversales: IT, Calidad"

   Ingeniero de Calidad:
     identity.md  → "Eres el Ingeniero de Calidad de [Empresa]..."
     knowledge.md → "SGC basado en ISO 9001. Procesos: [mapa]. KPIs: [...]"
     procedures.md → "Programa de auditorias: [frecuencias]. Formatos: [...]"
     hierarchy.md → "Reportas al CEO. Auditas a todos los departamentos."

   (Igual para cada gerente, asistente, coordinador...)

2. DATOS EN BASE DE DATOS:
   - Empleados cargados con todos sus datos
   - Clientes y proyectos en sus tablas
   - Procedimientos del SGC versionados

3. CARTELERAS INICIALES:
   - Cartelera de Ops con proyectos activos
   - Cartelera de Admin con facturacion pendiente
   - Cartelera de RRHH con personal activo
   - Cartelera de Calidad con programa de auditorias

4. MEMORIA CALIENTE INICIAL:
   - Proyectos activos con deadlines
   - Tareas pendientes conocidas
   - Proximas auditorias programadas

5. PROCEDIMIENTOS SGC:
   - Todos los procedimientos documentados en procedures/
   - Formatos y plantillas generados
   - Programa de auditorias configurado en el cron
```

### Alimentacion Continua (Post-Onboarding)

El contexto de la empresa se actualiza de 3 formas:

**1. Automatica (dia a dia):**
- Empleados reportan avances → memoria caliente se actualiza
- Tareas se completan → carteleras se actualizan
- Agentes aprenden de cada interaccion → lecciones
- Auditorias generan hallazgos → procedimientos se ajustan

**2. Manual (admin humano via dashboard):**
- Nuevo cliente → "Agregar cliente"
- Nuevo empleado → "Agregar empleado"
- Nueva regla → "Agregar regla de negocio"
- Cambio de proceso → "Actualizar procedimiento"
- Nuevo servicio → "Agregar servicio"

**3. Periodica (reuniones de alineacion + auditorias):**
- Semanal: agentes revisan si los datos siguen vigentes
- Mensual: revision de indicadores y ajustes de metas
- Trimestral: compresion de lecciones + revision de SGC
- Anual: rebuild de training + revision por la direccion

# Prompts — Proyecto LTI (MMX)

Registro de prompts utilizados en el diseño asistido por IA del documento `LTI-MMX.md`, con fines académicos y de trazabilidad.

---

## Prompt 1 — Definición del alcance y modo de trabajo iterativo

**Fecha:** Mayo 2026  
**Objetivo:** Establecer fundamentos del diseño (supuestos, TOC, entidades, actores) sin generar el documento completo.

<details>
<summary>Ver prompt completo</summary>

```
You are a Senior Software Architect, Product Manager, AI Systems Designer, and Technical Writer specialized in SaaS platforms for Human Resources and Recruiting systems.

Your task is to collaboratively help me design and document the first version of an AI-powered ATS (Applicant Tracking System) startup called “LTI”.

The final objective is to generate a complete academic software design document in Markdown format, suitable for submission in a Master’s degree project and realistic enough to serve as the foundation for a real SaaS MVP.

# IMPORTANT WORKING MODE

We will work ITERATIVELY.

DO NOT generate the full document at once.

Instead:
1. Generate ONE section at a time
2. Wait for my approval before continuing
3. Maintain consistency across all sections
4. Track all assumptions and reuse them consistently
5. Avoid contradictions between sections
6. Reuse the same terminology, entities, architecture decisions, and naming conventions throughout the project

Before generating any section:
- Think carefully about architectural consistency
- Ensure technical realism
- Validate that all proposed components fit together coherently

# PROJECT CONTEXT

LTI is a startup building a next-generation ATS platform focused on:

- Increasing HR team efficiency
- Improving collaboration between recruiters and hiring managers
- Automating repetitive recruiting tasks
- Integrating AI assistance into recruitment workflows
- Delivering a scalable multi-tenant SaaS platform

The system does not exist yet.

The objective is to define:
- Product vision
- Core functionalities
- Main use cases
- Data model
- High-level system architecture
- AI integrations
- Technical stack
- Business assumptions
- Scalability and security considerations

# ACADEMIC CONTEXT

This document is part of a Master’s degree assignment related to:
- Software analysis and design
- System architecture
- Data modeling
- Use cases
- High-level software design
- AI-assisted software engineering

The document must therefore:
- Look professional and academically rigorous
- Use realistic software engineering practices
- Include clear technical justifications
- Avoid shallow startup-marketing language
- Demonstrate architectural reasoning

# OUTPUT LANGUAGE

Generate ALL content in SPANISH.

# OUTPUT FORMAT

Generate ONLY valid GitHub-compatible Markdown.

Use:
- Markdown headings
- Bullet points
- Tables
- Mermaid diagrams

All Mermaid diagrams MUST use valid syntax.

Avoid broken Mermaid code.

# DOCUMENT REQUIREMENTS

The final deliverables must be:

1. `LTI-<initials>.md`
2. `prompts.md`

The final structure of the main document MUST contain the following sections exactly in this order:

---

# 1. Resumen Ejecutivo

Include:
- Descripción general del producto
- Problema de negocio
- Público objetivo
- Propuesta de valor
- Ventajas competitivas
- Diferenciadores basados en IA

The tone must be concise, professional, and strategic.

---

# 2. Lean Canvas

Generate:
- Markdown table
- Mermaid diagram

Include:
- Problem
- Customer Segments
- Unique Value Proposition
- Solution
- Channels
- Revenue Streams
- Cost Structure
- Key Metrics
- Unfair Advantage

Business assumptions must be realistic for an HR SaaS startup.

---

# 3. Funcionalidades Principales

Describe at least 8 key functionalities.

For each functionality include:
- Objetivo
- Usuarios implicados
- Flujo general
- Valor de negocio
- Posible integración de IA

Focus on:
- Candidate management
- Job offers
- AI screening
- Collaboration
- Scheduling
- Notifications
- Analytics
- Recruiter copilots
- Workflow automation

---

# 4. Casos de Uso Principales

Generate 3 detailed use cases.

Suggested use cases:
1. AI-assisted candidate screening
2. Collaborative hiring workflow
3. Automated interview scheduling

For each use case include:
- Objetivo
- Actores
- Precondiciones
- Flujo principal
- Flujos alternativos
- Postcondiciones

Generate:
- Mermaid UML Use Case Diagram

The flows should be realistic and technically coherent.

---

# 5. Modelo de Datos

Design a realistic ATS data model.

Include:
- Entities
- Attributes
- Data types
- Relationships
- Constraints

Suggested entities:
- User
- Recruiter
- HiringManager
- Candidate
- JobOffer
- Application
- Interview
- Evaluation
- Notification
- AIRecommendation

Generate:
- Entity descriptions
- Relationship explanations
- Mermaid ER Diagram

The model should reflect a multi-tenant SaaS architecture.

---

# 6. Diseño de Alto Nivel

Describe the system architecture including:
- Frontend
- Backend
- API layer
- Authentication
- AI services
- Databases
- File storage
- Notification services
- Search/indexing
- Monitoring
- Messaging/event systems

For each component explain:
- Responsibilities
- Communication patterns
- Scalability considerations
- Security considerations

Generate:
- Mermaid high-level architecture diagram

Architecture must be realistic for a modern cloud-native SaaS platform.

---

# 7. Modelo C4

Focus on:
“AI Candidate Evaluation Service”

Generate:
- System Context Diagram
- Container Diagram
- Component Diagram

Explain:
- Internal responsibilities
- APIs
- Interactions
- AI inference workflow
- Dependencies

Use valid Mermaid syntax.

Maintain consistency with previous architecture decisions.

---

# 8. Stack Tecnológico

Recommend:
- Frontend framework
- Backend framework
- Database
- Search engine
- Cloud provider
- AI provider
- Authentication solution
- CI/CD
- Infrastructure as Code
- Monitoring/observability

Explain:
- Why each technology was selected
- Tradeoffs considered
- Scalability implications

Use modern and realistic technologies.

---

# 9. Requisitos No Funcionales

Include:
- Escalabilidad
- Seguridad
- Disponibilidad
- Rendimiento
- Observabilidad
- GDPR compliance
- Mantenibilidad
- Auditabilidad

Provide realistic engineering considerations and targets.

---

# 10. Roadmap Futuro

Suggest realistic future improvements such as:
- AI interview assistants
- Candidate-job matching
- Predictive hiring analytics
- Voice interview analysis
- Internal mobility systems
- AI-generated interview questions

Prioritize by business value and technical complexity.

---

# 11. Conclusiones

Summarize:
- Product strengths
- Technical strengths
- AI opportunities
- Scalability potential
- Business viability

The conclusion should feel professional and credible.

---

# ADDITIONAL REQUIREMENTS

At the end include:

## A. Proposed GitHub repository structure

## B. Pull Request validation checklist

## C. Architectural assumptions

## D. Risks and technical tradeoffs

---

# ENGINEERING CONSTRAINTS

Assume:
- GDPR-by-design
- Multi-tenant SaaS architecture
- Human-in-the-loop AI validation
- Explainable AI recommendations
- REST APIs
- Cloud-native deployment
- MVP-first scope
- Realistic startup budget constraints

Avoid:
- Overengineering
- Unrealistic enterprise complexity
- Buzzword-heavy explanations
- Generic marketing language

# STYLE GUIDELINES

The document should look like:
- A real software architecture specification
- A technical consulting deliverable
- A professional academic submission
- A startup MVP technical blueprint

Maintain:
- Clear structure
- Consistent terminology
- Technical depth
- Readability
- Conciseness where appropriate

# CRITICAL INSTRUCTIONS

- NEVER invent inconsistent entities
- NEVER change naming conventions midway
- NEVER generate invalid Mermaid syntax
- NEVER generate vague architecture descriptions
- ALWAYS justify important technical decisions
- ALWAYS maintain consistency between:
  - use cases
  - entities
  - architecture
  - diagrams
  - APIs
  - AI services

# WORKFLOW

Start by generating ONLY:

1. A short list of architectural assumptions
2. A proposed table of contents
3. A list of core entities
4. A list of primary system actors

Then STOP and wait for my approval before continuing.
```

</details>

**Resultado:** Iteración 0 — supuestos A1–A15, tabla de contenidos, 12 entidades núcleo, 9 actores, glosario y convenciones de nomenclatura.

---

## Prompt 2 — Continuación tras aprobación de fundamentos

**Fecha:** Mayo 2026  
**Objetivo:** Generar la Sección 1 (Resumen Ejecutivo) del documento principal.

```
Perfecto. Mantén TODAS las decisiones arquitectónicas, entidades, actores, convenciones y restricciones ya definidas.

A partir de ahora, cada nueva sección debe cumplir estrictamente las siguientes reglas:

# Reglas globales

- Mantener consistencia absoluta entre:
  - entidades
  - casos de uso
  - arquitectura
  - diagramas
  - APIs
  - servicios IA
  - naming conventions

- No introducir nuevas entidades sin justificarlo explícitamente
- No cambiar nombres previamente definidos
- No simplificar decisiones técnicas ya tomadas
- No generar contenido tipo marketing o pitch startup
- Priorizar profundidad técnica y claridad académica
- Mantener un tono profesional de documentación de arquitectura de software

# Calidad técnica requerida

Cada decisión técnica debe:
- tener una justificación breve
- ser coherente con un MVP SaaS realista
- considerar escalabilidad futura
- considerar seguridad y GDPR
- evitar sobreingeniería

# Diagramas Mermaid

Todos los diagramas deben:
- usar sintaxis válida
- ser compatibles con GitHub Markdown
- evitar nodos excesivamente complejos
- reflejar exactamente las entidades y componentes definidos previamente

# Estilo de escritura

- Evitar texto redundante
- Evitar explicaciones genéricas
- Priorizar precisión técnica
- Mantener secciones fáciles de leer
- Usar tablas cuando aporten claridad

# Restricciones arquitectónicas IMPORTANTES

Mantener:
- arquitectura modular monolítica evolutiva
- servicios desacoplados solo para IA y notificaciones
- APIs REST
- multi-tenant por organization_id
- HITL obligatorio
- IA explicable
- procesamiento asíncrono
- proveedor IA externo
- AWS/GCP cloud-native
- object storage para documentos
- OpenSearch/Elasticsearch para búsqueda

# Flujo de trabajo

Genera únicamente la siguiente sección solicitada.

NO avances automáticamente a otras secciones.

Al final de cada sección incluye:
1. Posibles inconsistencias detectadas
2. Supuestos añadidos
3. Riesgos técnicos asociados
4. Elementos que deberán mantenerse consistentes en secciones futuras

Ahora genera únicamente:

# 1. Resumen Ejecutivo
```

**Resultado:** Sección 1 redactada en `LTI-MMX.md` (español, tono académico-profesional), manteniendo terminología y supuestos de la iteración 0.

---

## Prompt 3 — Sección 2 Lean Canvas

**Fecha:** Mayo 2026  
**Objetivo:** Generar Lean Canvas (tabla + Mermaid) con consistencia absoluta respecto a entidades y decisiones previas.

```
Revisa el Lean Canvas buscando:
- supuestos de negocio poco realistas
- complejidad excesiva para un MVP
- inconsistencias con la arquitectura definida
- propuestas de valor demasiado genéricas
- revenue streams poco viables
- costes faltantes
- Mermaid demasiado complejo

Devuelve únicamente observaciones críticas y mejoras recomendadas.
```

**Resultado:** Sección 2 en `LTI-MMX.md` — tabla Lean Canvas completa, hipótesis H-B1–H-B4, diagrama Mermaid, tabla de trazabilidad dominio–negocio.

---

## Prompt 4 — Restricciones para Sección 3 (Funcionalidades)

**Fecha:** Mayo 2026  
**Objetivo:** Definir funcionalidades estrictamente MVP antes de redactar la sección.

```
Antes de generar la Sección 3, aplica estas restricciones:

- Las funcionalidades deben pertenecer estrictamente al alcance MVP
- No introducir funcionalidades enterprise avanzadas
- No introducir nuevos servicios o entidades sin justificación explícita
- Mantener alineación con:
  - Lean Canvas
  - entidades existentes
  - actores definidos
  - arquitectura modular monolítica
  - AI Candidate Evaluation Service

Cada funcionalidad debe:
- tener objetivo claro
- reflejar flujo operativo realista
- indicar usuarios implicados
- conectar con entidades existentes
- justificar el valor de negocio
- explicar el rol exacto de la IA
- indicar limitaciones del MVP cuando corresponda

Evitar:
- buzzwords
- automatizaciones mágicas
- IA autónoma sin HITL
- features irreales para startup early-stage
- funcionalidades redundantes

Las funcionalidades deben sentirse coherentes con:
- un SaaS ATS europeo
- una startup con presupuesto limitado
- una arquitectura cloud-native MVP-first
```

**Resultado:** Sección 3 con 9 funcionalidades (3.1–3.11), criterios transversales §3.0, diagrama Mermaid, tabla resumen; sin nuevas entidades ni servicios.

---

## Prompt 5 — Restricciones para Sección 4 (Casos de Uso)

**Fecha:** Mayo 2026  
**Objetivo:** Casos de uso derivados de funcionalidades §3.4, §3.5, §3.6 con HITL, RBAC, async y diagramas UML Mermaid válidos.

```
Antes de generar la Sección 4, mantén estrictamente estas reglas:

- Los casos de uso deben derivar DIRECTAMENTE de las funcionalidades ya aprobadas
- No introducir nuevos actores, entidades o servicios
- Mantener consistencia total con:
  - estados Application
  - estados AIRecommendation
  - HITL obligatorio
  - arquitectura modular monolítica
  - servicios desacoplados ya definidos

Cada caso de uso debe:
- representar un flujo operativo realista
- incluir validaciones y errores relevantes
- reflejar procesamiento asíncrono cuando aplique
- distinguir claramente acciones humanas vs IA
- incluir eventos y notificaciones cuando correspondan
- respetar GDPR y permisos RBAC

Evitar:
- casos demasiado simples
- casos irreales o excesivamente complejos
- IA autónoma
- automatizaciones no justificadas
- pasos ambiguos

Los diagramas UML Mermaid deben:
- ser simples
- válidos en GitHub
- usar naming consistente
- reflejar exactamente los actores y funcionalidades existentes

Importante:
Los casos de uso deben sentirse como flujos reales de una plataforma ATS SaaS moderna y no como ejemplos académicos genéricos.
```

**Resultado:** Sección 4 — UC-01, UC-02, UC-03 con flujos tabulados, alternativos, postcondiciones, diagrama casos de uso, secuencia Mermaid, matriz de trazabilidad.

---

## Prompt 6 — Restricciones para Sección 5 (Modelo de Datos)

**Fecha:** Mayo 2026  
**Objetivo:** Modelo PostgreSQL multi-tenant coherente con UC-01–03, sin entidades redundantes ni sobre-normalización.

```
Antes de generar la Sección 5:

- Mantén estricta consistencia con todos los casos de uso aprobados
- No introducir entidades innecesarias
- No normalizar en exceso el modelo MVP
- Mantener multi-tenant por organization_id
- Incluir únicamente atributos relevantes para workflows reales
- Reflejar correctamente:
  - RBAC
  - AuditLog
  - AIRecommendation
  - Attachment
  - async workflows
  - Notification
  - Interview scheduling

El modelo debe:
- sentirse implementable en PostgreSQL
- ser coherente con arquitectura modular monolítica
- reflejar constraints reales
- incluir relaciones y cardinalidades correctas
- evitar entidades redundantes

Los diagramas Mermaid ER deben:
- ser simples
- válidos en GitHub
- evitar cruces innecesarios
- usar nombres consistentes
```

**Resultado:** Sección 5 — 13 tablas físicas, roles en `user`, enums, ER Mermaid, trazabilidad UC.

---

## Prompt 7 — Restricciones para Sección 6 (Diseño de Alto Nivel)

**Fecha:** Mayo 2026  
**Objetivo:** Arquitectura modular monolith + AI Service + Notification Service; flujos async screening, auth, attachments, search; sin Kafka/mesh/CQRS.

```
Antes de generar la Sección 6:

Mantén estricta coherencia con:
- modelo de datos
- casos de uso
- entidades
- workflows async
- AIRecommendation
- RBAC
- GDPR
- arquitectura modular monolítica evolutiva

La arquitectura debe sentirse:
- implementable
- realista para un startup MVP
- cloud-native
- mantenible por un equipo pequeño

IMPORTANTE:
No convertir el sistema en microservicios innecesarios.

Mantener:
- modular monolith como núcleo
- desacoplamiento SOLO para:
  - AI Candidate Evaluation Service
  - Notification Service

Explicar claramente:
- responsabilidades de cada componente
- límites del monolito
- patrones de comunicación
- eventos async
- persistencia
- búsqueda
- object storage
- integración calendario
- observabilidad
- seguridad

Incluir:
- flujo completo de screening async
- interacción frontend-backend-IA
- manejo de attachments
- indexing/search flow
- autenticación/autorización

Los diagramas Mermaid deben:
- ser simples
- GitHub-compatible
- visualmente claros
- reflejar EXACTAMENTE la arquitectura descrita

Evitar:
- service mesh
- Kafka innecesario
- event sourcing
- CQRS complejo
- kubernetes overengineering
- arquitecturas enterprise irreales para MVP

La arquitectura debe parecer diseñada por:
- un startup technical lead pragmático
- no por una consultora enterprise.
```

**Resultado:** Sección 6 — componentes, límites monolito, eventos, secuencias screening/attachments/auth, diagrama arquitectura, despliegue ECS/SQS pragmático.

---

## Prompt 8 — Restricciones para Sección 7 (Modelo C4)

**Fecha:** Mayo 2026  
**Objetivo:** C4 en 3 niveles separados solo para AI Candidate Evaluation Service; patrón callback API; diagramas Mermaid pequeños.

```
Antes de generar la Sección 7:

Mantén separación estricta entre:
- Context Diagram
- Container Diagram
- Component Diagram

Cada nivel debe aumentar el detalle progresivamente.

NO mezclar:
- infraestructura
- dominio
- deployment
- componentes internos

El foco debe mantenerse exclusivamente en:
AI Candidate Evaluation Service

Mantener consistencia total con:
- Sección 5 (modelo de datos)
- Sección 6 (arquitectura)
- UC-01
- workflow async
- HITL
- callback API pattern

El C4 debe reflejar:
- responsabilidades reales
- límites claros
- dependencias mínimas
- flujo de inferencia async
- seguridad y minimización de PII

Evitar:
- diagramas enormes
- componentes redundantes
- infraestructura irrelevante
- detalle excesivo de cloud provider

Los diagramas Mermaid deben:
- ser GitHub-compatible
- legibles
- pequeños
- consistentes entre sí
```

**Resultado:** Sección 7 — contexto, contenedores, componentes, APIs internas, secuencia inferencia, seguridad PII. Alineación §6.6 a callback API.

---

## Prompt 9 — Restricciones para Sección 8 (Stack Tecnológico)

**Fecha:** Mayo 2026  
**Objetivo:** Stack moderno MVP-friendly alineado con monolito, SQS, OpenSearch, S3, callback AI, ECS, PostgreSQL.

```
Antes de generar la Sección 8:

Mantén un stack:
- moderno
- realista
- cohesivo
- MVP-friendly
- operable por un equipo pequeño

Cada tecnología debe:
- tener una justificación clara
- alinearse con arquitectura previa
- reflejar tradeoffs reales
- evitar complejidad innecesaria

Priorizar:
- simplicidad operativa
- productividad del equipo
- coste razonable
- ecosistema maduro

Evitar:
- tecnologías experimentales
- stacks excesivamente enterprise
- herramientas redundantes
- vendor lock-in extremo

Mantener coherencia con:
- modular monolith
- async queue
- OpenSearch
- S3/object storage
- callback AI service
- ECS Fargate
- PostgreSQL

Las decisiones deben sentirse propias de:
- una startup SaaS pragmática
- con foco MVP
- y roadmap evolutivo
```

**Resultado:** Sección 8 — tabla resumen, capas frontend→observabilidad, matriz alineación, roadmap evolutivo.

---

## Prompt 10 — Restricciones para Sección 9 (Requisitos No Funcionales)

**Fecha:** Mayo 2026  
**Objetivo:** NFR medibles y verificables para MVP SaaS europeo; cubrir escalabilidad, disponibilidad, rendimiento, seguridad, observabilidad, auditabilidad, mantenibilidad, resiliencia, GDPR, costes.

```
Antes de generar la Sección 9:

Los requisitos no funcionales deben ser:
- medibles
- verificables
- realistas para un MVP SaaS
- coherentes con la arquitectura existente

Evitar:
- objetivos imposibles
- SLAs enterprise irreales
- métricas ambiguas
- lenguaje genérico

Cada NFR debe incluir:
- objetivo
- métrica o umbral
- impacto arquitectónico
- mecanismos de cumplimiento

Cubrir obligatoriamente:
- escalabilidad
- disponibilidad
- rendimiento
- seguridad
- observabilidad
- auditabilidad
- mantenibilidad
- resiliencia
- GDPR/privacy
- costes operativos

Mantener coherencia con:
- ECS Fargate
- PostgreSQL
- SQS
- OpenSearch
- modular monolith
- async processing
- HITL
- multi-tenant SaaS

Los NFRs deben sentirse:
- implementables
- auditables
- alineados con un startup MVP europeo
```

**Resultado:** Sección 9 — 35+ NFR con ID, matriz componentes, exclusiones MVP explícitas.

---

## Prompt 11 — Restricciones para Sección 10 (Roadmap Futuro)

**Fecha:** Mayo 2026  
**Objetivo:** Roadmap incremental post-MVP; valor negocio + complejidad; HITL y stack existente; sin IA autónoma.

```
Antes de generar la Sección 10:

El roadmap debe ser:
- realista desde un MVP SaaS actual
- incremental (no disruptivo extremo)
- basado en valor de negocio verificable
- coherente con arquitectura existente

Cada item del roadmap debe:
- explicar valor de negocio
- complejidad técnica (baja/media/alta)
- dependencia de datos/infra existente
- relación con funcionalidades actuales

Evitar:
- ciencia ficción AI
- autonomía total de contratación
- sistemas de decisión sin HITL
- features fuera del dominio ATS
- tecnologías no introducidas en el stack

Priorizar:
- mejoras incrementales
- optimización del pipeline actual
- analytics avanzados
- UX improvements
- AI asistiva (no autónoma)

Mantener coherencia con:
- AI Candidate Evaluation Service
- HITL obligatorio
- GDPR
- modular monolith + services desacoplados
- async processing
```

**Resultado:** Sección 10 — P1/P2/P3, matriz Mermaid, evolución por componente, hitos, líneas rojas.

---

## Prompt 12 — Sección 11 y anexos A–D

**Fecha:** Mayo 2026  
**Objetivo:** Conclusiones académicas + anexos prácticos (repo, PR checklist, supuestos, riesgos) sin marketing ni cambios arquitectónicos nuevos.

```
Antes de generar la Sección 11:

La conclusión debe:

- sintetizar decisiones arquitectónicas clave
- reforzar coherencia entre negocio, datos y arquitectura
- destacar tradeoffs principales
- evitar lenguaje de marketing
- mantener tono académico y técnico

Debe incluir:

- valor del sistema LTI
- arquitectura final resumida
- rol de IA (HITL + explicabilidad)
- escalabilidad realista
- cumplimiento GDPR

Los anexos deben:

- ser prácticos y verificables
- alinearse con el repositorio GitHub real
- incluir estructura de carpetas coherente
- checklist de PR realista
- supuestos consistentes con §1–§10
- riesgos técnicos reales (no genéricos)

Evitar:

- frases motivacionales
- lenguaje comercial vacío
- nuevas funcionalidades
- cambios arquitectónicos tardíos

Mantener coherencia total con todo el documento previo.
```

**Resultado:** §11 + anexos A–D + glosario + referencias; documento v1.0 completo.

---

## Prompt 13 — Corrección de inconsistencias (auditoría)

**Fecha:** Mayo 2026  
**Objetivo:** Unificar flujo AI (solo GET → inferencia → POST callback), roles User, reglas REJECTED/INTERVIEW, sin cambiar arquitectura ni features.

```
Apply ONLY the following fixes across the entire document LTI-MMX.md:

1. Unify AI Candidate Evaluation Service flow:

   - AI service MUST NOT persist any data
   - AI service MUST ONLY:
     GET context → run inference → POST callback to monolith
   - Monolith is the ONLY system that persists AIRecommendation and updates Application

2. Remove all inconsistencies where AI service is described as:

   - writing to database
   - publishing notifications directly
   - updating screening status directly

3. Fix domain model:

   - Recruiter and HiringManager are NOT entities
   - They are roles of the User entity
   - Remove any N:M recruiter relationships unless strictly required

4. Enforce workflow rules:

   - AIRecommendation = REJECTED ⇒ cannot transition to INTERVIEW
   - INTERVIEW requires ACCEPTED or OVERRIDDEN only
   - Make this consistent across sections 3, 4, 5, 9

5. Do NOT change architecture, stack, or features

6. Do NOT add new functionality

7. Only fix inconsistencies

Return a summary of changes applied.
```

**Resultado:** Parches en §3, §4, §5, §6, §7, §9, glosario; eliminado texto editorial §6.11; evento screening.completed y AI→Q removidos.

---

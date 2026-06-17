# EduTech Solutions — Formulación de Proyecto

> Plataforma integrada de gestión académica, financiera y de autoservicio para la transformación digital de la **Universidad Tecnológica del Pacífico** (2025–2026).

![Estado](https://img.shields.io/badge/estado-formulación-orange)
![Metodología](https://img.shields.io/badge/metodología-híbrida%20(PMBOK%20%2B%20Scrum)-blue)
![Duración](https://img.shields.io/badge/implementación-18%20meses-success)
![Presupuesto](https://img.shields.io/badge/presupuesto-USD%201.2M-lightgrey)
![Curso](https://img.shields.io/badge/curso-Gestión%20de%20Proyectos%20de%20Software-informational)

---

## Sobre el proyecto

Este repositorio reúne la **formulación integral** del proyecto de software *EduTech Solutions*, desarrollada como estudio de caso de la Unidad 1 de la asignatura **Gestión de Proyectos de Software** (Ingeniería de Software).

El ejercicio traduce una necesidad institucional concreta —la modernización de sistemas fragmentados y obsoletos— en una propuesta de proyecto estructurada, viable y defendible, aplicando de forma articulada la **Guía del PMBOK (PMI, 2021)** y los marcos ágiles, en particular **Scrum (Schwaber & Sutherland, 2020)**.

> 💡 *Detrás de cada producto que sale a tiempo y con la calidad esperada —en una cocina o en un sistema de software— hay lo mismo: planeación, control de calidad, manejo de recursos y coordinación de un equipo bajo presión. Esa es la mirada con la que se aborda esta formulación.*

📄 **Documento completo (APA 7.ª):** [`docs/`](docs/) · versiones **PDF** y **Word**.

---

## Contexto y problema

La Universidad Tecnológica del Pacífico atiende a **8.500 estudiantes** en cinco facultades y arrastra limitaciones operativas medibles:

| Problema actual | Magnitud |
|---|---|
| Tiempo docente en tareas administrativas | ~40 % de su jornada |
| Tiempo de matrícula por estudiante | 3 días |
| Transacciones de registro procesadas a mano | 25.000 / semestre, con **8 % de error** |
| Generación de reportes institucionales | 2 semanas |

Ante este panorama, la Junta Directiva aprobó una inversión estratégica de **USD 1.200.000** para una solución integrada de extremo a extremo.

---

## Objetivos (enfoque SMART)

| ID | Objetivo específico | Meta | Plazo |
|----|---------------------|------|-------|
| OE1 | Reducir el tiempo de procesamiento administrativo | ≥ 45 % | 6 meses post-implementación |
| OE2 | Entregar el piloto funcional de los módulos núcleo | Gestión Académica + Autoservicio (500 estudiantes, 20 docentes) | Mes 10 |
| OE3 | Disminuir la tasa de error en transacciones | De 8 % a < 1 % | Cierre (mes 18) |
| OE4 | Elevar la satisfacción de los usuarios | ≥ 85 % | 3 meses post go-live |
| OE5 | Asegurar desempeño y disponibilidad | Uptime ≥ 99,5 % · ≥ 800 concurrentes | Desde el go-live |
| OE6 | Automatizar la generación de reportes | De 2 semanas a tiempo real | Cierre (mes 18) |

---

## Metodología híbrida (PMBOK + Scrum)

Se adopta una **envolvente predictiva de gobernanza** sobre un **núcleo de entrega adaptativo**: el PMBOK aporta control, líneas base y compuertas trimestrales; Scrum aporta velocidad, retroalimentación temprana y priorización continua.

```mermaid
flowchart LR
    subgraph GOB["Gobernanza · PMBOK (envolvente predictiva)"]
      direction TB
      G1["Acta de constitución"] --> G2["Líneas base de alcance y costo"]
      G2 --> G3["Compuertas trimestrales por fase"]
    end
    subgraph AGI["Entrega · Scrum (núcleo adaptativo)"]
      direction TB
      A1["Backlog priorizado"] --> A2["Sprints de 3 semanas"]
      A2 --> A3["Revisión + Retrospectiva"]
      A3 --> A1
    end
    GOB --> AGI
    AGI --> GOB
```

---

## Cronograma maestro

18 meses de implementación + 6 meses de soporte (horizonte presupuestal de 24 meses). El mes 1 corresponde a marzo; el go-live, a agosto del año siguiente.

```mermaid
gantt
    title Cronograma maestro — EduTech Solutions
    dateFormat YYYY-MM-DD
    axisFormat %b %y
    section Iniciación
    Fase 0 · Iniciación y descubrimiento      :f0, 2025-03-01, 2025-04-30
    section Construcción
    Fase 1 · Arquitectura, diseño y DevOps     :f1, 2025-04-01, 2025-06-30
    Fase 2 · Desarrollo iterativo y piloto      :f2, 2025-05-01, 2025-11-30
    Fase 3 · Escalamiento e integraciones       :f3, 2025-10-01, 2026-05-31
    section Calidad y transición
    Fase 4 · Verificación, UAT y endurecimiento :f4, 2026-03-01, 2026-06-30
    Fase 5 · Migración de datos y transición    :f5, 2026-05-01, 2026-07-31
    Fase 6 · Go-live, estabilización y cierre   :crit, f6, 2026-07-01, 2026-08-31
    section Soporte
    Soporte post-implementación y garantía      :sup, 2026-09-01, 2027-02-28
    section Hitos
    H2 · Piloto funcional   :milestone, m2, 2025-12-01, 0d
    H6 · Go-live completo   :milestone, m6, 2026-08-01, 0d
```

---

## Estructura organizacional

```mermaid
graph TD
    A["Patrocinador ejecutivo<br/>Rector y Vicerrectores"] --> B["Comité Directivo<br/>(Steering Committee)"]
    B --> C["Gerente de Proyecto<br/>dirección integral · 18 meses"]
    C --> D["Líder Técnico /<br/>Arquitecto de software"]
    C --> E["Scrum Master /<br/>Facilitador ágil"]
    C --> F["Product Owner<br/>área académica"]
    D --> G["Equipo de Desarrollo<br/>2 senior · 3 mid · 1 junior"]
    E --> H["Especialista UX"]
    F --> I["Aseguramiento de Calidad<br/>2 analistas QA"]
    C -.-> J["Proveedores externos<br/>integración legacy · migración · seguridad"]
```

---

## Estructura de Desglose del Trabajo (EDT / WBS)

```mermaid
graph LR
    R["EDT · EduTech Solutions"] --> P1["1. Gestión del Proyecto"]
    R --> P2["2. Arquitectura e Infraestructura"]
    R --> P3["3. Desarrollo de Módulos Funcionales"]
    R --> P4["4. Integraciones y Migración"]
    R --> P5["5. Calidad y Seguridad"]
    R --> P6["6. Gestión del Cambio y Capacitación"]
    R --> P7["7. Validación Académica y Cumplimiento"]
    R --> P8["8. Cierre y Transferencia"]
    P3 --> M1["3.1 Gestión Académica"]
    P3 --> M2["3.2 Portal de Autoservicio"]
    P3 --> M3["3.3 Gestión Financiera"]
    P3 --> M4["3.4 Herramientas Docentes"]
    P3 --> M5["3.5 Reportes y Analítica"]
```

---

## Gestión de riesgos (principales)

Evaluación por severidad = probabilidad × impacto (escala 1–5). El registro completo de 10 riesgos está en [`docs/registro-de-riesgos.md`](docs/registro-de-riesgos.md).

| ID | Riesgo | P | I | Sev | Nivel | Estrategia (resumen) |
|----|--------|---|---|-----|-------|----------------------|
| R1 | Complejidad en la integración con sistemas heredados (>15 años) | 4 | 5 | 20 | 🔴 Crítico | Spike temprano de ingeniería inversa; adaptadores; reserva técnica |
| R2 | Resistencia al cambio del personal administrativo | 4 | 4 | 16 | 🟠 Alto | Plan de gestión del cambio; capacitación; agentes de cambio |
| R5 | Pérdida o corrupción de datos en la migración | 2 | 5 | 10 | 🟠 Alto | Ensayos de migración; respaldos; conciliación; reversión |

---

## Resultados esperados (KPI)

| Dimensión | Indicador | Línea base | Meta |
|-----------|-----------|-----------|------|
| Eficiencia operativa | Tiempo de matrícula | 3 días | < 1 día |
| Calidad de la información | Tasa de error en registro | 8 % | < 1 % |
| Reportería | Generación de reportes | 2 semanas | Tiempo real |
| Experiencia de usuario | Satisfacción | — | ≥ 85 % |
| Desempeño técnico | Disponibilidad (uptime) | — | ≥ 99,5 % |

---

## Stack y herramientas de gestión

| Propósito | Herramienta |
|-----------|-------------|
| Gestión ágil y backlog | **Jira** |
| Cronograma y línea base | **Microsoft Project** |
| Documentación viva | **Confluence** |
| Control de versiones y CI/CD | **GitLab** |

---

## Estructura del repositorio

```
edutech-solutions/
├── README.md                     ← este archivo (resumen ejecutivo + diagramas)
├── .gitignore
└── docs/
    ├── EduTech Solutions - Formulacion de Proyecto (AA2 U1).pdf   ← entregable (APA)
    ├── EduTech Solutions - Formulacion de Proyecto (AA2 U1).docx  ← versión editable
    └── registro-de-riesgos.md    ← matriz completa de 10 riesgos
```

---

## Referencias principales

- Project Management Institute. (2021). *A guide to the project management body of knowledge (PMBOK guide)* (7.ª ed.).
- Project Management Institute. (2017). *Agile practice guide*.
- Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/
- Gemino, A., Horner Reich, B., & Serrador, P. M. (2021). Agile, traditional, and hybrid approaches to project success. *Project Management Journal, 52*(2), 161–175.
- Boehm, B., & Turner, R. (2003). *Balancing agility and discipline*. Addison-Wesley.

---

## Autoría

**Angelica Saraith Herrera Osorio** — Programa de Ingeniería de Software, Corporación Escuela Tecnológica del Oriente (Bucaramanga, Santander).
Asignatura: *Gestión de Proyectos de Software* · Docente: Jose Fabian Diaz Silva.

> Documento de carácter académico. Caso de estudio formativo (universidad y datos ficticios).

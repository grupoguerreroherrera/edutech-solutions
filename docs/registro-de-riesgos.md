# Registro de Riesgos — EduTech Solutions

Evaluación cuantitativa: **Severidad (Sev) = Probabilidad (P) × Impacto (I)**, en escala de 1 a 5.
Niveles: 🔴 Crítico (≥ 20) · 🟠 Alto (10–19) · 🟡 Medio (≤ 9).

| ID | Riesgo | Categoría | P | I | Sev | Nivel | Estrategia de mitigación |
|----|--------|-----------|---|---|-----|-------|--------------------------|
| R1 | Complejidad imprevista en la integración con sistemas heredados (>15 años) | Técnico | 4 | 5 | 20 | 🔴 Crítico | Spike de ingeniería inversa temprano; adaptadores de datos; entornos de *staging*; reserva técnica |
| R2 | Resistencia al cambio del personal administrativo veterano | Organizacional | 4 | 4 | 16 | 🟠 Alto | Plan de gestión del cambio; capacitación personalizada; agentes de cambio por área |
| R3 | Disponibilidad limitada de interesados en exámenes y matrícula | Organizacional | 4 | 3 | 12 | 🟠 Alto | Calendario de involucramiento alineado al académico; sesiones asincrónicas |
| R4 | Retraso en la dependencia crítica de actualización de la red | Técnico | 3 | 4 | 12 | 🟠 Alto | Coordinación temprana con TI; hito de dependencia; plan alterno de conectividad |
| R5 | Pérdida o corrupción de datos en la migración | Técnico | 2 | 5 | 10 | 🟠 Alto | Ensayos de migración; respaldos; conciliación; ventana en receso; reversión |
| R6 | Brechas de seguridad o de protección de datos personales | Seguridad | 2 | 5 | 10 | 🟠 Alto | Pruebas de penetración; cifrado; control de acceso por roles; auditoría |
| R7 | Cambios regulatorios durante el desarrollo | Externo | 3 | 3 | 9 | 🟡 Medio | Diseño parametrizable; vigilancia normativa; backlog de cumplimiento |
| R8 | Subestimación del esfuerzo (equipo de seniority mixto) | Gestión | 3 | 3 | 9 | 🟡 Medio | Estimación por *story points* y *planning poker*; refinamiento por velocidad; *buffers* |
| R9 | Dificultades de coordinación con proveedores externos | Adquisiciones | 3 | 3 | 9 | 🟡 Medio | Acuerdos de nivel de servicio; hitos contractuales; gestión de adquisiciones |
| R10 | Rotación de personal clave del proyecto | Recursos | 2 | 4 | 8 | 🟡 Medio | Documentación viva; programación en pareja; transferencia de conocimiento |

## Gobernanza del registro

- Los riesgos **R1** y **R2** concentran la mayor severidad y reciben atención prioritaria de la Gerencia.
- El registro se revisa **al cierre de cada sprint** y en **cada compuerta de fase**, lo que permite incorporar amenazas emergentes.
- La **reserva de contingencia del 7 %** del presupuesto (USD 84.000) respalda la respuesta a los riesgos conocidos y se administra como reserva controlada por la Gerencia y el Comité Directivo.

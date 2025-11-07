# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains technical research and proposal documentation for an obsolescence management program for the **Planta Desaladora Norte (PDN)** in Antofagasta, Chile. The project focuses on modernizing aging desalination infrastructure built in the early 2000s, with emphasis on energy recovery, membrane technology, and pretreatment systems.

**Language**: All documentation is in Spanish.

**Project Type**: Technical research and proposal development (Word documents, PDFs, Markdown)

## Project Structure

```
PROPUESTA DE PROGRAMA OBSOLECENCIA PDN/
├── PROGRAMA OBSOLECENCIA PDN v2.docx      # Main proposal document (Word - source)
├── INFORME FINAL/                          # Markdown conversion + refinements (Nov 2025)
│   ├── README.md                           # Executive summary & TOC
│   ├── INFORME-COMPLETO.md                 # Main business case (validated, 721 lines)
│   ├── REPORTE-AUDITORIA-INTEGRIDAD.md     # 100% integrity certification
│   ├── SOLICITUD A OPERACIONES.pdf         # Data request to Operations (29 parameters)
│   ├── PLAN-ACTUALIZACION-CON-DATOS-REALES.md  # Update plan when data arrives
│   └── anexos/
│       ├── anexo-a-glosario.md             # Technical terms glossary
│       ├── anexo-b-especificaciones.md     # Preliminary specifications
│       ├── anexo-c-casos-estudio.md        # 8 international case studies
│       ├── anexo-d-modelo-financiero.md    # Financial model structure
│       └── anexo-e-documentacion.md        # References & vendor contacts
├── INVESTIGACION/
│   ├── investigacion obsolecencia pdn.md   # Comprehensive technical research (primary reference)
│   ├── Validación Programa Obsolescencia Planta Desaladora gemini.md  # Gemini validation (71 sources)
│   └── Validacion-Claude-Completa.md       # Claude Deep Research validation
├── INVESTIGACION ALICANTE/
│   └── [Case studies and modernization strategies for Alicante plants]
└── ANTECEDENTES ECOAGUA/
    └── [Background on Ecoagua projects and precedents]
```

## Key Technical Domains

### Energy Recovery Devices (ERD)
- **Current state**: Pelton turbine technology (circa 2000)
- **Target technologies**: Isobaric pressure exchangers (PX devices from Energy Recovery Inc., Danfoss iSave, Flowserve FLEX)
- **Key metric**: SEC (Specific Energy Consumption) in kWh/m³
- **Target reduction**: From 4.0-5.5 kWh/m³ to 2.5-3.0 kWh/m³ (30-50% improvement)

### Reverse Osmosis (RO) Membranes
- **Upgrade path**: 2000-era membranes → modern FilmTec/Toray elements
- **Key improvements**: Life extension (3-5 years → 7-10 years), better salt rejection, lower fouling

### Pretreatment Systems
- **Current**: Multimedia filters (anthracite/sand/garnet) + cartridge filters
- **Proposed**: Ultrafiltration (UF) systems for improved SDI control
- **Key metric**: SDI (Silt Density Index) - target <2-3

### Control Systems
- **Modernization**: Legacy PLC/SCADA systems → modern platforms (Allen-Bradley, Siemens)
- **Cybersecurity**: Critical consideration per NIST CSF, IEC 62443

## Important Technical Terminology

- **SEC**: Specific Energy Consumption (kWh/m³) - primary energy efficiency metric
- **SDI**: Silt Density Index - pretreatment quality indicator
- **PoF × CoF**: Probability of Failure × Consequence of Failure - criticality assessment method
- **SWRO**: Seawater Reverse Osmosis
- **IDAM**: Instalación Desaladora de Agua de Mar (seawater desalination plant)
- **ERD**: Energy Recovery Device
- **VFD**: Variable Frequency Drive
- **TDS**: Total Dissolved Solids
- **NTU**: Nephelometric Turbidity Units

## Key Reference Cases

The research focuses on 8+ international retrofit cases, with **Palmachim (Israel)** as the primary reference model for hybrid ERD implementation. Other important cases include:
- Hurghada, Egypt (57% energy reduction)
- Lanzarote IV, Canary Islands (public plant with Pelton turbines)
- Las Palmas III, Gran Canaria (20+ years operation)
- Santa Barbara, California (reactivation after 23 years)

## Primary Research Document

[investigacion obsolecencia pdn.md](INVESTIGACION/investigacion obsolecencia pdn.md) is the main technical reference containing:
- International case studies (line 7-46)
- ERD technology comparison and vendors (line 47-183)
- Pretreatment modernization strategies (line 184-306)
- RO membranes, control systems, pumping, chemicals (line 307-525)
- ISO 55000 methodology and frameworks (line 526-687)
- Implementation roadmap (line 688-781)
- PDN-specific recommendations (line 782-950)

## Common Tasks

When working with this repository, typical tasks might include:

### Research and Analysis
- Comparing vendor specifications (Energy Recovery Inc., Flowserve, Danfoss)
- Analyzing ROI calculations and payback periods
- Benchmarking energy consumption metrics
- Evaluating implementation methodologies (hybrid retrofit, train-by-train, parallel installation)

### Document Editing
All main documents are in Word (.docx) format. When modifying:
- Maintain technical accuracy for specifications and vendor data
- Preserve Spanish technical terminology
- Keep metric units consistent (m³/día, kWh/m³, mg/L, etc.)
- Update references to source documentation when adding new research

### Technical Calculations
Common calculations include:
- Energy savings: (SEC_before - SEC_after) × daily_production × 365 × electricity_cost
- Payback period: investment_cost / annual_savings
- NPV, BCR, IRR for multi-year projects

## Standards and Frameworks Referenced

- **ISO 55000**: Asset management framework
- **WHO Guidelines**: Water quality standards (TDS, boro, pH)
- **IEC 62443**: Industrial cybersecurity
- **NCh 409**: Chilean drinking water quality standard
- **SISS**: Chilean water services regulatory requirements

## Vendor Ecosystem

Key technology providers mentioned:
- **ERD**: Energy Recovery Inc. (PX Q-Series), Flowserve (FLEX), Danfoss (iSave)
- **Membranes**: DuPont FilmTec, Toray, LG Chem
- **UF Systems**: DuPont IntegraTec, Pentair X-Flow, Koch TARGA II
- **Control Systems**: Rockwell (Allen-Bradley), Siemens, Schneider Electric
- **Pumps**: KSB, Sulzer, Danfoss, Flowserve

## Financial Context

Typical investment ranges (based on international benchmarks):
- ERD hybrid retrofit: $4-6M per 10,000 m³/day
- Complete UF pretreatment: $4-8M
- RO membrane replacement: $2-3M
- Control systems: $2-4M
- Total modernization: $13-23M (with 7-12 year payback)

Individual component paybacks: ERD (3-5 years), membranes (2-3 years), UF (2-3 years validated)

---

## INFORME FINAL: Estado y Documentación

### Conversión y Validación (Noviembre 3, 2025)

El documento principal "PROGRAMA OBSOLECENCIA PDN v2.docx" fue convertido a Markdown y refinado mediante validación dual:

**Conversión inicial**:
- 7 archivos Markdown (README + INFORME-COMPLETO + 5 Anexos)
- 100% integridad certificada (todos los datos preservados)
- 102,860 caracteres totales
- 108 tablas (33 originales expandidas para legibilidad)

**Validación dual ejecutada**:
1. **Gemini Deep Research**: 71 fuentes externas independientes validadas
2. **Claude Deep Research**: Análisis interno de consistencia y trazabilidad

**Refinamientos analíticos implementados** (Nov 3, 2025):

1. **Clarificación benchmark Alicante**:
   - Validación técnica: €2.4M ACCIONA digitalización/ciberseguridad
   - Benchmark financiero: Carboneras €40.4M (~$360/m³/día) modernización integral

2. **Disclaimer supuestos preliminares**: Nota explícita línea 20 sobre naturaleza de proyecciones (SEC baseline 4.5 kWh/m³ deriva de modelado teórico, requiere validación Fase I)

3. **Análisis sensibilidad cuantitativo**: Nueva sección 1.3 mostrando:
   - SEC baseline: ±10% = ±$27.9M VAN (variable CRÍTICA)
   - Precio electricidad: ±15% = ±$10.4M VAN
   - CAPEX: ±20% = ±$10.0M VAN
   - WACC: ±1 punto = ±$7.1M VAN

4. **Tabla supuestos críticos** (Sección 5.2.1): 9 supuestos con fuente/metodología y plan validación Fase I

5. **Expansión roadmap Fase I**: Cronograma Gantt mensual (Sección 4.4) con:
   - Línea A (ERD): 3 fases, deliverables específicos
   - Línea B (Integración): Mapeo sinergias, evaluación secuencias
   - Línea C (DCS): 3 escenarios evaluación (evolutivo/reemplazo/capas)
   - Línea D (CIP): 3 escenarios automatización (completo/semi/manual)
   - Hitos decisión: Mes 6 (configuración ERD), Mes 7 (secuencia), Mes 12 (Go/No-Go)

6. **Ventaja presencia local ERI**: Nueva sección 3.5 documentando:
   - Energy Recovery Inc. con oficinas Santiago
   - Instalaciones previas en Antofagasta, Tocopilla, Coquimbo
   - Reduce riesgo implementación (soporte local -50% downtime)

7. **Ajuste proyecciones conservadoras**:
   - UF payback: 2-3 años (validado, vs. <12 meses optimista previo)
   - Membranas RO vida útil: 5-7 años (validado)
   - Precio electricidad: $0.12/kWh proyección + buffer (vs. $0.107/kWh real 2024)

8. **Contexto precio electricidad**: Explicación de supuesto con buffer volatilidad

### Estilo de Escritura Aplicado

**Analítica Humana v4.3** (archivo: `.claude/output-styles/analitica_humana_v4_3.md`):
- Variación sintáctica: Oraciones 15-30 palabras, evita >35-40
- Asimetría estructural: Longitud secciones variable, no simétrica
- Diversidad léxica: Evita repeticiones mecánicas ("revela", "surge tensión", "paradoja aparente")
- Transparencia metodológica: Expone tensiones analíticas ANTES de resolverlas
- Reconocimiento limitaciones: Lenguaje franco permitido (documento consultoría vs. académico)
- Trazabilidad absoluta: Cada número rastreable a fuente verificable

**Prohibiciones críticas aplicadas**:
- ❌ "Aquí surge tensión analítica"
- ❌ "La respuesta no es X, sino Y"
- ❌ "Esto plantea pregunta legítima"
- ❌ Oraciones >80 palabras (marcador crítico IA)
- ❌ Numeración sistemática en TODAS subsecciones

### Métricas Clave del Informe Final

**Business Case (con supuestos preliminares)**:
- VAN (20 años, 7% WACC): **$34.28M** a fecha 0
- TIR: **19.2%**
- Payback: **5.8 años**
- Pérdidas operacionales actuales: **$3.9M anuales** (7.3% ingresos)
- CAPEX total programa: **$24.85M** (4 fases, 6 años)
- Fase I factibilidad: **$1.05M** (12 meses, 4 líneas investigación)

**Supuestos críticos pendientes validación**:
- SEC baseline: 4.5 kWh/m³ (estimado, sensibilidad ±$27.9M)
- Eficiencia sistema recuperación: 65-70% (modelado teórico)
- Producción anual: 17.5M m³
- Tarifa eléctrica: $0.12/kWh (proyección + buffer)

### Solicitud a Operaciones (Nov 3, 2025)

**29 parámetros solicitados** en 2 comunicaciones (Oct 13 + Nov 3):

**Nivel 1 - CRÍTICOS para VAN**:
- SEC real medido (kWh/m³) últimos 12 meses
- Producción agua tratada (m³/mes)
- Consumo eléctrico total (kWh/mes)
- Tarifa eléctrica promedio + volatilidad histórica 24 meses
- Eficiencia sistema recuperación (%)

**Nivel 2 - Dimensionamiento técnico**:
- Perfil presiones completo sistema RO (bar)
- Balance hídrico (caudales alimentación/producto/rechazo)
- Recovery ratio actual (%)
- Calidad agua mar (TDS, temperatura, rangos)
- Configuración turbinas Pelton (número, modelo, horas operacionales)

**Nivel 3 - Validación pérdidas operacionales**:
- Frecuencia limpieza CIP (veces/año)
- Horas-hombre promedio por limpieza
- Downtime bastidor por limpieza
- Rechazo sales actual (%)
- Estado membranas (última fecha reemplazo, vida útil observada)

**Nivel 4 - Contexto estratégico**:
- Tipo contrato eléctrico (PPA/regulada/spot/mixto)
- Cláusulas indexación tarifaria
- Presupuesto anual mantenimiento mayor
- Costo unitario elementos membrana RO

### Plan de Actualización con Datos Reales

**Documento**: [PLAN-ACTUALIZACION-CON-DATOS-REALES.md](INFORME FINAL/PLAN-ACTUALIZACION-CON-DATOS-REALES.md) (21,000+ palabras)

**Sistema de umbrales de decisión**:
- **VERDE** (<5% desviación supuestos): Validación simple, 3-4 días
- **AMARILLO** (5-10% desviación): Ajuste moderado, 5-7 días
- **ROJO** (>10% desviación): Recalcular modelo completo, 8-10 días

**Procedimiento 6 fases**:
1. Recepción y validación datos (Día 1)
2. Análisis de impacto por niveles (Día 2-3)
3. Recálculos financieros si ROJO (Día 4-5)
4. Actualización informe por secciones (Día 6-8)
5. Control de calidad exhaustivo (Día 9)
6. Documentación y archivo (Día 10)

**Secciones mapeadas para actualización**:
- Sección 1.1: Cuantificación pérdidas (SEC, sobrecosto ERD)
- Sección 1.3: VAN, TIR, Payback, análisis sensibilidad
- Sección 2.2: Diagnóstico sistemas (ERD, CIP, membranas)
- Sección 2.3: Consolidación pérdidas operacionales
- Sección 4.2: Alcance Fase I (ajustar según datos ya validados)
- Sección 5.2.1: Tabla supuestos críticos (PRIORITARIA)
- Sección 8: Conclusiones y recomendación

**Umbrales críticos de viabilidad**:
- VAN > $30M → Business case robusto (mantener recomendación)
- VAN $25-30M → Viable con cautela (ajustar énfasis)
- VAN < $25M → Revisar recomendación (estudio más profundo)

### Estado Actual del Proyecto (Nov 3, 2025)

**Completado**:
✅ Conversión Word → Markdown (100% integridad certificada)
✅ Validación dual (Gemini 71 fuentes + Claude Deep Research)
✅ Refinamientos analíticos implementados (10 mejoras)
✅ Solicitud datos a Operaciones enviada (29 parámetros)
✅ Plan actualización preparado (guía exhaustiva 21K palabras)

**Pendiente**:
⏳ Respuesta Operaciones (Nieves Bastidas)
⏳ Análisis brechas (supuestos vs. datos reales)
⏳ Actualización INFORME-COMPLETO.md con datos certificados
⏳ Recálculo VAN/TIR/Payback con inputs reales
⏳ Presentación a stakeholders (Víctor Gutiérrez, Javier Jiménez)

**Próximos pasos inmediatos**:
1. Aguardar respuesta Operaciones (29 parámetros)
2. Al recibir: Ejecutar Fase 1 del plan (Recepción y validación)
3. Determinar escenario (VERDE/AMARILLO/ROJO)
4. Actualizar informe según procedimiento mapeado
5. Control calidad + documentación complementaria
6. Presentación ejecutiva de cambios

### Uso de Este Proyecto

**Para trabajar con el informe final**:
- Archivo principal: [INFORME-COMPLETO.md](INFORME FINAL/INFORME-COMPLETO.md)
- Todo en español, formato Markdown con tablas y enlaces
- Estilo Analítica Humana v4.3 aplicado (transparencia metodológica)
- Supuestos documentados en Sección 5.2.1 (líneas 502-522)

**Para actualizar cuando lleguen datos**:
- Guía: [PLAN-ACTUALIZACION-CON-DATOS-REALES.md](INFORME FINAL/PLAN-ACTUALIZACION-CON-DATOS-REALES.md)
- Seguir procedimiento 6 fases paso a paso
- Usar sistema umbrales VERDE/AMARILLO/ROJO
- Mantener trazabilidad: cada cambio rastreable a dato operacional

**Para consultar validaciones**:
- Gemini: [Validación Programa Obsolescencia Planta Desaladora gemini.md](INVESTIGACION/Validación Programa Obsolescencia Planta Desaladora gemini.md)
- Claude: [Validacion-Claude-Completa.md](INVESTIGACION/Validacion-Claude-Completa.md)
- Auditoría: [REPORTE-AUDITORIA-INTEGRIDAD.md](INFORME FINAL/REPORTE-AUDITORIA-INTEGRIDAD.md)

**Principios de modificación**:
- Trazabilidad absoluta: Cada número rastreable a fuente
- Transparencia metodológica: Documentar supuestos y limitaciones
- Self-contained: Documento se lee como análisis riguroso desde inicio (sin referencias a "versiones previas")
- Estilo v4.3: Mantener variación sintáctica, diversidad léxica, asimetría estructural
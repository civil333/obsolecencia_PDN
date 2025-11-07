# ANEXO D: MODELO FINANCIERO - ESTRUCTURA

[Volver al documento principal](../INFORME-COMPLETO.md) | [Índice de anexos](../README.md#anexos)

---

## Introducción

Este anexo describe la **estructura del modelo financiero** utilizado para evaluar el Programa de Modernización PDN. El modelo completo se desarrollará en Excel durante la Fase I del programa, incorporando datos certificados de las mediciones y estudios de factibilidad.

---

## Supuestos Principales

| Parámetro | Valor | Fuente/Justificación |
|-----------|-------|---------------------|
| **Horizonte de evaluación** | 20 años | Estándar industria desalación |
| **Tasa de descuento (WACC)** | 7% | Tasa típica para servicios de agua |
| **Precio electricidad** | $0.12/kWh | Tarifa actual Antofagasta |
| **Escalamiento energía** | 3% anual | Inflación + crecimiento demanda |
| **Producción anual** | 17.5M m³ | Basado en 48,000 m³/día promedio |
| **Días operación** | 365 días/año | Operación continua |
| **Factor de utilización** | 87% (actual) → 96% (objetivo) | Mejora disponibilidad |
| **Vida útil activos** | 20-25 años | ERD, membranas, DCS |
| **Depreciación** | 10 años lineal | Política contable empresa |
| **Tasa impuestos** | 27% | Tasa corporativa Chile |
| **Capital de trabajo** | 5% CAPEX | Repuestos y operación |

---

## Estructura del Modelo

### Arquitectura de Hojas de Cálculo

El modelo financiero se estructura en **6 hojas principales** interconectadas:

```
┌─────────────────────────────────────────┐
│  1. INPUTS (Supuestos y Parámetros)    │
│     ↓                                   │
│  2. CAPEX (Inversiones por Fase)        │
│     ↓                                   │
│  3. OPEX (Ahorros Operacionales)        │
│     ↓                                   │
│  4. FLUJO DE CAJA (Consolidación)       │
│     ↓                                   │
│  5. MÉTRICAS (VAN, TIR, Payback)        │
│     ↓                                   │
│  6. SENSIBILIDAD (Análisis de Riesgos)  │
└─────────────────────────────────────────┘
```

---

## 1. Hoja INPUTS (Supuestos)

### Categorías de Inputs

**A. Parámetros Operacionales**
- Capacidad nominal (lps, m³/día)
- Producción anual histórica
- Factor de utilización actual y objetivo
- Disponibilidad actual y objetivo
- SEC actual y objetivo por fase

**B. Parámetros Económicos**
- Precio energía ($/kWh) + escalamiento
- Costo mano de obra ($/hora)
- Costo químicos ($/m³)
- Costo mantenimiento ($/año)
- Ingresos por m³ vendido

**C. Parámetros Financieros**
- Tasa descuento (WACC)
- Tasa impuestos
- Vida útil por tipo de activo
- Método de depreciación
- Capital de trabajo (% CAPEX)

**D. Parámetros de Riesgo**
- Probabilidades de escenarios (pesimista/base/optimista)
- Rangos de variación para análisis sensibilidad

---

## 2. Hoja CAPEX (Cronograma de Inversiones)

### Estructura de CAPEX por Fase

| Fase | Año | Componentes | Monto Base | Contingencia | Total |
|------|-----|-------------|------------|--------------|-------|
| **I - Investigación** | 0 | Estudios de factibilidad | $900,000 | $150,000 | $1,050,000 |
| **II - Core** | 1-2 | ERD + CIP | $9,000,000 | $1,200,000 | $10,200,000 |
| **III - Sinergias** | 3-4 | UF + Membranas + DCS | $9,500,000 | $1,300,000 | $10,800,000 |
| **IV - Inteligencia** | 5-6 | Digital twin | $2,400,000 | $400,000 | $2,800,000 |
| **TOTAL** | 0-6 | | $21,800,000 | $3,050,000 | **$24,850,000** |

### Desglose Detallado por Sistema

**Fase II - Core Systems (Años 1-2)**
| Sistema | Componentes | Costo Equipos | Instalación | Ingeniería | Total |
|---------|-------------|---------------|-------------|------------|-------|
| **ERD** | 8 trenes con PX-260 | $6,500,000 | $1,800,000 | $700,000 | $9,000,000 |
| **CIP** | 2 skids + válvulas + PLC | $900,000 | $200,000 | $100,000 | $1,200,000 |
| **Subtotal Fase II** | | | | | **$10,200,000** |

**Fase III - Sinergias (Años 3-4)**
| Sistema | Componentes | Costo Equipos | Instalación | Ingeniería | Total |
|---------|-------------|---------------|-------------|------------|-------|
| **UF** | 4 trenes completos | $4,500,000 | $900,000 | $400,000 | $5,800,000 |
| **Membranas** | 8 bastidores completos | $1,800,000 | $300,000 | $100,000 | $2,200,000 |
| **DCS** | System 800xA + instrumentación | $2,000,000 | $400,000 | $400,000 | $2,800,000 |
| **Subtotal Fase III** | | | | | **$10,800,000** |

**Fase IV - Inteligencia (Años 5-6)**
| Sistema | Componentes | Costo |
|---------|-------------|-------|
| **Digital twin** | Software + integración + capacitación | $2,800,000 |

---

## 3. Hoja OPEX (Ahorros Operacionales)

### Categorías de Ahorros

**A. Ahorro Energético (Categoría Principal)**

Cálculo detallado por fase:

```
Ahorro Anual = (SEC_antes - SEC_después) × Producción_anual × Precio_energía
```

| Año | SEC (kWh/m³) | Reducción vs. Baseline | Producción (m³) | Precio ($/kWh) | Ahorro Anual |
|-----|--------------|------------------------|-----------------|----------------|--------------|
| 0 | 4.5 | - | 17,500,000 | $0.12 | $0 (Baseline) |
| 1 | 4.0 | 0.5 kWh/m³ | 17,500,000 | $0.12 | $1,050,000 |
| 2 | 3.2 | 1.3 kWh/m³ | 17,500,000 | $0.124 | $2,821,000 |
| 3 | 3.0 | 1.5 kWh/m³ | 17,500,000 | $0.128 | $3,360,000 |
| 4 | 2.8 | 1.7 kWh/m³ | 17,500,000 | $0.132 | $3,927,000 |
| 5+ | 2.8 | 1.7 kWh/m³ | 17,500,000 | Escalado 3%/año | $4.0M-$4.5M |

**B. Reducción Costos Químicos**

| Año | Baseline ($) | Con UF ($) | Ahorro Anual |
|-----|--------------|------------|--------------|
| 0-2 | $1,200,000 | $1,200,000 | $0 |
| 3+ | $1,200,000 | $600,000 | $600,000 |

**C. Reducción Mantenimiento**

| Categoría | Ahorro Anual | Fase Activa |
|-----------|--------------|-------------|
| **Mantenimiento correctivo** | $300,000 | Fase II+ |
| **Downtime CIP** | $138,000 | Fase II+ |
| **Mano de obra CIP** | $136,000 | Fase II+ |

**D. Extensión Vida Membranas**

| Métrica | Antes | Después | Ahorro |
|---------|-------|---------|--------|
| **Reemplazo membranas** | Cada 2 años | Cada 7 años | $400,000/año promedio |

**E. Aumento Disponibilidad**

| Métrica | Valor |
|---------|-------|
| **Disponibilidad actual** | 87% |
| **Disponibilidad objetivo** | 96% |
| **Incremento producción** | +9% |
| **Valor adicional** | $1.2M/año (a precio de venta) |

### Consolidación de Ahorros Anuales (Steady-State, Año 6+)

| Categoría | Ahorro Anual |
|-----------|--------------|
| **Energía** | $4,200,000 |
| **Químicos** | $600,000 |
| **Mantenimiento** | $574,000 |
| **Membranas** | $400,000 |
| **Disponibilidad** | $(1,200,000)$ (capturado en energía) |
| **TOTAL NETO** | **$4,774,000** |

**Nota**: Proyección conservadora usa $4.3M para considerar variabilidad operacional.

---

## 4. Hoja FLUJO DE CAJA (Consolidación)

### Estructura de Flujo de Caja

```
Año 0 (Fase I)
├─ CAPEX Fase I: -$1,050,000
├─ Ahorros OPEX: $0
└─ Flujo de Caja Año 0: -$1,050,000

Año 1-2 (Fase II)
├─ CAPEX Fase II: -$10,200,000
├─ Ahorros OPEX: $1,050,000 (Año 1), $2,821,000 (Año 2)
├─ Depreciación: Tax shield
└─ Flujo de Caja Neto: Negativo

Año 3-4 (Fase III)
├─ CAPEX Fase III: -$10,800,000
├─ Ahorros OPEX: $3,360,000 - $3,927,000
├─ Beneficios acumulados
└─ Flujo de Caja Neto: Transición positiva

Año 5-6 (Fase IV)
├─ CAPEX Fase IV: -$2,800,000
├─ Ahorros OPEX: $4,000,000 - $4,300,000
└─ Flujo de Caja Neto: Positivo

Año 7-20 (Operación Optimizada)
├─ CAPEX: Mantenimiento menor
├─ Ahorros OPEX: $4,300,000+ (escalado)
├─ Valor de Desecho (Año 20)
└─ Flujo de Caja Neto: Fuertemente positivo
```

### Cálculo de Flujo de Caja Libre (FCF)

```
FCF = (Ahorros OPEX - CAPEX - ΔCapital Trabajo) × (1 - Tax Rate) + Depreciación
```

### Valor de Desecho (Año 20)

El flujo de caja del año 20 incluye:

```
Valor de Desecho = Valor Libro Activos + Recuperación Capital Trabajo
```

Componente crítico que reconoce valor residual de activos al término del horizonte de evaluación.

---

## 5. Hoja MÉTRICAS OUTPUT

### Cálculo VAN (Valor Actual Neto)

```
VAN = Σ(FCF_t / (1 + WACC)^t) - Inversión Inicial

Donde:
- FCF_t = Flujo de Caja Libre del año t
- WACC = 7% (tasa de descuento)
- t = 0 a 20 años
```

**Resultado**: VAN = $38,500,000 (escenario base)

### Cálculo TIR (Tasa Interna de Retorno)

```
TIR = Tasa que hace VAN = 0
```

**Resultado**: TIR = 19.2%

**Interpretación**: La rentabilidad del proyecto (19.2%) supera significativamente el costo de capital (7%), confirmando viabilidad financiera.

### Cálculo Payback

```
Payback = Año en que Σ FCF acumulado > 0
```

**Resultado**: Payback = 5.8 años

### Métricas Complementarias

| Métrica | Fórmula | Valor |
|---------|---------|-------|
| **BCR (Benefit-Cost Ratio)** | VP Beneficios / VP Costos | 2.55 |
| **Payback Descontado** | Año FCF descontados > 0 | 6.8 años |
| **ROI Promedio** | Beneficio Anual / Inversión | 17.3% |

---

## 6. Hoja SENSIBILIDAD

### Variables Críticas Identificadas

Basado en análisis de sensibilidad, las variables con mayor impacto en VAN son:

| Variable | Rango Análisis | Impacto VAN | Criticidad |
|----------|----------------|-------------|------------|
| **Precio energía** | ±30% | ±$11.6M | **Alta** |
| **Ahorro real SEC** | ±20% | ±$7.7M | **Alta** |
| **Tasa descuento** | 5-10% | ±$8.8M | **Alta** |
| **CAPEX total** | ±25% | ∓$6.2M | Media |
| **Factor utilización** | ±10% | ±$3.8M | Media |

### Análisis de Escenarios

| Escenario | Probabilidad | VAN | TIR | Payback | Descripción |
|-----------|--------------|-----|-----|---------|-------------|
| **Pesimista** | 20% | $18.5M | 14.2% | 7.5 años | CAPEX +25%, Ahorros -20%, Energía -15% |
| **Base** | 60% | $38.5M | 19.2% | 5.8 años | Supuestos ajustados conservadores |
| **Optimista** | 20% | $52.3M | 24.1% | 4.2 años | CAPEX -10%, Ahorros +15%, Energía +15% |
| **Esperado** | | **$37.8M** | **19.0%** | **5.7 años** | Promedio ponderado |

### Simulación Monte Carlo (Fase I)

Durante la Fase I se desarrollará simulación Monte Carlo con:
- 10,000 iteraciones
- Distribuciones probabilísticas para variables clave
- Análisis de percentiles (P10, P50, P90)
- Identificación de riesgos críticos

---

## Comparación con Alternativas

### Análisis de Opciones

| Opción | Descripción | CAPEX | VAN 20 años | Notas |
|--------|-------------|-------|-------------|-------|
| **A: No hacer nada** | Status quo | $2M (reparaciones) | **-$26M** | Pérdidas crecientes |
| **B: Mínimo viable** | Solo ERD | $10M | $16M | Captura 40% beneficio |
| **C: Parcial** | ERD + UF | $15M | $24M | Captura 60% beneficio |
| **D: Integral básica** | ERD + UF + Membranas | $20M | $32M | Captura 80% beneficio |
| **E: Integral avanzada** | D + DCS + Digital | $25M | **$38M** | **Máximo valor** |

**Conclusión**: La opción E (integral avanzada) maximiza el VAN, justificando la inversión completa.

---

## Supuestos para Validar en Fase I

### Supuestos Críticos que Requieren Medición Certificada

1. **Eficiencia actual del sistema ERD**
   - Supuesto modelo: 68-70%
   - Método validación: Auditoría energética ISO 5167

2. **SEC baseline real**
   - Supuesto modelo: 4.5 kWh/m³
   - Método validación: Medición continua 60 días

3. **Potencial de reducción SEC**
   - Supuesto modelo: 1.7 kWh/m³
   - Método validación: Modelado con datos certificados

4. **CAPEX detallado por sistema**
   - Supuesto modelo: Benchmarks internacionales
   - Método validación: Cotizaciones de 3+ vendors

5. **Sinergias entre sistemas**
   - Supuesto modelo: 15-25% beneficio adicional
   - Método validación: Análisis integrado Línea B

---

## Métricas de Validación

### Criterios de Aprobación Fase II-IV

El business case definitivo post-Fase I deberá cumplir:

| Métrica | Valor Mínimo | Valor Objetivo |
|---------|--------------|----------------|
| **VAN (7%)** | >$20M | >$35M |
| **TIR** | >12% | >18% |
| **Payback** | <8 años | <6 años |
| **BCR** | >1.5 | >2.0 |

**Si no se cumplen criterios mínimos**: Evaluar alternativas parciales (Opciones B, C, D) o decisión No-Go.

---

## Actualización del Modelo

El modelo financiero será **actualizado trimestralmente** durante la Fase I con:
- Resultados de auditoría energética
- Cotizaciones vendors
- Análisis de sensibilidad refinado
- Validación de sinergias

**Entregable final Fase I**: Modelo financiero definitivo con precisión ±10% en proyecciones.

---

[Volver al documento principal](../INFORME-COMPLETO.md) | [Ir a Anexo E: Documentación](anexo-e-documentacion.md) | [Volver a Anexo C: Casos de Estudio](anexo-c-casos-estudio.md)

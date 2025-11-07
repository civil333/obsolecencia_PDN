# ANEXO B: ESPECIFICACIONES TÉCNICAS PRELIMINARES

[Volver al documento principal](../INFORME-COMPLETO.md) | [Índice de anexos](../README.md#anexos)

---

**NOTA IMPORTANTE**: Las especificaciones presentadas en este anexo son **preliminares** y se basan en benchmarks internacionales y equipos de referencia. Las especificaciones definitivas se determinarán durante la **Fase I** del programa, después de:

1. Auditoría energética certificada
2. Evaluación de condiciones específicas de PDN
3. Análisis de alternativas tecnológicas
4. Ingeniería de detalle

---

## 1. ERD Tipo Pressure Exchanger - Modelo Referencia PX-260

### Especificaciones Generales

| Parámetro | Valor | Unidad | Justificación |
|-----------|-------|--------|---------------|
| **Capacidad nominal** | 59 | m³/hr | Sub-bastidor 25 lps |
| **Presión máxima operativa** | 80 | bar | 15% sobre presión operativa |
| **Presión operativa típica** | 60-70 | bar | Rango SWRO estándar |
| **Eficiencia certificada** | 96-98 | % | >1,000 instalaciones globales |
| **Material rotor** | Al₂O₃ (Alúmina) | Cerámica | Resistencia a corrosión |
| **Lubricación** | Agua de proceso | - | Sin sistemas auxiliares |
| **Vida útil esperada** | >25 | años | Basado en instalaciones desde 1990s |
| **Mantenimiento programado** | Ninguno | - | Solo inspección visual |
| **Piezas móviles** | 1 (rotor cerámico) | - | Diseño ultra-simple |

### Condiciones de Operación

| Parámetro | Especificación | Notas |
|-----------|----------------|-------|
| **Temperatura agua** | 5-40°C | Rango operativo estándar |
| **Salinidad** | 30,000-45,000 ppm | Agua de mar típica |
| **pH** | 5-11 | Amplio rango |
| **Cloro libre** | <0.1 ppm | Requiere decloración |
| **TSS (sólidos suspendidos)** | <50 ppm | Típico post-pretratamiento |

### Dimensiones y Peso (PX-260)

| Parámetro | Valor |
|-----------|-------|
| **Largo** | 1,524 mm |
| **Ancho** | 533 mm |
| **Alto** | 533 mm |
| **Peso vacío** | ~360 kg |
| **Peso operativo** | ~410 kg |

### Conexiones

| Tipo | Tamaño | Norma |
|------|--------|-------|
| **Entrada salmuera HP** | DN150 | ANSI 150# |
| **Salida salmuera LP** | DN150 | ANSI 150# |
| **Entrada agua mar LP** | DN150 | ANSI 150# |
| **Salida agua mar HP** | DN150 | ANSI 150# |

### Rendimiento Esperado en PDN

| Métrica | Valor Actual (Pelton) | Valor con PX | Mejora |
|---------|----------------------|--------------|--------|
| **Eficiencia sistémica** | 68-72% | 95-96% | +26 pp |
| **Energía recuperada** | ~2.3 kWh/m³ | ~3.2 kWh/m³ | +0.9 kWh/m³ |
| **Consumo neto SEC** | 4.5 kWh/m³ | 2.8 kWh/m³ | -1.7 kWh/m³ |

### Proveedores Calificados

- **Energy Recovery Inc.** (ERI) - San Leandro, CA, USA
  - Modelo: PX-260 Q-Series
  - Soporte regional: Santiago, Chile

- **Danfoss** - Nordborg, Dinamarca
  - Modelo: iSave 50/60
  - Soporte regional: São Paulo, Brasil

- **Flowserve** - Dallas, TX, USA
  - Modelo: FLEX ERD
  - Soporte regional: Santiago, Chile

---

## 2. Sistema Ultrafiltración - Pretratamiento Avanzado

### Especificaciones del Sistema UF

| Parámetro | Especificación | Justificación |
|-----------|----------------|---------------|
| **Tipo de membrana** | Hollow fiber inside-out | Mayor área superficial/volumen |
| **Material** | PVDF hidrofílico | Resistencia química superior |
| **Tamaño de poro** | 0.02 micrones | Estándar UF para SWRO |
| **Configuración** | Módulos presurizados | Mejor control operacional |
| **Flujo de diseño** | 60-80 LMH | Operación óptima para agua mar |
| **Presión operativa** | <2 bar | Bajo consumo energético |
| **Retrolavado** | Automático cada 30-60 min | Controlado por PLC |
| **Limpieza química** | CEB cada 24h, CIP mensual | Mantenimiento programado |

### Rendimiento Esperado

| Métrica | Valor Actual (Cartuchos) | Valor con UF | Mejora |
|---------|--------------------------|--------------|--------|
| **SDI** | 3-5 | <2 | -60% |
| **Turbidez** | <0.5 NTU | <0.1 NTU | -80% |
| **Remoción bacterias** | 99% | 99.9999% (6-log) | +4 órdenes magnitud |
| **Vida útil filtración** | 1-3 meses (cartuchos) | 3-7 años (membranas UF) | +25x |
| **Frecuencia limpieza RO** | 4-6 veces/año | 2-3 veces/año | -50% |

### Dimensionamiento Preliminar para PDN

Para capacidad nominal **625 lps (54,000 m³/día)**:

| Parámetro | Valor |
|-----------|-------|
| **Número de trenes UF** | 4 trenes |
| **Capacidad por tren** | 156 lps (13,500 m³/día) |
| **Módulos por tren** | 40-50 módulos |
| **Área de membrana total** | ~12,000 m² |
| **Footprint estimado** | 150-200 m² |

### Consumo Energético

| Componente | Consumo |
|------------|---------|
| **Bombas alimentación UF** | 0.05-0.08 kWh/m³ |
| **Bombas CEB** | 0.01 kWh/m³ |
| **Compresores air scour** | 0.02 kWh/m³ |
| **TOTAL** | **0.08-0.11 kWh/m³** |

**Nota**: Este consumo adicional se compensa con:
- Reducción de 10-20% en energía RO (mejor pretratamiento)
- Eliminación de bombas de cartuchos
- Mayor recuperación del sistema

### Proveedores Calificados

- **DuPont Water Solutions**
  - Producto: IntegraTec Inside-Out
  - Material: PVDF

- **Pentair X-Flow**
  - Producto: Xiga (hasta 20 bar inline)
  - Configuración: Fibra hueca capilar

- **Koch Membrane Systems**
  - Producto: TARGA II UF
  - Aplicación: Retrofit demostrado

---

## 3. Válvulas Alta Presión CIP - Especificación DN80

### Especificaciones Técnicas

| Característica | Especificación | Norma Aplicable |
|----------------|----------------|-----------------|
| **Tipo** | Ball valve full bore | API 6D |
| **Tamaño nominal** | DN80 (3") | - |
| **Clase de presión** | PN140 / Class 900 | ASME B16.34 |
| **Presión máxima** | 140 bar (2,030 psig) | - |
| **Temperatura** | -20°C a +60°C | Rango operativo |
| **Material cuerpo** | Superdúplex S32750 (UNS S32750) | ASTM A182 |
| **Material bola** | Superdúplex recubierto PTFE | - |
| **Sellos** | PTFE + Viton | Compatibilidad química |
| **Actuación** | Neumática con posicionador | - |
| **Tiempo de actuación** | <5 segundos | Respuesta rápida |
| **Cv** | 195 | Cálculo hidráulico |
| **End connections** | RF (Raised Face) flange | ASME B16.5 |

### Justificación Material Superdúplex

El acero inoxidable superdúplex S32750 ofrece:

- **Resistencia a corrosión**: Superior en ambiente salino
- **Resistencia mecánica**: >550 MPa yield strength
- **Resistencia pitting**: PREN >40
- **Vida útil**: >25 años en servicio SWRO
- **Compatibilidad**: Con todos los químicos CIP estándar

### Configuración Sistema CIP Automatizado

| Componente | Cantidad | Especificación |
|------------|----------|----------------|
| **Válvulas DN80 HP** | 32 unidades | Por especificación arriba |
| **Válvulas DN50 LP** | 16 unidades | PN40, Súper duplex |
| **Skid CIP** | 2 unidades (duty + standby) | Capacidad 15 m³/hr |
| **Tanques químicos** | 4×5 m³ | HDPE, ácido/base/biocida/neutro |
| **Bombas dosificadoras** | 4×2 (duty + standby) | Variable speed |
| **Heat exchanger** | 2 unidades | Calentamiento a 35°C |
| **PLC** | 1 sistema redundante | Allen-Bradley o Siemens |

### Beneficios Esperados

| Métrica | Actual (Manual) | Con Automatización | Mejora |
|---------|-----------------|-------------------|--------|
| **Tiempo de CIP** | 8-12 horas | 4-6 horas | -50% |
| **Horas-hombre/año** | 1,600 | 400 | -75% |
| **Consumo químicos** | Baseline | -20% | Optimización |
| **Downtime bastidor** | 704 hrs/año | 352 hrs/año | -50% |
| **Costo operativo** | $277K/año | $138K/año | -50% |

---

## 4. Membranas RO - Última Generación

### Especificaciones Membranas Frontales (Lead Elements)

**Producto de Referencia**: DuPont FilmTec **BW30-400** o equivalente

| Parámetro | Especificación |
|-----------|----------------|
| **Tipo** | Elemento espiral 8" |
| **Área activa** | 37 m² (400 ft²) |
| **Permeado** | 10.2 m³/día @ test estándar |
| **Rechazo sales** | 99.5% mínimo |
| **Presión máxima** | 41 bar (600 psig) |
| **Temperatura máxima** | 45°C |
| **pH operativo** | 2-11 |
| **pH limpieza** | 1-13 |
| **Resistencia cloro** | <0.1 ppm continuo |
| **Vida útil esperada** | 7-10 años |

### Especificaciones Membranas Finales (Tail Elements)

**Producto de Referencia**: DuPont FilmTec **SW30XLE-400i** o equivalente

| Parámetro | Especificación |
|-----------|----------------|
| **Tipo** | Elemento espiral 8" extra-largo |
| **Área activa** | 41 m² (440 ft²) |
| **Permeado** | 9.8 m³/día @ test estándar |
| **Rechazo sales** | 99.7% mínimo |
| **Rechazo boro** | 95% @ pH 8.0 |
| **Presión máxima** | 69 bar (1,000 psig) |
| **Energía específica** | -15% vs. generación anterior |

### Configuración por Bastidor

Para bastidor típico de 75 lps:

| Parámetro | Valor |
|-----------|-------|
| **Elementos por vessel** | 7 elementos |
| **Configuración** | 4 frontales + 3 finales |
| **Vessels por bastidor** | 5-6 vessels |
| **Total elementos/bastidor** | 35-42 elementos |
| **Reemplazo programado** | Cada 7 años |

### Mejoras vs. Membranas Actuales (Año 2003)

| Métrica | Año 2003 | Actualidad | Mejora |
|---------|----------|-----------|--------|
| **Rechazo sales** | 99.0-99.3% | 99.5-99.7% | +0.4 pp |
| **Productividad** | Baseline | +30% | +30% |
| **Vida útil** | 3-5 años | 7-10 años | +100% |
| **Resistencia fouling** | Baseline | +40% | Menos limpiezas |
| **Consumo energético** | Baseline | -15% | Menor presión |
| **Rechazo boro** | 85% | 95% | +10 pp |

### Proveedores Calificados

- **DuPont Water Solutions** - FilmTec
  - SW30XLE, SW30ULE, BW30-400
  - Fortilife CR100/CR200 (alta resistencia fouling)

- **Toray Industries** - TORAYFIL
  - TM820M-400, TM820L-400
  - Nanotecnología

- **LG Chem** - QUANTUM
  - RE8040-SH, RE8040-TE
  - +20% productividad

---

## 5. Sistema de Control DCS - Migración

### Especificación Sistema Propuesto

**Plataforma de Referencia**: ABB **System 800xA** (evolución de Symphony)

| Componente | Especificación | Justificación |
|------------|----------------|---------------|
| **Controladores** | ABB AC 800M redundantes | Compatibilidad migración |
| **Servidores** | 2×Dell PowerEdge (redundantes) | Alta disponibilidad |
| **Sistema operativo** | Windows Server 2022 | Soporte extendido |
| **HMI** | 800xA Operations (HTML5) | Acceso web moderno |
| **Historiador** | ABB Ability System 800xA | Big data analytics |
| **Red control** | Ethernet redundante 1 Gbps | IEC 61850 |
| **Protocolo** | OPC UA + Modbus TCP | Interoperabilidad |
| **Ciberseguridad** | IEC 62443 compliant | Defensa en profundidad |

### Estrategia de Migración

**Enfoque**: Migración evolutiva (compatible con Symphony existente)

| Fase | Duración | Actividades | Riesgo Downtime |
|------|----------|-------------|----------------|
| **Fase 1** | 3 meses | Instalación paralela, pruebas offline | Nulo |
| **Fase 2** | 2 meses | Migración lazos de control no-críticos | Bajo |
| **Fase 3** | 1 mes | Migración bastidores RO (1 por semana) | Medio |
| **Fase 4** | 1 mes | Comisionamiento y optimización | Bajo |
| **TOTAL** | 7 meses | | |

### Instrumentación Avanzada

| Instrumento | Tipo | Ubicación | Beneficio |
|-------------|------|-----------|-----------|
| **Medidor flujo electromagnético** | Rosemount 8750W | Cada bastidor | Precisión ±0.2% |
| **Transmisores presión** | Rosemount 3051S | HP, LP, diferencial | Diagnóstico avanzado |
| **Analizador conductividad** | Endress+Hauser CLS54D | Permeado/rechazo | 0.01 µS/cm |
| **Analizador cloro** | Hach CL17 | Post-decloración | Protección membranas |
| **Monitor biofouling** | LuminUltra 2nd Generation | Intake | Detección temprana |
| **Analizador TOC** | Shimadzu TOC-4200 | Feed/producto | Calidad integral |

### Características Avanzadas

- **Control predictivo** basado en modelo (MPC)
- **Optimización energética** en tiempo real
- **Detección temprana** de fouling
- **Mantenimiento predictivo** basado en ML
- **Dashboard ejecutivo** con KPIs en tiempo real
- **Integración ERP** para gestión de activos

---

## 6. Digital Twin - Fase IV

### Especificación Conceptual

| Componente | Tecnología | Proveedor Referencia |
|------------|------------|---------------------|
| **Motor de simulación** | Simulación dinámica | Siemens COMOS / AVEVA |
| **Integración datos** | Historiador + SCADA | ABB Ability |
| **Machine Learning** | Modelos predictivos | Azure ML / AWS SageMaker |
| **Visualización 3D** | Gemelo digital visual | Unity / Unreal Engine |
| **Dashboard analytics** | BI avanzado | Power BI / Tableau |

### Casos de Uso

1. **Optimización energética**: Ajuste continuo presión/flujo
2. **Predicción fouling**: Anticipar necesidad de limpieza
3. **Simulación escenarios**: "What-if" analysis
4. **Capacitación**: Entorno de simulación para operadores
5. **Mantenimiento predictivo**: Programación basada en condición
6. **Optimización química**: Dosificación precisa

### ROI Esperado

Basado en caso IDE Carlsbad:
- **Ahorro proyectado**: $1.5M en 5 años
- **Reducción downtime**: 20-40%
- **Optimización química**: 10-15%
- **Extensión vida activos**: 2-3 años adicionales

---

## 7. Resumen de Inversión por Sistema

| Sistema | CAPEX Estimado | % Total | Ahorro Anual |
|---------|---------------|---------|--------------|
| **ERD (PX-260 o equiv.)** | $9-11M | 40% | $2.1M |
| **Sistema UF completo** | $5-7M | 25% | $0.8M |
| **Membranas RO completas** | $2-3M | 10% | $0.6M |
| **CIP automatizado** | $1.5-2M | 7% | $0.3M |
| **DCS modernizado** | $3-4M | 13% | $0.2M |
| **Digital twin** | $1-1.5M | 5% | $0.3M |
| **TOTAL** | **$21.5-28.5M** | **100%** | **$4.3M** |

**Nota**: Rangos preliminares sujetos a validación en Fase I.

---

## 8. Cronograma Preliminar de Implementación

```
Año 0: Fase I - Investigación
├─ Q1-Q2: Auditoría energética + Estudios
├─ Q3-Q4: Análisis alternativas + Business case
└─ Decisión Go/No-Go

Año 1-2: Fase II - Core Systems
├─ ERD: Instalación progresiva (2 bastidores cada 3 meses)
└─ CIP: Implementación durante paradas programadas

Año 3-4: Fase III - Complementary Systems
├─ UF: Instalación paralela, migración gradual
├─ Membranas: Reemplazo programado por bastidor
└─ DCS: Migración evolutiva (7 meses)

Año 5-6: Fase IV - Optimization
└─ Digital twin: Desarrollo e implementación incremental
```

---

**NOTA FINAL**: Todas las especificaciones en este anexo son **preliminares y referenciales**. La Fase I del programa incluye estudios de ingeniería conceptual que definirán especificaciones definitivas adaptadas a las condiciones específicas de PDN.

---

[Volver al documento principal](../INFORME-COMPLETO.md) | [Ir a Anexo C: Casos de Estudio](anexo-c-casos-estudio.md) | [Volver a Anexo A: Glosario](anexo-a-glosario.md)

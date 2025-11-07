# PLAN DE ACTUALIZACIÓN DEL INFORME FINAL CON DATOS REALES DE OPERACIÓN

**Fecha creación**: 3 de Noviembre de 2025
**Autor**: Luis Rivera González
**Propósito**: Guía sistemática para actualizar INFORME-COMPLETO.md cuando operaciones proporcione datos reales

---

## 📋 CONTEXTO Y ALCANCE

### Situación Actual

El [INFORME-COMPLETO.md](INFORME-COMPLETO.md) fue desarrollado con **supuestos preliminares** basados en:
- Análisis de consumo histórico agregado
- Modelado teórico de sistemas Pelton con 22 años de operación
- Benchmarks internacionales de plantas comparables
- Estimaciones conservadoras de costos operacionales

La **Sección 5.2.1 "Supuestos Críticos"** documenta explícitamente que estos valores requieren validación mediante medición certificada, función que se asignó a la Fase I.

### Cambio de Estrategia

La solicitud a operaciones del 13 de octubre y su complemento del 3 de noviembre solicitan **datos reales actuales** que permitirán:
1. **Adelantar validación**: Obtener línea base real ANTES de aprobar Fase I
2. **Reducir incertidumbre**: Convertir estimaciones en datos certificados
3. **Robustecer business case**: VAN basado en SEC medido, no modelado
4. **Priorizar Fase I**: Identificar qué líneas de investigación requieren mayor profundidad

### Alcance de Este Documento

Este plan NO actualiza el informe. Define **qué, cómo y cuándo actualizar** cuando lleguen los datos de operaciones.

---

## 🎯 CLASIFICACIÓN DE DATOS SOLICITADOS POR CRITICIDAD

### Nivel 1: CRÍTICOS PARA VAN (Impacto Financiero Directo)

Estos datos, si difieren significativamente de los supuestos, **requieren recalcular todo el modelo financiero**.

| Dato Solicitado | Supuesto Actual en Informe | Sensibilidad VAN | Umbral de Alerta |
|-----------------|---------------------------|------------------|------------------|
| **SEC real medido** (kWh/m³) | 4.5 kWh/m³ (estimado) | ±10% = ±$27.9M | >4.7 o <4.3 kWh/m³ |
| **Producción anual real** (m³) | 17.5M m³ (promedio histórico) | ±5% = ±$2.1M | >18.4M o <16.6M m³ |
| **Tarifa eléctrica real promedio** | $0.12/kWh (proyección + buffer) | ±15% = ±$10.4M | <$0.102 o >$0.138/kWh |
| **Eficiencia sistema recuperación** | 65-70% (modelado teórico) | Variable según SEC | <62% o >73% |

**Acción si se cruza umbral**: Recalcular VAN, TIR, Payback. Actualizar secciones 1.3, 5.2, 8.1.

### Nivel 2: IMPORTANTES PARA DIMENSIONAMIENTO (Impacto Técnico)

Estos datos **no cambian el VAN directamente**, pero afectan la viabilidad técnica y el diseño conceptual de soluciones.

| Dato Solicitado | Uso en Informe | Impacto Si Difiere |
|-----------------|----------------|-------------------|
| **Caudal rechazo total** (m³/h) | Dimensionamiento ERD Fase I | Cambia CAPEX estimado ERD |
| **Perfil presiones completo** | Cálculo diferencial energético | Valida o ajusta 1.0 kWh/m³ diferencial |
| **Recovery ratio actual** (%) | Balance hídrico | Afecta dimensionamiento membranas |
| **TDS y temperatura agua mar** | Condiciones operación | Explica variaciones estacionales SEC |
| **Número y modelo turbinas Pelton** | Especificaciones técnicas | Valida configuración híbrida viable |

**Acción si difiere**: Actualizar especificaciones técnicas en Parte I (Diagnóstico), Parte III (Fase I), y Anexo B.

### Nivel 3: VALIDACIÓN OPERACIONAL (Impacto en Pérdidas Cuantificadas)

Estos datos validan o ajustan las **pérdidas operacionales** de $3.9M anuales.

| Dato Solicitado | Pérdida Estimada Actual | Uso en Informe |
|-----------------|------------------------|----------------|
| **Frecuencia limpieza CIP** | 4-6 veces/año por bastidor | Valida 704 hrs downtime |
| **Horas-hombre CIP** | 1,600 hrs/año | Valida $277K pérdida CIP |
| **Rechazo sales actual** | 98.5% | Valida estado membranas |
| **Disponibilidad operacional** | 87% estimado | Valida o ajusta baseline |
| **Presupuesto mantenimiento mayor** | No especificado | Contexto para CAPEX propuesto |

**Acción si difiere**: Actualizar Sección 2.3 "Consolidación de Pérdidas Operacionales".

### Nivel 4: CONTEXTO ESTRATÉGICO (Información Complementaria)

Estos datos **enriquecen el análisis** pero no cambian cifras clave.

| Dato Solicitado | Uso en Informe |
|-----------------|----------------|
| **Tipo contrato eléctrico** | Análisis riesgo volatilidad tarifaria |
| **Cláusula indexación tarifaria** | Sensibilidad futura precio electricidad |
| **Volatilidad histórica tarifa (24 meses)** | Gráfica tendencia + análisis riesgo |
| **Última fecha reemplazo membranas** | Valida ciclo vida 5-7 años |
| **Horas operacionales acumuladas turbinas** | Estado degradación, vida útil remanente |

**Acción**: Agregar como análisis complementario o en anexos, sin modificar conclusiones principales.

---

## 🔄 PROCEDIMIENTO DE ACTUALIZACIÓN POR SECCIÓN DEL INFORME

### 1. RESUMEN EJECUTIVO (Sección 1.1 - 1.4)

#### 1.1 Cuantificación de Pérdidas Operacionales Actuales

**Datos de operaciones que impactan esta sección**:
- SEC real medido (kWh/m³)
- Producción anual real (m³/año)
- Eficiencia sistema recuperación (%)
- Tarifa eléctrica promedio real ($/kWh)

**Procedimiento de actualización**:

```
PASO 1: Calcular SEC real promedio
- Tomar datos mensuales últimos 12 meses
- Calcular: SEC_real = Σ(Consumo_kWh) / Σ(Producción_m³)
- Calcular desviación estándar para estimar variabilidad

PASO 2: Comparar con supuesto actual (4.5 kWh/m³)
- Si |SEC_real - 4.5| < 0.2 kWh/m³ → Supuesto validado
- Si |SEC_real - 4.5| > 0.2 kWh/m³ → CRÍTICO, recalcular todo

PASO 3: Recalcular sobrecosto energético ERD
- Diferencial_real = SEC_real - SEC_objetivo (2.8 kWh/m³)
- Sobrecosto_anual = Producción_real × Diferencial_real × Tarifa_real
- Actualizar línea 26-28 del informe

PASO 4: Actualizar disclaimer de supuestos (línea 20)
- Cambiar "derivan de análisis de consumo histórico y modelado teórico"
- Por: "derivan de mediciones operacionales proporcionadas por Operaciones (promedio 12 meses)"
```

**Secciones a modificar**:
- Línea 20: Disclaimer de supuestos preliminares
- Línea 26-28: Cálculo sobrecosto energético $2.1M
- Línea 18-19: Pérdidas totales $4.2M anuales (si cambia sobrecosto ERD)

#### 1.3 Estructura del Programa y Métricas Financieras

**Datos de operaciones que impactan esta sección**:
- SEC real (impacta ahorro anual)
- Tarifa eléctrica real (impacta ahorro anual)
- Producción anual real (impacta ahorro anual)

**Procedimiento de actualización**:

```
PASO 1: Recalcular ahorro anual steady-state
- Diferencial_energético_real = SEC_real - SEC_objetivo
- Ahorro_anual = Producción_real × Diferencial_real × Tarifa_real
- Actualizar línea 69 (actualmente $4.3M)

PASO 2: Recalcular VAN, TIR, Payback
- Usar modelo financiero con nuevos inputs
- VAN = Σ(Ahorro_anual_t / (1+WACC)^t) - CAPEX_total
- Actualizar tabla líneas 64-70

PASO 3: Recalcular VAN a fecha 0
- VAN_fecha_0 = VAN_esperado_año_1 / 1.07 - $1.05M
- Actualizar líneas 74-78

PASO 4: CRÍTICO - Revisar conclusión sobre viabilidad
- Si VAN_nuevo < $25M → Requiere análisis profundo
- Si VAN_nuevo $25-35M → Business case sólido, mantener
- Si VAN_nuevo > $35M → Business case muy robusto
```

**Secciones a modificar**:
- Líneas 64-70: Tabla métricas financieras
- Líneas 74-78: Cálculo VAN a fecha 0
- Línea 78: Conclusión sobre viabilidad económica

#### 1.3 (Nueva) Análisis de Sensibilidad: Variables Críticas

**Datos de operaciones que impactan esta sección**:
- SEC real (input central)
- Tarifa eléctrica real + volatilidad histórica
- Producción real + variabilidad

**Procedimiento de actualización**:

```
PASO 1: Actualizar tabla de sensibilidad (líneas 84-89)
- Escenario Base: Usar SEC_real en vez de 4.5 kWh/m³
- Recalcular swings para ±10% sobre SEC_real
- Actualizar columna "Impacto en VAN"

PASO 2: Revisar conclusión de sensibilidad (líneas 91-97)
- Si SEC_real muy diferente de 4.5, ajustar narrativa
- Si volatilidad tarifaria alta (>20% rango), agregar análisis de riesgo
- Mantener conclusión: "SEC baseline es variable más crítica"

PASO 3: Agregar volatilidad tarifaria observada
- Si operaciones proporciona serie 24 meses, calcular CV (coef. variación)
- CV = σ(tarifa) / μ(tarifa)
- Si CV > 15% → Agregar nota sobre riesgo volatilidad tarifaria
```

**Secciones a modificar**:
- Líneas 84-89: Tabla de sensibilidad (valores base)
- Líneas 91-105: Análisis narrativo de sensibilidad

---

### 2. PARTE I: DIAGNÓSTICO DE INEFICIENCIAS (Sección 2.1 - 2.4)

#### 2.2.1 Sistema de Recuperación de Energía

**Datos de operaciones que impactan esta sección**:
- Eficiencia sistema recuperación medida (%)
- Presión entrada/salida turbinas (bar)
- Caudal salmuera por turbina (m³/h)
- Número turbinas, modelo/fabricante
- Horas operacionales acumuladas

**Procedimiento de actualización**:

```
PASO 1: Validar eficiencia sistémica estimada (65-70%)
- Si operaciones proporciona eficiencia calculada → Usar directamente
- Si NO proporciona → Calcular desde datos de presión:
  η_recuperación ≈ (P_entrada - P_salida) / P_entrada × η_mecánica
- Comparar con rango 65-70% estimado

PASO 2: Actualizar cadena de eficiencia (líneas 126-133)
- Reemplazar valores estimados por medidos
- Si eficiencia real < 62% → Agregar análisis de degradación acelerada
- Si eficiencia real > 73% → Revisar potencial de mejora (puede ser menor)

PASO 3: Recalcular diferencial realista (líneas 139-146)
- Diferencial_consumo = SEC_real - SEC_objetivo
- Recalcular sobrecosto anual con datos reales
- Actualizar tabla líneas 139-146
```

**Secciones a modificar**:
- Líneas 126-133: Tabla cadena de eficiencia
- Líneas 139-146: Tabla cuantificación impacto financiero
- Línea 124: Texto descriptivo de eficiencia sistémica

#### 2.2.3 Sistema CIP Manual

**Datos de operaciones que impactan esta sección**:
- Total limpiezas ejecutadas (cantidad/año)
- Horas-hombre promedio por limpieza (hrs)
- Tiempo parada bastidor por limpieza (hrs)
- Procedimiento actual (manual/semi-auto/auto)

**Procedimiento de actualización**:

```
PASO 1: Validar horas-hombre anuales (1,600 hrs estimadas)
- HH_real = Limpiezas_año × HH_por_limpieza
- Comparar con 1,600 hrs estimadas
- Si difiere >20% → Recalcular costo mano de obra

PASO 2: Validar downtime (704 hrs estimadas)
- Downtime_real = Limpiezas_año × Tiempo_parada_promedio
- Comparar con 704 hrs estimadas
- Si difiere >20% → Recalcular producción perdida

PASO 3: Recalcular costos operacionales CIP (líneas 176-182)
- Actualizar tabla con datos reales
- Mantener metodología de cálculo, cambiar inputs
```

**Secciones a modificar**:
- Líneas 176-182: Tabla cuantificación costos CIP
- Línea 35: Resumen ejecutivo sobre CIP manual

#### 2.2.4 Sistema de Membranas

**Datos de operaciones que impactan esta sección**:
- Rechazo de sales actual (%)
- Frecuencia limpieza CIP (veces/año por bastidor)
- Última fecha reemplazo masivo
- Número total de bastidores

**Procedimiento de actualización**:

```
PASO 1: Validar estado membranas
- Si rechazo < 98% → Membranas degradadas, validar reemplazo inminente
- Si frecuencia CIP > 6 veces/año → Fouling acelerado, validar UF crítico
- Calcular años desde último reemplazo masivo

PASO 2: Revisar vida útil proyectada (línea 195)
- Si último reemplazo hace >5 años y rechazo >98.5% → Vida útil mejor estimada
- Si último reemplazo hace <3 años y rechazo <98% → Degradación acelerada
- Actualizar supuesto "vida útil 5-7 años" en Sección 5.2.1

PASO 3: Validar costo anual $800K (línea 197)
- Costo_anual_real = (Elementos_totales / Vida_útil_real) × Costo_elemento
- Si operaciones proporciona costo unitario → Usar dato real
```

**Secciones a modificar**:
- Líneas 189-197: Tabla estado membranas
- Línea 632 (Sección 5.2.1): Supuesto vida útil membranas

#### 2.3 Consolidación de Pérdidas Operacionales

**Datos de operaciones que impactan esta sección**:
- Todos los anteriores (SEC, CIP, membranas, downtime)

**Procedimiento de actualización**:

```
PASO 1: Recalcular tabla consolidada (líneas 224-232)
- Energía (ERD): Usar sobrecosto recalculado con SEC real
- Químicos: Validar con datos CIP reales
- Mantenimiento: Validar con presupuesto anual proporcionado
- Downtime CIP: Usar downtime real medido
- Membranas: Usar costo real si disponible

PASO 2: Recalcular total de pérdidas
- TOTAL_real = Σ(Pérdidas_recalculadas)
- Actualizar línea 232
- Recalcular % sobre ingresos (línea 232)

PASO 3: Revisar narrativa "Análisis Profundo" (líneas 236-258)
- Mantener estructura (dominancia ERD, interdependencias, sensibilidad CIP)
- Actualizar porcentajes y valores con datos reales
- Si pérdidas totales < $3.5M → Revisar umbral ISO 55000 (5% de ingresos)
```

**Secciones a modificar**:
- Líneas 224-232: Tabla consolidación pérdidas
- Líneas 236-258: Análisis profundo de consolidación
- Línea 258: Conclusión de pérdidas

#### 2.4 Proyección de Costos sin Intervención

**Datos de operaciones que impactan esta sección**:
- Pérdidas anuales recalculadas (de sección 2.3)

**Procedimiento de actualización**:

```
PASO 1: Recalcular tabla proyección 6 años (líneas 265-273)
- Año 1 = Pérdidas_reales × 1.05
- Aplicar deterioro 5% anual compuesto
- Recalcular acumulado 6 años

PASO 2: Revisar conclusión crítica (línea 275)
- Si acumulado 6 años > $24.85M → Mantener conclusión
- Si acumulado 6 años < $24.85M pero > $20M → Ajustar narrativa, mantener justificación
- Si acumulado 6 años < $20M → CRÍTICO, revisar viabilidad business case
```

**Secciones a modificar**:
- Líneas 265-273: Tabla proyección 6 años
- Línea 275: Conclusión crítica sobre justificación económica

---

### 3. PARTE II: VALIDACIÓN MEDIANTE CASOS INTERNACIONALES (Sección 3.1 - 3.5)

**Impacto de datos reales**: BAJO
Esta parte se basa en benchmarks externos, no en datos operacionales de PDN.

**Actualización menor requerida**:
- Si SEC real de PDN es muy diferente de 4.5 kWh/m³, ajustar comparaciones en Sección 3.3 (líneas 327-366)
- Ejemplo: Si SEC_real = 4.8 kWh/m³, PDN pasa de "segundo peor" a "peor de la muestra"

---

### 4. PARTE III: PROGRAMA DE INVESTIGACIÓN FASE I (Sección 4.1 - 4.4)

#### 4.2.2 Línea de Investigación A: Estudio de Alternativas ERD

**Datos de operaciones que impactan esta sección**:
- Caudal rechazo total (m³/h)
- Presión rechazo disponible (bar)
- Perfil presiones sistema RO
- Eficiencia sistema recuperación actual

**Procedimiento de actualización**:

```
PASO 1: Actualizar alcance de auditoría energética (líneas 443-448)
- Si operaciones proporciona eficiencia medida → Reducir alcance auditoría
- Cambiar "Establecer eficiencia real medida" por "Validar eficiencia reportada y segregar pérdidas"
- Mantener 60 días medición para validar variabilidad estacional

PASO 2: Ajustar dimensionamiento escenarios ERD (líneas 419-423)
- Usar caudal_rechazo_real para validar capacidades PX-260
- Si caudal > 1,200 m³/h → Considerar PX-Q300 en vez de PX-260
- Actualizar rangos CAPEX si es necesario

PASO 3: Revisar pregunta central (línea 439)
- Si eficiencia real ya conocida → Cambiar énfasis
- De: "¿Cuál es la eficiencia real?"
- A: "¿Qué configuración maximiza valor dado eficiencia confirmada de XX%?"
```

**Secciones a modificar**:
- Líneas 439-440: Pregunta central Línea A
- Líneas 443-448: Fase A.1 auditoría energética
- Líneas 419-423: Tabla escenarios ERD

#### 4.2.3 Línea de Investigación B: Análisis de Integración

**Datos de operaciones que impactan esta sección**:
- Frecuencia CIP real
- Recovery ratio actual
- Balance hídrico completo

**Procedimiento de actualización**:

```
PASO 1: Validar sinergias cuantificadas (líneas 444-448)
- Si frecuencia CIP real muy alta → Fortalecer caso UF
- Si recovery ratio bajo (<40%) → Agregar sinergia UF+membranas en recovery

PASO 2: Actualizar deliverables (líneas 450-455)
- Especificar: "Validar sinergias usando datos operacionales reales proporcionados"
```

**Secciones a modificar**:
- Líneas 450-455: Deliverables específicos Línea B

#### 4.4 Cronograma Integrado Fase I

**Datos de operaciones que impactan esta sección**:
- Disponibilidad operacional real (%)
- Variabilidad estacional (TDS, temperatura, demanda)

**Procedimiento de actualización**:

```
PASO 1: Ajustar timing instalación instrumentación (Mes 1)
- Si disponibilidad < 85% → Considerar ventana de mantenimiento programado
- Si variabilidad estacional alta → Extender medición a 90 días (incluir 2 estaciones)

PASO 2: Revisar hito Mes 6 (líneas 579-581)
- Si eficiencia ERD ya conocida con datos operaciones → Adelantar decisión configuración
- Mantener validación mediante medición continua 60 días
```

**Secciones a modificar**:
- Líneas 565-577: Cronograma Gantt Fase I
- Líneas 579-589: Hitos de decisión críticos

---

### 5. PARTE IV: PROGRAMA DE IMPLEMENTACIÓN (Sección 5.1 - 5.5)

#### 5.2 Evaluación Financiera del Programa

**Datos de operaciones que impactan esta sección**:
- SEC real
- Tarifa eléctrica real
- Producción anual real

**Procedimiento de actualización**:

```
PASO 1: Recalcular escenarios probabilísticos (líneas 611-616)
- Pesimista: SEC_real + 10%, Tarifa -15%, CAPEX +25%
- Base: SEC_real, Tarifa_real, CAPEX base
- Optimista: SEC_real - 10%, Tarifa +10%, CAPEX -15%
- Recalcular VAN, TIR, Payback para cada escenario

PASO 2: Recalcular VAN esperado
- VAN_esperado = 0.20×VAN_pesimista + 0.60×VAN_base + 0.20×VAN_optimista
- Actualizar línea 498

PASO 3: CRÍTICO - Revisar validación viabilidad (línea 500)
- Si VAN_base < $30M → Ajustar narrativa
- Mantener conclusión solo si VAN_base > $25M
```

**Secciones a modificar**:
- Líneas 611-616: Tabla escenarios probabilísticos
- Línea 498: VAN esperado
- Línea 500: Conclusión sobre viabilidad

#### 5.2.1 Supuestos Críticos del Modelo Financiero

**Datos de operaciones que impactan esta sección**: TODOS

**Procedimiento de actualización**:

```
PASO 1: Actualizar tabla completa de supuestos (líneas 624-634)
- Columna "Valor Base": Reemplazar estimaciones por mediciones reales
- Columna "Fuente/Metodología": Cambiar por "Datos operacionales PDN (prom. 12 meses)"
- Columna "Validación Fase I": Ajustar alcance según lo ya validado

PASO 2: Actualizar nota metodológica (líneas 636-640)
- Cambiar "Corresponde ser franco sobre naturaleza preliminar"
- Por: "Los supuestos han sido validados con datos operacionales reales proporcionados por Operaciones"
- Revisar banda de incertidumbre: Si SEC real conocido, reducir de ±$28M a ±$8M

PASO 3: Identificar supuestos que AÚN requieren Fase I
- Listar explícitamente qué supuestos ya están validados
- Qué supuestos aún requieren auditoría Fase I (ej: sinergias, curvas eficiencia)
```

**Secciones a modificar**:
- Líneas 624-634: Tabla completa de supuestos críticos
- Líneas 636-640: Nota metodológica sobre transparencia
- TODO el texto: Cambiar "preliminar" por "validado con datos operacionales"

#### 5.3 Cronograma de Captura de Valor

**Datos de operaciones que impactan esta sección**:
- Ahorro anual recalculado (depende de SEC real)

**Procedimiento de actualización**:

```
PASO 1: Recalcular tabla cronograma (líneas 646-651)
- Año 1: Ahorro_incremental = (SEC_real - SEC_año1) × Producción × Tarifa
- Mantener estructura por fases, actualizar valores
- Recalcular ahorro acumulado año 6+

PASO 2: Validar coherencia con VAN
- Ahorro_steady_state debe igualar valor usado en cálculo VAN
```

**Secciones a modificar**:
- Líneas 646-651: Tabla cronograma captura valor

---

### 6. PARTE V: ESTRUCTURA DE GOBERNANZA (Sección 6.1 - 6.4)

**Impacto de datos reales**: BAJO
Esta parte es estructural, no depende de datos operacionales.

**Sin actualizaciones requeridas**.

---

### 7. JUSTIFICACIÓN DEL TIMING (Sección 7.1 - 7.5)

#### 7.1 Cuantificación del Costo de Oportunidad por Demora

**Datos de operaciones que impactan esta sección**:
- Pérdidas operacionales recalculadas

**Procedimiento de actualización**:

```
PASO 1: Recalcular costo mensual de demora (línea 605)
- Costo_mensual = Pérdidas_anuales_reales / 12
- Actualizar $325,000 por valor real

PASO 2: Recalcular tabla escenarios demora (líneas 607-611)
- Multiplicar costo mensual real × meses demora
```

**Secciones a modificar**:
- Línea 605: Costo mensual de demora
- Líneas 607-611: Tabla escenarios de demora

---

### 8. CONCLUSIÓN (Sección 8.1 - 8.2)

#### 8.1 Tres Conclusiones Analíticas Fundamentales

**Datos de operaciones que impactan esta sección**:
- Todos (síntesis final)

**Procedimiento de actualización**:

```
PASO 1: Revisar Conclusión 1 (líneas 659-661)
- Actualizar: "$3.9M anuales" por valor recalculado
- Actualizar: "7.3% de ingresos" por porcentaje recalculado
- Mantener referencia umbral 5% ISO 55000 si aplica

PASO 2: Revisar Conclusión 2 (líneas 667-671)
- Si SEC real ya conocido, FORTALECER Fase I en vez de debilitar
- Cambiar énfasis: "Fase I validará mediante instrumentación el potencial de mejora sobre baseline confirmado"
- Mantener estructura árbol de decisión

PASO 3: Revisar Conclusión 3 (líneas 675-681)
- Actualizar VAN esperado con valor recalculado
- Actualizar TIR si cambió significativamente
- Mantener conclusión viabilidad económica solo si VAN > $25M

PASO 4: CRÍTICO - Revisar tono general
- Si datos reales FORTALECEN business case → Enfatizar robustez validada
- Si datos reales DEBILITAN business case → Mantener transparencia, ajustar expectativas
```

**Secciones a modificar**:
- Líneas 659-661: Conclusión 1 sobre pérdidas
- Líneas 667-671: Conclusión 2 sobre Fase I
- Líneas 675-681: Conclusión 3 sobre viabilidad económica

#### 8.2 Recomendación

**Datos de operaciones que impactan esta sección**:
- VAN recalculado (determina si mantener recomendación)

**Procedimiento de actualización**:

```
PASO 1: Evaluar si mantener recomendación "Aprobar Fase I"
- Si VAN_nuevo > $25M → Mantener recomendación sin cambios
- Si VAN_nuevo $20-25M → Mantener recomendación, agregar cautela
- Si VAN_nuevo < $20M → REVISAR RECOMENDACIÓN, considerar estudio más limitado

PASO 2: Actualizar énfasis Fase I (líneas 692-696)
- Si SEC real ya conocido → Cambiar énfasis
- De: "Medición certificada eficiencia actual"
- A: "Validación de potencial de mejora y dimensionamiento preciso"

PASO 3: Actualizar valor opción "Testear" (línea 699)
- Si incertidumbre reducida con datos operaciones → Cuantificar
- Ejemplo: "Reducción de incertidumbre de ±$28M a ±$8M"
```

**Secciones a modificar**:
- Líneas 687-696: Recomendación de aprobar Fase I
- Líneas 692-696: Énfasis específico en qué medir
- Línea 699: Valor de la opción "Testear"

---

## 📊 PROCEDIMIENTO DE INTEGRACIÓN DE DATOS

### Paso a Paso al Recibir Respuesta de Operaciones

#### FASE 1: RECEPCIÓN Y VALIDACIÓN (Día 1)

```
□ Crear folder "DATOS-OPERACIONES" en INFORME FINAL/
□ Guardar email respuesta como PDF
□ Extraer datos a Excel/CSV con siguiente estructura:
  - Hoja 1: Datos mensuales (producción, consumo, SEC)
  - Hoja 2: Datos sistema ERD (presiones, caudales, eficiencia)
  - Hoja 3: Datos CIP (frecuencia, horas, costos)
  - Hoja 4: Datos membranas (rechazo, limpiezas, vida útil)
  - Hoja 5: Datos económicos (tarifa, costos unitarios)
  - Hoja 6: Balance hídrico (caudales, recovery ratio)
  - Hoja 7: Calidad agua mar (TDS, temperatura)

□ Validar completitud de respuesta:
  - Marcar en checklist qué datos se recibieron
  - Identificar datos faltantes (solicitar complemento si críticos)

□ Validar calidad de datos:
  - Verificar unidades (m³/h vs m³/día, bar vs psi, etc.)
  - Buscar outliers o inconsistencias (ej: SEC mensual > 6 kWh/m³)
  - Calcular coherencia interna (ej: SEC calculado vs reportado)
```

#### FASE 2: ANÁLISIS DE IMPACTO (Día 2-3)

```
□ ANÁLISIS NIVEL 1 - Datos críticos para VAN:

  1. SEC real vs. estimado:
     □ Calcular: SEC_real_promedio = Σ(Consumo)/Σ(Producción)
     □ Calcular: Desviación = |SEC_real - 4.5| / 4.5 × 100%
     □ Si Desviación < 5% → VERDE (supuesto validado)
     □ Si Desviación 5-10% → AMARILLO (ajuste menor)
     □ Si Desviación > 10% → ROJO (recalcular todo)

  2. Tarifa eléctrica real vs. estimada:
     □ Calcular: Tarifa_promedio_24m (si disponible)
     □ Calcular: Volatilidad = σ(tarifa) / μ(tarifa)
     □ Si |Tarifa_real - 0.12| < $0.01 → VERDE
     □ Si |Tarifa_real - 0.12| $0.01-0.02 → AMARILLO
     □ Si |Tarifa_real - 0.12| > $0.02 → ROJO

  3. Producción anual real vs. estimada:
     □ Calcular: Producción_anual = Σ(Producción_mensual)
     □ Si |Producción_real - 17.5M| < 1M → VERDE
     □ Si |Producción_real - 17.5M| 1-2M → AMARILLO
     □ Si |Producción_real - 17.5M| > 2M → ROJO

  4. Eficiencia sistema recuperación:
     □ Si proporcionada directamente → Usar
     □ Si NO → Calcular desde presiones
     □ Si |Eficiencia_real - 67.5%| < 5% → VERDE
     □ Si |Eficiencia_real - 67.5%| 5-10% → AMARILLO
     □ Si |Eficiencia_real - 67.5%| > 10% → ROJO

□ ANÁLISIS NIVEL 2 - Datos importantes dimensionamiento:
  □ Validar caudal rechazo total para dimensionar ERD
  □ Validar perfil presiones para calcular energía recuperable
  □ Validar recovery ratio para balance hídrico
  □ Documentar en Excel hoja "Validaciones Técnicas"

□ ANÁLISIS NIVEL 3 - Datos pérdidas operacionales:
  □ Recalcular cada categoría de pérdida con datos reales
  □ Documentar variaciones significativas (>15%)
  □ Preparar tabla comparativa: Estimado vs Real vs Δ%

□ DECISIÓN ESTRATÉGICA:
  □ Si TODOS Nivel 1 = VERDE → Actualización menor
  □ Si ALGUNO Nivel 1 = ROJO → Recalcular modelo financiero completo
  □ Documentar decisión en memo interno
```

#### FASE 3: RECALCULOS FINANCIEROS (Día 4-5, solo si ROJO en Nivel 1)

```
□ Crear modelo financiero actualizado:

  INPUTS:
  - SEC_real
  - Tarifa_real
  - Producción_real
  - Eficiencia_ERD_real
  - CAPEX (mantener $24.85M, validar en Fase I)
  - WACC (mantener 7%, validar con CFO)

  CÁLCULOS:
  1. Diferencial energético:
     Δ_SEC = SEC_real - SEC_objetivo

  2. Ahorro anual steady-state:
     Ahorro = Producción_real × Δ_SEC × Tarifa_real

  3. Flujos de caja 20 años:
     Año 0: -$1.05M (Fase I)
     Años 1-2: -$10.2M (Fase II) + Ahorro parcial
     Años 3-4: -$10.8M (Fase III) + Ahorro incremental
     Años 5-6: -$2.8M (Fase IV) + Ahorro incremental
     Años 7-20: Ahorro_steady_state

  4. VAN:
     VAN = Σ(FC_t / (1+WACC)^t)

  5. TIR:
     Solver: Σ(FC_t / (1+TIR)^t) = 0

  6. Payback:
     Año donde Σ(FC_acumulado) > 0

  OUTPUTS:
  - VAN_nuevo
  - TIR_nueva
  - Payback_nuevo
  - Análisis sensibilidad actualizado

□ Documentar cambios:
  - Tabla comparativa: VAN anterior vs VAN nuevo
  - Explicación de variaciones
  - Impacto en recomendación
```

#### FASE 4: ACTUALIZACIÓN DEL INFORME (Día 6-8)

```
□ Crear copia de seguridad:
  - Copiar INFORME-COMPLETO.md a INFORME-COMPLETO-v1.md
  - Documentar versión en control de versiones

□ Actualizar documento por secciones (orden sugerido):

  1. Sección 5.2.1 - Supuestos Críticos (PRIMERO)
     □ Actualizar tabla con datos reales
     □ Cambiar fuente de "estimado" a "medido"
     □ Actualizar nota metodológica

  2. Sección 1.1 - Cuantificación Pérdidas
     □ Actualizar SEC baseline
     □ Recalcular sobrecosto ERD
     □ Actualizar disclaimer supuestos

  3. Sección 1.3 - Métricas Financieras
     □ Actualizar tabla VAN, TIR, Payback
     □ Recalcular VAN a fecha 0
     □ Actualizar análisis sensibilidad

  4. Sección 2.2 - Diagnóstico sistemas
     □ Actualizar eficiencia ERD
     □ Actualizar costos CIP
     □ Actualizar estado membranas

  5. Sección 2.3 - Consolidación Pérdidas
     □ Recalcular tabla completa
     □ Actualizar análisis profundo
     □ Ajustar narrativa

  6. Sección 2.4 - Proyección sin intervención
     □ Recalcular tabla 6 años
     □ Validar conclusión crítica

  7. Sección 4.2 - Líneas Investigación Fase I
     □ Ajustar alcance auditoría energética
     □ Actualizar pregunta central Línea A
     □ Revisar dimensionamiento ERD

  8. Sección 5.2 - Evaluación Financiera
     □ Actualizar escenarios probabilísticos
     □ Recalcular VAN esperado

  9. Sección 7.1 - Costo de demora
     □ Recalcular costo mensual
     □ Actualizar tabla escenarios

  10. Sección 8 - Conclusión
      □ Actualizar cifras clave
      □ Revisar viabilidad económica
      □ Ajustar recomendación si necesario

□ Revisión de coherencia:
  □ Buscar "4.5 kWh/m³" en todo documento → Reemplazar por SEC_real
  □ Buscar "$0.12/kWh" → Validar contexto (proyección + buffer vs real)
  □ Buscar "$3.9M" → Actualizar por pérdidas_reales
  □ Buscar "estimado" o "preliminar" → Cambiar por "medido" o "validado"
  □ Verificar todos los cálculos están actualizados

□ Verificación cruzada:
  □ VAN Sección 1.3 = VAN Sección 5.2 = VAN Sección 8.1
  □ Ahorro anual Sección 1.3 = Suma de ahorros Sección 5.3
  □ Pérdidas totales Sección 2.3 = Referencia Sección 8.1
```

#### FASE 5: CONTROL DE CALIDAD (Día 9)

```
□ Revisión técnica:
  □ Verificar unidades consistentes en todo documento
  □ Verificar cálculos matemáticos correctos
  □ Verificar coherencia interna de cifras

□ Revisión narrativa:
  □ Tono mantiene transparencia metodológica
  □ No hay referencias a "versión anterior" o "correcciones"
  □ Documento se lee como autoritative desde inicio

□ Revisión de estilo Analítica Humana v4.3:
  □ Variación sintáctica mantenida
  □ Asimetría estructural preservada
  □ Diversidad léxica en nuevos párrafos
  □ Transparencia metodológica reforzada

□ Generar memo de cambios (interno, NO en informe):
  - Qué datos se recibieron
  - Qué supuestos cambiaron
  - Qué secciones se actualizaron
  - Impacto en VAN y recomendación
  - Fecha de actualización
```

#### FASE 6: DOCUMENTACIÓN Y ARCHIVO (Día 10)

```
□ Actualizar REPORTE-AUDITORIA-INTEGRIDAD.md:
  - Agregar nueva sección "Actualización con Datos Operacionales Reales"
  - Documentar fecha, fuente de datos, secciones modificadas
  - Mantener certificación de integridad de conversión original

□ Crear memo ejecutivo:
  - "MEMO-ACTUALIZACION-DATOS-OPERACIONES.md"
  - Resumen ejecutivo de 1 página
  - Tabla comparativa: Supuestos vs Datos Reales
  - Impacto en VAN: Antes vs Después
  - Cambios en recomendación (si aplica)

□ Archivar versiones:
  - INFORME-COMPLETO-v0-supuestos.md (versión con supuestos)
  - INFORME-COMPLETO-v1-datos-reales.md (versión actualizada)
  - INFORME-COMPLETO.md (siempre apunta a última versión)

□ Preparar presentación de cambios:
  - PowerPoint con 5-7 slides
  - Slide 1: Datos recibidos de operaciones
  - Slide 2: Comparación supuestos vs realidad
  - Slide 3: Impacto en VAN y métricas clave
  - Slide 4: Secciones actualizadas del informe
  - Slide 5: Recomendación (mantenida o ajustada)
```

---

## 🚨 UMBRALES DE DECISIÓN CRÍTICOS

### Matriz de Decisión: ¿Cuándo Revisar la Recomendación?

| Métrica | Valor Actual | Umbral Verde | Umbral Amarillo | Umbral Rojo | Acción si Rojo |
|---------|--------------|--------------|-----------------|-------------|----------------|
| **VAN recalculado** | $34.28M | >$30M | $25-30M | <$25M | Revisar viabilidad Fase I |
| **TIR recalculada** | 19.2% | >17% | 14-17% | <14% | Analizar alternativas financiamiento |
| **Payback recalculado** | 5.8 años | <7 años | 7-9 años | >9 años | Evaluar implementación por fases |
| **SEC real** | 4.5 kWh/m³ (est.) | 4.3-4.7 | 4.0-5.0 | <4.0 o >5.0 | Recalcular potencial ahorro |
| **Pérdidas totales reales** | $3.9M | >$3.5M | $3.0-3.5M | <$3.0M | Revisar umbral ISO 55000 |
| **Tarifa eléctrica real** | $0.12/kWh | $0.11-0.13 | $0.09-0.15 | <$0.09 o >$0.15 | Analizar riesgo volatilidad |

### Decisiones por Escenario

**ESCENARIO A: TODOS VERDE**
- Acción: Actualización menor del informe
- Tiempo estimado: 3-4 días
- Cambios: Validar supuestos, mantener conclusiones
- Recomendación: Mantener aprobación Fase I sin cambios

**ESCENARIO B: MAYORÍA VERDE, ALGUNOS AMARILLO**
- Acción: Actualización moderada
- Tiempo estimado: 5-7 días
- Cambios: Ajustar cifras, revisar narrativa, mantener estructura
- Recomendación: Mantener aprobación Fase I, agregar notas de cautela

**ESCENARIO C: UNO O MÁS ROJO**
- Acción: Revisión profunda del business case
- Tiempo estimado: 8-10 días
- Cambios: Recalcular modelo completo, revisar viabilidad
- Recomendación: Puede requerir ajuste (Fase I limitada, o estudio más profundo previo)

**ESCENARIO D: MÚLTIPLES ROJO**
- Acción: Re-evaluación fundamental
- Tiempo estimado: 2-3 semanas
- Cambios: Re-diseño de propuesta
- Recomendación: Puede requerir cambio estratégico (diferir programa, alternativas)

---

## 📝 PLANTILLAS DE REDACCIÓN

### Plantilla 1: Actualizar Supuesto Validado (VERDE)

**Antes** (con supuesto preliminar):
```markdown
El análisis técnico identifica una discrepancia entre el consumo energético
específico (SEC) actual de **4.5 kWh/m³** (estimado mediante análisis de consumo
histórico y modelado teórico) y el benchmark internacional de plantas con
tecnología moderna (**2.0-2.3 kWh/m³**).
```

**Después** (con dato real validado):
```markdown
Los datos operacionales proporcionados por el Departamento de Operaciones
confirman un consumo energético específico (SEC) promedio de **4.48 kWh/m³**
(medición directa 12 meses), validando el supuesto preliminar. Este valor se
compara con el benchmark internacional de plantas con tecnología moderna
(**2.0-2.3 kWh/m³**), estableciendo un diferencial real de 2.2-2.5 kWh/m³.
```

### Plantilla 2: Actualizar Supuesto Ajustado (AMARILLO)

**Antes** (con supuesto preliminar):
```markdown
**Nota sobre supuestos preliminares**: Los valores de eficiencia actual del
sistema (SEC baseline 4.5 kWh/m³) derivan de análisis de consumo histórico y
modelado teórico, no de instrumentación calibrada dedicada.
```

**Después** (con dato real que difiere moderadamente):
```markdown
**Validación con datos operacionales**: Los valores de eficiencia del sistema
fueron validados mediante datos operacionales reales. El SEC promedio medido
de **4.72 kWh/m³** (12 meses) es 5% superior al supuesto preliminar (4.5 kWh/m³),
lo que **fortalece el business case** al incrementar el potencial de ahorro.
El diferencial energético aumenta de 1.7 a 1.92 kWh/m³, generando ahorros anuales
adicionales de $400K.
```

### Plantilla 3: Actualizar Conclusión sobre Viabilidad

**Antes** (con supuestos):
```markdown
El Valor Actual Neto (VAN) esperado del programa completo, evaluado a fecha 0
y considerando la inversión secuencial, es de **$34.28 millones** (basado en
supuestos conservadores). Estos valores reflejan una proyección preliminar que
requiere validación mediante medición certificada en Fase I.
```

**Después** (con datos reales - VERDE):
```markdown
El Valor Actual Neto (VAN) del programa completo, recalculado con datos
operacionales reales, es de **$35.12 millones** (evaluado a fecha 0). Los datos
proporcionados por Operaciones validan los supuestos preliminares con desviación
<5%, confirmando la robustez del business case. El VAN permanece fuertemente
positivo incluso bajo análisis de sensibilidad, validando la viabilidad económica
del programa.
```

**Después** (con datos reales - AMARILLO):
```markdown
El Valor Actual Neto (VAN) del programa completo, recalculado con datos
operacionales reales, es de **$28.34 millones** (evaluado a fecha 0). Los datos
proporcionados por Operaciones muestran un SEC baseline ligeramente inferior al
supuesto (4.1 vs 4.5 kWh/m³), reduciendo el potencial de ahorro en 12%. Aun así,
el VAN permanece superior a $25M y la TIR de 16.8% supera el WACC de 7%,
manteniendo la viabilidad económica del programa. La Fase I cobra mayor
importancia para validar el potencial real de mejora mediante medición certificada.
```

### Plantilla 4: Nota Metodológica sobre Transparencia (Actualizada)

**Antes**:
```markdown
Corresponde ser franco sobre la naturaleza preliminar de estos supuestos. El
**SEC baseline de 4.5 kWh/m³** es la variable de mayor impacto (swing de $27.9M
en VAN según análisis de sensibilidad) y se deriva de estimaciones, no de
medición directa con instrumentación calibrada.
```

**Después** (VERDE):
```markdown
Los supuestos críticos han sido validados con datos operacionales reales
proporcionados por el Departamento de Operaciones. El **SEC baseline de 4.48 kWh/m³**
(medición directa 12 meses) confirma el supuesto preliminar con desviación <1%,
reduciendo significativamente la incertidumbre del modelo financiero. La Fase I
mantendrá su función de validar mediante instrumentación certificada el potencial
de mejora y las sinergias entre sistemas, pero sobre una línea base confirmada.
```

**Después** (AMARILLO):
```markdown
Los supuestos críticos han sido parcialmente validados con datos operacionales
reales. El **SEC baseline medido de 4.72 kWh/m³** (12 meses) es 5% superior al
supuesto preliminar, ajustando el potencial de mejora. Esta diferencia, aunque
moderada, genera un swing de ±$15M en VAN según análisis de sensibilidad
actualizado. La Fase I cobra mayor relevancia para establecer mediante
instrumentación calibrada certificada el diferencial técnicamente alcanzable
y validar las sinergias proyectadas entre sistemas.
```

---

## 🔍 CHECKLIST DE VALIDACIÓN FINAL

### Antes de Entregar Informe Actualizado

```
□ INTEGRIDAD DE DATOS
  □ Todas las cifras actualizadas son trazables a respuesta operaciones
  □ Unidades verificadas y consistentes en todo documento
  □ Cálculos matemáticos verificados (spot-check al menos 10)
  □ Coherencia interna: mismas cifras en diferentes secciones

□ COMPLETITUD DE ACTUALIZACIÓN
  □ Todas las menciones de "4.5 kWh/m³" actualizadas (si cambió)
  □ Todas las menciones de "$3.9M pérdidas" actualizadas (si cambió)
  □ Todas las menciones de "$34.28M VAN" actualizadas (si cambió)
  □ Tabla Sección 5.2.1 completamente actualizada
  □ Análisis sensibilidad recalculado

□ NARRATIVA Y TONO
  □ Documento NO menciona "versión anterior" o "corrección"
  □ Tono mantiene autoridad técnica
  □ Transparencia metodológica preservada
  □ Estilo Analítica Humana v4.3 aplicado en nuevos párrafos
  □ Variación sintáctica y diversidad léxica mantenidas

□ DECISIÓN ESTRATÉGICA
  □ Recomendación (aprobar Fase I) validada con VAN recalculado
  □ Si VAN < $25M → Decisión documentada de ajustar recomendación
  □ Énfasis de Fase I ajustado según datos ya validados
  □ Memo interno de cambios preparado

□ DOCUMENTACIÓN COMPLEMENTARIA
  □ REPORTE-AUDITORIA-INTEGRIDAD.md actualizado
  □ MEMO-ACTUALIZACION-DATOS-OPERACIONES.md creado
  □ Versión anterior archivada como v0
  □ Presentación ejecutiva de cambios preparada

□ REVISIÓN POR PARES
  □ Revisión técnica por colega (si disponible)
  □ Revisión financiera de cálculos VAN/TIR
  □ Revisión de coherencia narrativa
```

---

## 📧 COMUNICACIÓN DE ACTUALIZACIONES

### Template Email a Stakeholders

**Asunto**: Actualización Informe Programa Obsolescencia PDN - Validación con Datos Operacionales

**Cuerpo**:

Estimados [Víctor, Javier, Ronald],

Hemos actualizado el Informe del Programa de Obsolescencia PDN con los **datos operacionales reales** proporcionados por el Departamento de Operaciones.

**Resumen de Cambios**:
- **SEC baseline validado**: [4.48 / 4.72 / otro] kWh/m³ (vs 4.5 kWh/m³ estimado)
- **VAN recalculado**: $[XX.XX]M (vs $34.28M preliminar)
- **Pérdidas operacionales validadas**: $[X.X]M anuales (vs $3.9M estimado)
- **Tarifa eléctrica confirmada**: $[0.XX]/kWh (vs $0.12/kWh proyección)

**Impacto en Recomendación**:
[OPCIÓN A - VERDE] Los datos operacionales **validan los supuestos preliminares** con desviaciones <5%. El business case se mantiene robusto. **Recomendación sin cambios**: Aprobar Fase I.

[OPCIÓN B - AMARILLO] Los datos operacionales muestran ajustes moderados en supuestos clave (desviaciones 5-10%). El VAN se ajusta a $[XX]M, manteniendo viabilidad económica. **Recomendación ajustada**: Aprobar Fase I con énfasis en [validación específica].

[OPCIÓN C - ROJO] Los datos operacionales revelan diferencias significativas (desviaciones >10%). Requiere análisis profundo antes de decisión final. **Recomendación bajo revisión**.

**Documentos Actualizados**:
- [INFORME-COMPLETO.md](link)
- [MEMO-ACTUALIZACION-DATOS-OPERACIONES.md](link)
- [Presentación Ejecutiva](link)

Quedamos disponibles para presentación detallada de cambios.

Saludos,
Luis Rivera

---

## 📅 CRONOGRAMA ESTIMADO DE ACTUALIZACIÓN

| Actividad | Días | Responsable | Entregable |
|-----------|------|-------------|------------|
| Recepción y validación datos | 1 | Luis Rivera | Excel con datos estructurados |
| Análisis de impacto | 2-3 | Luis Rivera | Memo análisis de brechas |
| Recálculos financieros (si ROJO) | 2-3 | Luis Rivera | Modelo financiero actualizado |
| Actualización informe | 3-5 | Luis Rivera | INFORME-COMPLETO-v1.md |
| Control de calidad | 1 | Luis Rivera | Checklist completado |
| Documentación y archivo | 1 | Luis Rivera | Memo + Presentación |
| **TOTAL** | **8-14 días** | | Paquete completo actualizado |

**Nota**: Cronograma asume escenario AMARILLO. Escenario VERDE puede ser 5-7 días. Escenario ROJO puede extenderse a 15-20 días.

---

## 🎯 CONCLUSIÓN

Este plan proporciona una guía sistemática y exhaustiva para actualizar el [INFORME-COMPLETO.md](INFORME-COMPLETO.md) cuando el Departamento de Operaciones responda con datos reales.

**Principios Clave**:
1. **Trazabilidad total**: Cada cambio rastreable a dato operacional específico
2. **Transparencia metodológica**: Documentar qué cambió y por qué
3. **Decisión basada en umbrales**: Criterios claros para mantener o ajustar recomendación
4. **Preservar autoridad**: Documento actualizado se lee como análisis riguroso desde inicio
5. **Control de calidad**: Verificación cruzada exhaustiva antes de entregar

**Próximos Pasos Inmediatos**:
- Aguardar respuesta de Nieves Bastidas (Operaciones)
- Al recibir datos: Ejecutar Fase 1 (Recepción y Validación)
- Determinar escenario (VERDE/AMARILLO/ROJO) mediante análisis de brechas
- Seguir procedimiento de actualización correspondiente

---

**Documento vivo**: Este plan será actualizado si surgen consideraciones adicionales durante el proceso de actualización.

**Fecha última actualización**: 3 de Noviembre de 2025
**Versión**: 1.0
**Autor**: Luis Rivera González
**Aprobación**: [Pendiente]

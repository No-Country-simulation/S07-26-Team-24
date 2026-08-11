# PhysaFlow — Fórmulas y supuestos

## 1. Propósito

PhysaFlow es un estimador MVP diseñado para transformar tres datos simples de un Data Center:

- **Facility Capacity (MW)**
- **IT Utilization (%)**
- **Cooling Type**

en una estimación de:

- **Stranded Capacity (%)**
- **Stranded Capacity (MW)**
- **Potential Annual Financial Impact (rango en USD)**

El modelo está diseñado para **análisis de escenarios**, no para medir el desempeño eléctrico o financiero real de un Data Center.

---

## 2. Enfoque del modelo

Para el MVP, PhysaFlow utiliza el **Modelo A**:

> **El tipo de cooling afecta la capacidad estimada de TI mediante un PUE asumido. La utilización determina la capacidad de TI no utilizada.**

La secuencia del calculo es:

```text
Facility Capacity
       ↓
PUE estimado según el tipo de cooling
       ↓
Estimated IT Capacity
       ↓
IT Utilization
       ↓
Stranded Capacity (MW y %)
       ↓
Potential Annual Financial Impact
```

Un modelo más sofisticado, en el que el cooling también afecte la eficiencia de la carga de trabajo, podría considerarse para una versión futura.

---

## 3. Datos de entrada

### 3.1 Facility Capacity (MW)

**Definición:** Capacidad eléctrica máxima disponible para la instalación del Data Center bajo el escenario que se está evaluando.

Ejemplo:

```text
Facility Capacity = 20 MW
```

**Supuesto:** El valor proporcionado por el usuario representa la capacidad de la instalación relevante para el escenario. No necesariamente es igual al consumo eléctrico actual.

---

### 3.2 IT Utilization (%)

**Definición:** Porcentaje de la capacidad estimada de TI que actualmente está siendo utilizada.

Ejemplo:

```text
IT Utilization = 60%
```

**Limitación importante:** Las fuentes de la industria suelen reportar utilización de servidores, lo cual no debe interpretarse automáticamente como utilización de la capacidad eléctrica de todo un Data Center. Por ello, PhysaFlow trata la utilización ingresada por el usuario como un **supuesto del escenario**, en lugar de afirmar que es un promedio medido de la industria.

El Uptime Institute ha reportado estimaciones de utilización de servidores tan bajas como aproximadamente **10–20%**, y también señala que muchas organizaciones carecen de herramientas integrales para medir la utilización a nivel del Centro de Datos.

---

### 3.3 Tipo de cooling

Opciones del MVP:

- **Air Cooling**
- **Water Cooling**
- **Hybrid Cooling**
- **Liquid Cooling**

El tipo de cooling se utiliza para seleccionar un PUE base estimado.

---

## 4. Supuestos de PUE por escenario de cooling

### Nota importante

**No existe un PUE universal y estándar de la industria para cada tecnología de cooling.**

El PUE depende de factores como:

- clima
- diseño de la instalación
- configuración de chillers/economizadores
- temperatura de operación
- densidad de TI
- controles de cooling
- redundancia
- antigüedad de la instalación
- carga de trabajo

Por lo tanto, PhysaFlow **no** afirma que los siguientes valores sean benchmarks universales de PUE.

Son **supuestos de modelado del MVP derivados de rangos y ejemplos publicados**.

| Cooling Type | Rango / ejemplo de PUE de referencia | PUE del MVP |
|---|---:|---:|
| Air Cooling | ~1.40–1.60 for traditional designs | **1.50** |
| Water Cooling | ~1.40 for a traditional chilled-water example | **1.40** |
| Hybrid Cooling | ~1.20–1.40; published experimental examples include ~1.23 | **1.30** |
| Liquid Cooling | ~1.10–1.20 for high-efficiency integrated designs | **1.15** |

### Justificación

La guía actual de ASHRAE para Data Centers de IA contrasta diseños tradicionales de cooling alrededor de **PUE 1.40–1.60** con diseños de alta eficiencia con liquid/dry cooling que se acercan a **PUE 1.10**.

Estudios experimentales recientes también han reportado valores de PUE alrededor de **1.23** para configuraciones híbridas liquid-air.

Estos valores deben tratarse como líneas base de escenarios, no como garantías.

---

## 5. Formula 1 — Estimated IT Capacity

El PUE se define como:

```text
PUE = Total Facility Power / IT Power
```

Por lo tanto:

```text
IT Capacity = Facility Capacity / PUE
```

### Ejemplo

```text
Facility Capacity = 20 MW
Cooling Type      = Air
PUE del MVP       = 1.50

IT Capacity = 20 / 1.50
IT Capacity = 13.33 MW
```

---

## 6. Fórmula 2 — Used IT Capacity

```text
Used IT Capacity = IT Capacity × IT Utilization
```

Ejemplo:

```text
IT Capacity   = 13.33 MW
Utilization   = 60%

Used IT Capacity = 13.33 × 0.60
                 = 8.00 MW
```

---

## 7. Fórmula 3 — Stranded Capacity

Para el MVP, la **Stranded Capacity** se define como:

> Capacidad de TI estimada que está disponible pero que actualmente no se utiliza bajo el escenario seleccionado.

Formula:

```text
Stranded Capacity MW
    = IT Capacity × (1 − Utilización de TI)
```

Ejemplo:

```text
Stranded Capacity = 13.33 × (1 − 0.60)
                  = 5.33 MW
```

---

## 8. Fórmula 4 — Stranded Capacity %

```text
Stranded Capacity %
    = Stranded Capacity MW / IT Capacity × 100
```

Debido a la definición anterior, esto se simplifica a:

```text
Stranded Capacity % = (1 − Utilización de TI) × 100
```

Ejemplo:

```text
Stranded Capacity % = (1 − 0.60) × 100
                    = 40%
```

### Interpretación importante

En el Modelo A, el tipo de cooling cambia la **cantidad en MW** de Stranded IT Capacity porque modifica la capacidad estimada de TI mediante el PUE.

El tipo de cooling **no** cambia directamente el porcentaje de Stranded Capacity.

Por ejemplo, si la utilización es del 60%, el modelo reporta 40% de Stranded IT Capacity independientemente del tipo de cooling.

---

## 9. Formula 5 — Potential Annual Financial Impact

### Por qué no lo llamamos "Costo anual de electricidad"

La Stranded Capacity no necesariamente representa electricidad que se está consumiendose y desperdiciandose.

Por ejemplo, una instalación puede tener 5 MW de capacidad no utilizada sin estar pagagando realmente por 5 MW de electricidad de forma continua.

Por lo tanto:

```text
Stranded Capacity ≠ Wasted Energy
```

PhysaFlow **no** debe calcular:

```text
Stranded MW × 8,760 × electricity price
```

y presentar ese resultado como electricidad realmente desperdiciada.

En su lugar, el MVP estima el **valor económico potencial de la Stranded Capacity recuperable/monetizable**.

Formula:

```text
Potential Annual Financial Impact
    = Stranded Capacity MW
      × Annual Value per MW
```

Para el MVP, utilizar un rango de referencia de:

```text
$1.0M–$1.3M USD / MW / year
```

Por lo tanto:

```text
Low estimate  = Stranded MW × $1.0M

High estimate =  Stranded MW × $1.3M
```

### Ejemplo

Con:

```text
Stranded Capacity = 5.33 MW
```

El rango estimado es:

```text
Low  = 5.33 × $1.0M
     ≈ $5.33M/year

High = 5.33 × $1.3M
     ≈ $6.93M/year
```

Resultado Mostrado:

> **Potential Annual Value: $5.3M–$6.9M/year**

### Interpretación importante

Este resultado es un **valor económico estimado**, no una oportunidad de ingresos garantizada, un ahorro directo de electricidad ni una pérdida financiera medida.

El valor real depende de:

- mercado
- modelo de negocio del Data Center
- tarifas de colocation
- demanda
- contratos
- espacio disponible
- restricciones de energía eléctrica
- restricciones de cooling
- capacidad de recuperar y monetizar la capacidad

---

## 10. Fórmula completa del MVP

Dados:

```text
Facility Capacity  = F
Utilization        = U
PUE                = P
```

### Paso 1

```text
IT Capacity = F / P
```

### Paso 2

```text
Stranded MW = (F / P) × (1 − U)
```

### Paso 3

```text
Stranded % = (1 − U) × 100
```

### Paso 4

```text
Potential Annual Value
    = Stranded MW × ($1.0M–$1.3M)
```

Combinadas:

```text
Stranded MW
    = (Facility Capacity / PUE) × (1 − Utilization)

Stranded %
    = (1 − Utilization) × 100

Potential Annual Value
    = Stranded MW × $1.0M–$1.3M / MW / year
```

---

## 11. Ejemplo completo

### Datos de entrada

```text
Facility Capacity = 20 MW
Utilization        = 60%
Cooling            = Air
PUE                = 1.50
```

### Cálculos

```text
IT Capacity = 20 / 1.50
            = 13.33 MW
```

```text
Used IT Capacity = 13.33 × 0.60
                 = 8.00 MW
```

```text
Stranded Capacity = 13.33 × 0.40
                  = 5.33 MW
```

```text
Stranded Capacity % = 40%
```

```text
Potential Annual Value
= 5.33 × $1.0M–$1.3M
= $5.33M–$6.93M/year
```

### Ejemplo de resultado

```text
Stranded Capacity   5.33 MW

40% de estimated IT Capacity 

Potential Annual Value
$5.3M–$6.9M / year
```

---

## 12. Ejemplo por escenario de cooling

Usando el mismo:

```text
Facility Capacity = 20 MW
Utilization        = 60%
```

| Cooling | PUE | Estimated Capacity | Stranded MW | Stranded % | Potential Annual Value |
|---|---:|---:|---:|---:|---:|
| Air | 1.50 | 13.33 MW | 5.33 MW | 40% | $5.3M–$6.9M |
| Water | 1.40 | 14.29 MW | 5.71 MW | 40% | $5.7M–$7.4M |
| Hybrid | 1.30 | 15.38 MW | 6.15 MW | 40% | $6.2M–$8.0M |
| Liquid | 1.15 | 17.39 MW | 6.96 MW | 40% | $7.0M–$9.0M |

### Interpretación importante de esta tabla

El mayor resultado de MW Stranded en sistemas de cooling más eficientes **no significa que el sistema de cooling sea peor**.

En el Modelo A, una mayor eficiencia del cooling permite que una mayor parte de la capacidad eléctrica de la instalación esté disponible para TI.

Si la utilización permanece fija en 60%, queda una mayor cantidad de capacidad de TI sin utilizar.

Esta es una limitación del modelo simplificado del MVP y es una de las razones por las que un futuro Modelo B podría incorporar de forma más directa la eficiencia de la carga de trabajo y los efectos del cooling.

---

## 13. Contexto de benchmarks de la industria

Las fuentes publicadas indican que la Stranded Capacity es un problema operativo y económico real, pero **no existe un único porcentaje de Stranded Capacity aceptado universalmente para toda la industria**.

Ejemplos encontrados durante la investigacion incluyen:

- **15–30% de Stranded Capacity** citado para determinados entornos de colocation.
- Otros análisis de la industria describen instalaciones operando aproximadamente al **60–70% de su capacidad de diseño**, lo que implica alrededor de 30–40% de capacidad potencialmente ociosa (Stranded Capacity).
- Estudios de caso de ABB muestran escenarios con una cantidad significativa de capacidad ociosa y calculan explícitamente el CapEx asociado a esa capacidad ociosa (Stranded CapEx).

Estas cifras deben tratarse como **benchmarks de contexto**, no como el valor predeterminado utilizado por PhysaFlow.

PhysaFlow calcula la Stranded Capacity a partir de la utilización seleccionada por el usuario, en lugar de asumir un porcentaje fijo de la industria.

---

## 14. Fuentes

### Uptime Institute

**Global Data Center Survey 2025**

Utilizado como contexto actual del PUE en la industria y como evidencia de que el PUE varía según las características de la instalación.

https://intelligence.uptimeinstitute.com/resource/uptime-institute-global-data-center-survey-2025

**Mapping PUE trends by data center region, age y size**

Utilizado para respaldar la interpretación de que el PUE varía considerablemente entre instalaciones.

https://intelligence.uptimeinstitute.com/resource/mapping-pue-trends-data-center-region-age-y-size

**Pulling IT power data with software**

Utilizado para información actual sobre utilización de servidores y la dificultad de medir integralmente la utilización de TI.

https://intelligence.uptimeinstitute.com/resource/pulling-it-power-data-software

---

### ASHRAE

**AI Data Center Framework — Integrated Design Principles**

Utilizado para la comparación de PUE entre diseños tradicionales de cooling y diseños de alta eficiencia con liquid/dry cooling.

https://www.ashrae.org/technical-resources/ai-data-center-framework/integrated-design-principles

**Emergence y Expansion of Liquid Cooling in Mainstream Data Centers**

Utilizado como evidencia sobre el desempeño energético del liquid cooling.

https://www.ashrae.org/file%20library/technical%20resources/bookstore/emergence-y-expansion-of-liquid-cooling-in-mainstream-data-centers_wp.pdf

---

### Vertiv / NVIDIA

**Quantifying Data Center PUE When Introducing Liquid Cooling**

Utilizado como evidencia actual de que el liquid cooling puede reducir el consumo de infraestructura y el consumo total de la instalación en configuraciones específicas, y de que el PUE debe interpretarse cuidadosamente al comparar arquitecturas de cooling.

https://www.vertiv.com/es-emea/about/news-y-events/articles/blog-posts/quantifying-data-center-pue-when-introducing-liquid-cooling/

---

### PowerPoll

**Data Center Stranded Capacity**

Utilizado como evidencia contextual sobre porcentajes de Stranded Capacity y como ejemplo de monetización de capacidad recuperable en colocation.

https://powerpoll.io/blog/data-center-stryed-capacity

---

### EkkoSense

**How to Find Stranded Capacity in Data Centers**

Utilizado como evidencia contextual sobre utilización de capacidad y valor económico potencial de capacidad recuperable.

https://www.ekkosense.com/resources/industry-insight/how-to-find-stryed-capacity-in-data-centers/

**Nota:** Las fuentes comerciales como PowerPoll y EkkoSense se utilizan como evidencia contextual y ejemplos, no como estándares universales de la industria.

---

### ABB

**Data Center Expert Day — Stranded Capacity / Stranded CapEx**

Utilizado como ejemplo de cómo se puede cuantificar la Stranded Capacity y asociarla con el CapEx de infraestructura.

https://library.e.abb.com/public/bd438663be8642939ac1c11d3b343e7d/DataCenterExpertDayChicago2018_F.pdf

---

## 15. Limitaciones del MVP y mejoras futuras

### MVP actual

PhysaFlow simplifica intencionalmente el problema:

- El PUE se representa mediante un valor fijo de escenario para cada opción de cooling.
- La utilización es proporcionada por el usuario.
- Stranded Capacity significa capacidad de TI estimada que no está siendo utilizada.
- El impacto financiero representa un valor económico potencial, no electricidad desperdiciada medida.
- El modelo no intenta medir la eficiencia real de la carga de trabajo a nivel de servidor.
- El modelo no calcula facturas reales de electricidad.

### Futuro Modelo B

Una versión futura podría incorporar:

- eficiencia de las cargas de trabajo
- utilización de servidores
- consumo energético del cooling
- clima/location
- precio de la electricidad
- PUE real
- restricciones de energía y cooling
- Stranded Capacity recuperable vs. no recuperable
- ingresos reales de colocation / $ por kW-mes
- impactos de CapEx y OpEx

Esto permitiría a PhysaFlow distinguir entre:

**capacidad no utilizada**

**energía desperdiciada**

**capacidad recuperable**

y

**pérdida financiera**.

---

## 16. Supuestos clave que deben mostrarse en el producto

PhysaFlow debe hacer visibles al usuario los supuestos más importantes.

Texto sugerido:

> **Las estimaciones se basan en benchmarks de la industria y supuestos simplificados. El desempeño real del Data Center y el impacto financiero pueden variar según el diseño de la instalación, el clima, la utilización, los precios de la energía y el modelo operativo**

Para el resultado financiero:

> **El Potential Annual Value es una estimación del valor económico asociado a la capacidad ociosa recuperable (recoverable stranded capacity). No representa una medición directa del ahorro de electricidad ni una pérdida financiera real.**


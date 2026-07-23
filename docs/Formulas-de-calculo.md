# Fórmulas de Cálculo

Las fórmulas de cálculo utilizan **benchmarks estándar de la industria** para estimar la **Stranded Capacity** (capacidad desaprovechada) y la **pérdida financiera**.

> **Importante:** El MVP **no se conecta a datos reales** del facility del usuario. Todas las estimaciones se realizan utilizando información proporcionada por el usuario y valores de referencia del sector.

---

# 1. Uso de Benchmarks Estándar del Sector

Un **benchmark** es un valor de referencia ampliamente aceptado por una industria.

En centros de datos existen estudios que indican valores promedio como:

- Utilización promedio de servidores
- Eficiencia energética
- Costo promedio por MW instalado
- Porcentaje típico de capacidad desperdiciada

En lugar de solicitar información técnica muy específica, el sistema utiliza estos valores publicados por la industria.

## Ejemplo

En lugar de preguntar:

> ¿Cuál es exactamente el consumo eléctrico de tus UPS?

El sistema utiliza valores promedio.

### Benchmarks ficticios

- Utilización promedio: **40%**
- Costo por MW: **8 millones USD**
- PUE promedio: **1.6**

El MVP utiliza estos números como base para realizar estimaciones.

---

# 2. Estimación de Stranded Capacity

## ¿Qué es Capacity?

Es la **capacidad instalada**.

Por ejemplo:

Capacidad para:

- 500 servidores

Actualmente operando:

- 250 servidores

Existe capacidad libre.

---

## ¿Qué significa Stranded Capacity?

Literalmente significa:

> Capacidad atrapada o desperdiciada.

Es infraestructura que ya costó dinero pero actualmente no genera valor.

### Ejemplo

Se construyó un centro de datos para consumir:

- **10 MW**

Actualmente consume:

- **6 MW**

Quedan:

- **4 MW**

Esos 4 MW ya fueron pagados, pero no generan ingresos.

Eso es **Stranded Capacity**.

---

## Analogía

Imagina un estacionamiento.

Tiene:

- 100 lugares

Solo llegan:

- 40 autos

Los otros 60 espacios:

- tuvieron que construirse
- iluminarse
- mantenerse

Pero no generan ingresos.

Eso representa capacidad desperdiciada.

---

# 3. Estimación de la Pérdida Financiera

Después de calcular la capacidad desaprovechada, el sistema estima el valor económico asociado.

## Ejemplo

Costo de construcción:

- **100 millones USD**

Utilización:

- **60%**

Resultado:

El sistema estima que aproximadamente **40 millones USD** corresponden a infraestructura actualmente subutilizada.

> Esto **no significa** que se hayan perdido realmente 40 millones de dólares.

Significa que existe aproximadamente esa cantidad de infraestructura que hoy no está generando retorno.

---

# 4. El MVP no utiliza datos reales del facility

Una solución completa normalmente requeriría integrarse con:

- Sensores
- DCIM
- BMS
- SCADA
- Sistemas eléctricos
- Medidores
- Inventario de racks
- Consumo energético
- Utilización real de servidores

Todo esto implica:

- APIs
- Autenticación
- Permisos
- Integraciones
- Pruebas

Este proceso puede tomar meses.

Para un MVP se evita completamente.

---

## En su lugar...

El usuario únicamente responde algunas preguntas como:

- Tamaño del data center
- Número de racks
- Potencia instalada
- Ocupación aproximada

Con esos datos el sistema realiza estimaciones.

### Ejemplo

Entrada:

- Capacidad instalada: **8 MW**
- Carga actual: **5 MW**

Resultado:

- Capacidad desaprovechada: **3 MW**
- Valor estimado: **24 millones USD**

Todo se calcula utilizando benchmarks.

El sistema:

- No consulta sensores.
- No lee medidores.
- No accede al centro de datos.

Simplemente realiza una estimación.

---

# ¿Por qué esta simplificación es adecuada para un MVP?

Permite validar rápidamente la propuesta de valor.

Beneficios:

- El usuario entiende el problema.
- Obtiene una estimación útil.
- Se evita desarrollar integraciones costosas antes de validar el mercado.

Si el producto demuestra valor, posteriormente podrá utilizar datos reales del facility para obtener resultados mucho más precisos.

---

# Ejemplo de uso de Benchmarks

La credibilidad de **PhysaFlow** dependerá en gran medida de los benchmarks utilizados.

El objetivo del MVP no es calcular el valor exacto, sino responder una pregunta como:

> Si mi data center opera como la mayoría de los centros similares, ¿cuánto dinero podría estar perdiendo por capacidad desaprovechada?

---

# Ejemplo Completo

## Datos ingresados

| Dato | Valor |
|-------|-------|
| Capacidad eléctrica instalada | 8 MW |
| Utilización actual | 55% |
| Costo promedio por MW | 10 millones USD |

---

## Benchmark

Supongamos que el benchmark indica:

> Construir 1 MW en un Data Center Tier III cuesta aproximadamente **10 millones USD**.

---

## Paso 1. Capacidad utilizada

```
8 MW × 55% = 4.4 MW
```

---

## Paso 2. Stranded Capacity

```
8 MW − 4.4 MW = 3.6 MW
```

Resultado:

**3.6 MW**

---

## Paso 3. Valor económico

```
3.6 MW × 10 millones USD = 36 millones USD
```

---

## Resultado mostrado

| Concepto | Valor |
|----------|-------|
| Capacidad instalada | 8 MW |
| Capacidad utilizada | 4.4 MW |
| Capacidad desaprovechada | 3.6 MW |
| Valor económico estimado | 36 millones USD |

> No significa que realmente se hayan perdido 36 millones USD.

Significa que existe infraestructura cuyo costo aproximado es ese monto y actualmente está subutilizada.

---

# ¿De dónde provienen los Benchmarks?

Los benchmarks normalmente son publicados por organismos especializados.

## Uptime Institute

Publica estudios sobre:

- Utilización
- Disponibilidad
- Capacidad
- Eficiencia
- Clasificación Tier I-IV

---

## AFCOM

Publica encuestas anuales sobre:

- Utilización promedio
- Crecimiento
- Consumo eléctrico
- Tendencias

---

## Schneider Electric

Publica White Papers sobre:

- Costo por MW
- PUE
- UPS
- Cooling
- Utilización

---

## Vertiv

Publica investigaciones sobre:

- Cooling
- Consumo
- Eficiencia
- Expansión

---

## Dell Technologies

Estudios sobre:

- Consolidación de servidores
- Utilización

---

## Gartner

Excelente fuente de benchmarks.

> Generalmente de pago.

---

## IDC

Información similar a Gartner.

---

## NREL

National Renewable Energy Laboratory.

Especializado en eficiencia energética.

---

# Benchmarks mínimos para el MVP

## 1. Costo promedio por MW

Ejemplo:

**Tier III**

- 8–12 millones USD/MW

---

## 2. Utilización promedio de servidores

Muchas empresas operan entre:

- 20%
- 30%
- 40%

Benchmark:

**40%**

El sistema podría mostrar:

| Concepto | Valor |
|----------|-------|
| Tu utilización | 25% |
| Promedio industria | 40% |

---

## 3. PUE promedio

| Nivel | PUE |
|--------|-----|
| Excelente | 1.2 |
| Bueno | 1.4 |
| Promedio | 1.6 |
| Deficiente | 2.0 |

---

## 4. Crecimiento esperado

Ejemplo:

**15% anual**

Sirve para generar recomendaciones futuras.

---

# Fórmulas del MVP

## Stranded Capacity

```text
Stranded Capacity =
Capacidad Instalada × (1 − Utilización)
```

Ejemplo:

```
8 MW × (1 - 0.55) = 3.6 MW
```

---

## Valor inmovilizado

```text
Valor =
Stranded Capacity × Costo por MW
```

Ejemplo:

```
3.6 MW × 10 MUSD = 36 MUSD
```

---

## Potencial de optimización

Ejemplo:

Utilización objetivo:

70%

Utilización actual:

55%

Diferencia:

15%

El sistema puede indicar:

> Podrías aprovechar aproximadamente **1.2 MW adicionales** antes de ampliar infraestructura.

---

# Configuración de Benchmarks

En lugar de dejar valores fijos en el código:

| Parámetro | Valor |
|-----------|-------|
| costPerMW | 10,000,000 USD |
| averagePUE | 1.6 |
| targetUtilization | 70% |
| averageServerUtilization | 40% |
| annualGrowth | 15% |

Ventajas:

- Actualizar benchmarks sin modificar código.
- Soportar distintos tipos de data center.
- Permitir personalización por cliente.

---

# Recomendación para el MVP

Solicitar únicamente:

- Capacidad instalada
- Utilización actual
- Tipo de facility
- Costo por MW

Calcular:

- Capacidad desaprovechada
- Valor económico estimado
- Comparación contra benchmarks
- Recomendaciones

Con estas pocas fórmulas ya se demuestra el valor principal de PhysaFlow.

---

# Benchmarks para Sistemas de Cooling

No existe una constante universal para medir la eficiencia de cada tecnología.

Sin embargo, fabricantes y organismos como:

- Schneider Electric
- Vertiv
- ASHRAE
- Uptime Institute
- Dell
- NVIDIA

publican rangos típicos de desempeño.

Para un MVP es válido convertir esos rangos en coeficientes predefinidos.

---

# Tipos de Cooling

El usuario únicamente selecciona:

- Air-cooled
- Water-cooled
- Liquid-cooled
- Hybrid

El sistema asigna automáticamente benchmarks.

| Cooling | PUE | Eficiencia |
|----------|-----|------------|
| Air | 1.70 | 0.75 |
| Water | 1.45 | 0.88 |
| Liquid | 1.20 | 0.97 |
| Hybrid | 1.35 | 0.92 |

Estos valores son benchmarks.

---

# Ejemplo

Carga TI:

**4 MW**

## Air Cooling

Coeficiente:

0.75

```
4 MW / 0.75 = 5.33 MW
```

---

## Liquid Cooling

Coeficiente:

0.97

```
4 MW / 0.97 = 4.12 MW
```

La diferencia representa una reducción importante en infraestructura auxiliar.

---

# Alternativa simple para el MVP

En lugar de cálculos complejos:

| Cooling | Score |
|----------|-------|
| Air | 75 |
| Water | 88 |
| Hybrid | 92 |
| Liquid | 97 |

El sistema puede mostrar:

| Concepto | Valor |
|----------|-------|
| Cooling seleccionado | Water Cooling |
| Benchmark | 88/100 |
| Impacto esperado | Bueno |
| Consumo energético | Medio |

---

# Perfil de Tecnología

Cada tecnología puede incluir múltiples benchmarks.

## Air Cooling

| Parámetro | Valor |
|-----------|-------|
| Cooling Efficiency | 75 |
| PUE esperado | 1.70 |
| Escalabilidad | Media |
| CAPEX | Bajo |
| OPEX | Alto |

---

## Water Cooling

| Parámetro | Valor |
|-----------|-------|
| Cooling Efficiency | 88 |
| PUE esperado | 1.45 |
| Escalabilidad | Alta |
| CAPEX | Medio |
| OPEX | Medio |

---

## Liquid Cooling

| Parámetro | Valor |
|-----------|-------|
| Cooling Efficiency | 97 |
| PUE esperado | 1.20 |
| Escalabilidad | Muy alta |
| CAPEX | Alto |
| OPEX | Bajo |

---

# Configuración sugerida

```json
{
  "air": {
    "efficiencyScore": 75,
    "expectedPUE": 1.70,
    "opexMultiplier": 1.15
  },
  "water": {
    "efficiencyScore": 88,
    "expectedPUE": 1.45,
    "opexMultiplier": 1.00
  },
  "hybrid": {
    "efficiencyScore": 92,
    "expectedPUE": 1.35,
    "opexMultiplier": 0.92
  },
  "liquid": {
    "efficiencyScore": 97,
    "expectedPUE": 1.20,
    "opexMultiplier": 0.85
  }
}
```

Con esta configuración:

- Los benchmarks pueden actualizarse fácilmente.
- Se pueden agregar nuevas tecnologías.
- No es necesario modificar la lógica del sistema.

---

# ¿Qué es el PUE?

**PUE (Power Usage Effectiveness)** mide la eficiencia energética de un centro de datos.

Se calcula como:

```text
PUE =
Energía Total Consumida /
Energía Consumida por Equipos TI
```

Mientras más cercano sea a **1.0**, mejor.

Significa que una mayor parte de la energía alimenta directamente los equipos de TI y menos se desperdicia en:

- Refrigeración
- UPS
- Iluminación
- Infraestructura auxiliar

En el MVP de PhysaFlow el PUE puede estimarse utilizando benchmarks asociados al tipo de sistema de cooling, sin necesidad de conectarse a los sistemas reales del centro de datos.
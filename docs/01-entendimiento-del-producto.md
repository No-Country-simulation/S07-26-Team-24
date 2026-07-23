# 01. Entendimiento del producto

## Contexto del problema

Los data centers operan con grandes volúmenes de capacidad instalada medida en megavatios (MW), pero una fracción significativa de esa capacidad queda sin aprovechar.

Esta brecha se conoce como **stranded capacity** y representa una pérdida financiera directa para el operador.

El problema no es solo técnico: es de visibilidad.

La mayoría de los operadores no tienen una forma rápida, clara y accesible de cuantificar:

- Cuánta capacidad están desperdiciando.
- Cómo traducir esa pérdida a un número concreto en dólares anuales.

Las herramientas existentes son complejas, lentas o requieren consultoría especializada.

**PhysaFlow** nace para resolver exactamente eso:

> Darle al operador una respuesta útil en menos de 3 minutos.

---

# Objetivo del producto

Construir una calculadora web que permita a cualquier operador de data center estimar su **stranded capacity** y el costo financiero asociado, con:

- Fricción mínima.
- Resultado inmediato.
- Un mecanismo de viralidad integrado.

---

# Usuario objetivo

Operadores de data center en sentido amplio:

- Facility managers.
- Ingenieros de capacidad.
- Directores de operaciones de infraestructura.
- Consultores de eficiencia energética en el sector.

Son perfiles técnicos, con poco tiempo disponible y que toman decisiones basadas en datos concretos.

---

# Necesidad que resuelve

PhysaFlow permite:

- Cuantificar rápidamente la capacidad desperdiciada (en % y en MW).
- Traducir esa ineficiencia en impacto financiero anual real (en USD).
- Visualizar en qué capas del stack se produce la pérdida de capacidad.
- Compartir el resultado con colegas de forma simple.

---

# Propuesta de valor

> "En menos de 3 minutos, sabes exactamente cuánto estás desperdiciando y cuánto te está costando."

## Pilares de valor

| Pilar | Descripción |
|---|---|
| **Velocidad** | Tres campos, resultado inmediato y sin registro. |
| **Claridad** | Visualización de tres capas (Facility / IT / Workload) que muestra dónde se pierde capacidad. |
| **Viralidad** | El resultado compartible lleva nuevos usuarios al funnel de forma orgánica. |
| **Progresividad** | El usuario básico obtiene valor sin fricciones; el usuario avanzado puede profundizar a cambio de su email. |

---

# Flujo principal del usuario

```text
[Llegada a la página]
        ↓
[Ingreso de 3 inputs: MW total, % utilización, tipo de cooling]
        ↓
[Resultado básico inmediato]
        ↓
  → Stranded capacity: X% / Y MW
  → Pérdida estimada: $X - $Y por año
        ↓
[¿Quiere profundidad?]
        ↓
    Sí:
        → Ingresa email
        → Accede a:
            - Breakdown por capa
            - Comparación de escenarios
            - Descarga PDF

    No:
        → Puede compartir el resultado básico directamente
        ↓
[Comparte resultado con un colega]
        ↓
[El colega entra y calcula el suyo → ciclo viral]

# Alcance general

## Dentro del alcance

### Calculadora con 3 inputs

- MW.
- Utilización.
- Tipo de cooling.

### Resultado básico público

- Stranded capacity.
- Pérdida financiera estimada.

### Captura de información

- Captura voluntaria de email para acceder al resultado avanzado.

### Visualización interactiva

Visualización de las tres capas principales:

- Facility.
- IT.
- Workload.

### Análisis y exportación

- Comparación de escenarios múltiples.
- Generación de PDF descargable.

### Resultado compartible

Formatos disponibles:

- Imagen.
- Resumen.

### Sistema de diseño propio

- Paleta visual:
  - Forest-green.
  - Gold.

---

# Fuera del alcance inicial

## Autenticación de usuarios

No incluye:

- Login.
- Cuentas de usuario.

## Integraciones externas

No incluye integración con:

- CMDBs.
- Sistemas de monitoreo.

## Gestión histórica

- Dashboard histórico persistente por usuario.

## Aplicación móvil

- Versión mobile nativa fuera del alcance inicial.

---

# Supuestos iniciales

## Modelo de cálculo

Los cálculos de **stranded capacity** se basan en fórmulas estándar del sector:

- PUE.
- Utilización efectiva.

Estos cálculos no utilizan datos en tiempo real del facility.

---

## Captura de email

- El email no es obligatorio para visualizar el resultado básico.
- Es un intercambio voluntario para obtener información más profunda y avanzada.

---

## Viralidad

- La viralidad depende principalmente del resultado compartible.
- No se contempla un programa formal de referidos.

---

## Desarrollo del MVP

- El MVP será construido por un equipo pequeño.
- Tiempo estimado de desarrollo: **4-5 semanas**.
- No se requiere autenticación de usuarios para el flujo principal.

---

## Estimación financiera

Los rangos financieros se calcularán utilizando benchmarks del mercado:

- Costo promedio por MW.
- Diferentes tipos de cooling.

No se utilizarán tarifas específicas del cliente.

---

## Arquitectura técnica

- El frontend y backend serán aplicaciones separadas.
- La comunicación entre ambos sistemas se realizará mediante una **API REST**.
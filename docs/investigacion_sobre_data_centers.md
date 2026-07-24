# Investigación sobre Data Centers

## ¿Qué es un Data Center?

Imagina un edificio enorme lleno de computadoras (**servidores**).

Su trabajo es ejecutar aplicaciones como:

- Netflix
- Google
- Amazon
- Bancos
- Inteligencia Artificial
- ChatGPT
- ERP de empresas

Todo ese edificio consume muchísima electricidad.

Pero no toda esa energía termina haciendo trabajo útil.

Ahí nace el problema que **PhysaFlow** quiere mostrar.

---

# 1. Facility MW

**Facility** significa:

Todo el edificio, no solamente los servidores.

Incluye:

- Servidores
- Aire acondicionado industrial
- Ventiladores
- UPS
- Iluminación
- Transformadores
- Bombas
- Etc.

**MW** significa **MegaWatts**, una medida de potencia eléctrica.

### Ejemplo

Un Data Center puede tener:

| Concepto | Valor |
|----------|-------|
| Facility Capacity | **20 MW** |

Eso significa que el edificio completo puede consumir hasta **20 MegaWatts**.

No quiere decir que hoy los esté usando, sino que tiene esa capacidad instalada.

### Analogía

Podemos compararlo con un tanque de agua.

| Tanque | Uso actual |
|--------|------------|
| 20 litros | 8 litros |

---

# 2. IT Load

Ahora imagina únicamente los servidores.

Eso es el **IT Load**.

**IT = Information Technology**

Es decir, la energía utilizada únicamente por las computadoras.

### Ejemplo

```text
Facility      20 MW
      │
      ├── Servidores   12 MW
      ├── Cooling       4 MW
      └── Otros         4 MW
```

En este caso:

**IT Load = 12 MW**

---

# 3. Cooling

Los servidores producen muchísimo calor.

Si no se enfrían:

- Se apagan
- Fallan
- Reducen su rendimiento

Por eso existen enormes sistemas de enfriamiento.

**Cooling** significa toda la energía utilizada para enfriar el Data Center.

### Ejemplo

```text
Facility   20 MW
      │
      ├── Cooling   5 MW
      └── IT       15 MW
```

Si mejoras el sistema de Cooling:

```text
Antes: 5 MW
Después: 3 MW

Ahorro: 2 MW
```

---

# 4. Workload

Aquí aparece otro concepto importante.

Los servidores pueden estar encendidos...

...pero sin realizar trabajo útil.

### Ejemplo de bajo Workload

- CPU al 10%
- Memoria casi vacía
- Sin usuarios

Está consumiendo electricidad.

Pero casi no hace trabajo.

### Ejemplo de alto Workload

- CPU al 85%
- Miles de usuarios
- Muchos procesos

En este caso la energía se aprovecha mucho mejor.

## Relación entre conceptos

```text
Facility
│
├── Cooling
│
└── IT
      │
      └── Workload
```

### Analogía del agua

```text
Toda el agua
      │
Parte se pierde en tuberías
      │
Llega a las máquinas
      │
Otra parte se desperdicia
      │
Solo una parte realiza trabajo útil
```

---

# 5. Stranded Capacity

Este es el concepto principal del proyecto.

**Stranded** significa:

> Desaprovechado.

**Capacity** significa:

> Capacidad.

Por lo tanto:

**Stranded Capacity = Capacidad desperdiciada**

### Ejemplo

Capacidad total:

**20 MW**

Trabajo útil:

**12 MW**

Capacidad desperdiciada:

**8 MW**

Esos 8 MW siguen costando dinero.

---

# 6. Annual Cost

Una vez calculado el desperdicio, éste se convierte en dinero.

### Ejemplo

| Concepto | Valor |
|----------|-------|
| Energía desperdiciada | 4 MW |
| Costo por MW | \$300,000 USD |

Cálculo:

```text
4 × 300,000 = 1.2 millones USD
```

Ese sería el **Annual Cost**.

---

# 7. Comparación de escenarios

Supongamos que mejoras el sistema de Cooling.

## Antes

| Concepto | Valor |
|----------|-------|
| Cooling | 5 MW |
| Costo | 2 M USD |

## Después

| Concepto | Valor |
|----------|-------|
| Cooling | 3 MW |
| Costo | 1.3 M USD |

La comparación de escenarios permite responder preguntas como:

- ¿Qué pasa si mejoro el enfriamiento?
- ¿Qué pasa si aumento la utilización?
- ¿Qué pasa si reduzco servidores?

Es muy útil para justificar inversiones.

---

# Reglas de negocio

Aquí todavía existe información faltante.

La descripción indica que el usuario ingresa:

- Facility MW
- Utilización
- Cooling

Y obtiene:

- Stranded Capacity
- MW desperdiciados
- Annual Cost

Sin embargo, **no explica cómo se realizan esos cálculos**.

Una regla de negocio es simplemente una decisión del negocio.

---

## Ejemplo

Si el usuario captura:

| Campo | Valor |
|--------|-------|
| Facility | 20 MW |
| Utilización | 60% |
| Cooling | Air Cooling |

¿Cómo se calcula?

Actualmente no lo sabemos.

---

## Posible fórmula (solo como ejemplo)

> **Esta fórmula NO es oficial.**

```text
IT Load = Facility × Utilización
```

Ejemplo:

```text
20 MW × 60% = 12 MW
```

Supongamos además que Cooling aplica un factor de eficiencia.

| Tipo | Factor |
|------|--------|
| Air Cooling | 85% |
| Liquid Cooling | 95% |

Entonces:

```text
Trabajo útil = 12 MW × 85%

= 10.2 MW
```

Finalmente:

```text
Stranded Capacity

20 - 10.2

= 9.8 MW
```

Y posteriormente:

```text
Costo

9.8 × costo por MW
```

**Todo este ejemplo es únicamente ilustrativo.**

La descripción del reto nunca especifica la fórmula oficial.

---

# Preguntas que el equipo debería hacer

## Facility

- ¿Cuál es el rango permitido?
    - 1–20 MW
    - 1–100 MW
    - 0–1000 MW

## Utilización

¿Debe capturarse como?

- 65
- 65%

## Cooling

¿Cuáles son las opciones?

- Air
- Liquid
- Hybrid
- Immersion

## Sobre el cálculo

- ¿Existe una fórmula oficial?
- ¿Quién la proporciona?

## Sobre el costo

- ¿Es fijo?
- ¿Depende del país?
- ¿Depende del precio de la energía?

## Sobre los resultados

¿Por qué se muestra un rango?

Ejemplo:

```
1.5M – 2.1M USD
```

- ¿Existe incertidumbre?
- ¿Depende del tipo de Data Center?
- ¿Depende del costo energético?

## Comparación de escenarios

- ¿Cuántos escenarios se pueden comparar?
    - 2
    - 5
    - 10

- ¿Se pueden guardar?

---

# Conclusión

Mi impresión es que **la fórmula de cálculo representa el mayor riesgo del proyecto en este momento**.

Sin una definición clara de las reglas de negocio, el equipo puede avanzar en el diseño visual, pero existe el riesgo de construir una interfaz que posteriormente no refleje el comportamiento real de la calculadora.

Mi recomendación sería que esta sea una de las primeras dudas que el equipo aclare con el **Product Owner** o con la persona que definió el reto, antes de invertir demasiado tiempo en las pantallas de resultados.

# Simulación de colas en el parqueadero del centro comercial Supercentro

**Estudiante:** Pablo Martínez Ortiz\
**Asignatura:** Simulación\
**Programa académico:** Ingeniería de Software y Datos\
**Año:** 2026 - S2

Código en Python (Google Colab) que simula las salidas de un parqueadero con tres cajeros automáticos de pago y evalúa si tres cajeros bastan o conviene ampliar el servicio.

## Contexto

En cada salida del parqueadero hay tres cajeros, cada uno con su propia fila, sin cambio de fila ni abandono. El usuario digita la placa, selecciona su vehículo y paga. El tiempo que tarda depende de qué tan ágil sea con la pantalla: hay usuarios rápidos, normales, lentos y muy lentos.

El trabajo responde cuatro preguntas:

1. ¿Cuántas réplicas hacen falta y desde qué cliente el sistema está en estado estable?
2. ¿Qué cajero tiene el menor y el mayor tiempo promedio de atención, y cuántos usuarios de cada tipo pasan por ellos?
3. ¿Bastan tres cajeros por salida? Si no, ¿qué estrategia conviene?
4. ¿El modelo es correcto (verificación), reproduce sus entradas (calibración) y coincide con la teoría (validación)?

## Modelo

Cada cajero es una cola de un solo servidor, con disciplina FIFO y capacidad infinita. Los tres cajeros de una salida son independientes. La espera se calcula con la recursión de Lindley:

```
Wq(n+1) = max(0, Wq(n) + S(n) − A(n+1))
```

donde `S(n)` es el servicio del cliente n y `A(n+1)` es el tiempo entre la llegada de n y la de n+1.

### Parámetros de entrada

| Tipo | Servicio medio (min) | Tiempo medio entre llegadas (min) | Proporción |
|---|---|---|---|
| Rápido | 1 | 3 | 25 % |
| Normal | 3 | 3 | 20 % |
| Lento | 4 | 5 | 27,5 % |
| Muy lento | 6 | 7 | 27,5 % |

Todos los tiempos son exponenciales con la media indicada.

### Supuestos

- **Una cola por cajero con mezcla de usuarios.** Modelar cada tipo como una cola independiente dejaría a los usuarios normales con ρ = 3/3 = 1, es decir, sin estado estable. Por eso cada llegada sortea su tipo con las proporciones de la tabla.
- **Acople tipo–llegada.** El tipo del cliente define su tiempo de servicio y también el tiempo transcurrido desde la llegada anterior.
- **Reparto 27,5 % / 27,5 %.** El enunciado solo dice que "el resto" son lentos o muy lentos. El 55 % restante se repartió por igual.
- **Demanda constante al cambiar el número de cajeros.** Al pasar de 3 a K cajeros, el flujo total de la salida se mantiene y se reparte en partes iguales (el tiempo entre llegadas de cada cajero se multiplica por K/3).
- **Servicio hiperexponencial.** Al ser una mezcla de exponenciales, cada cajero es en rigor un M/G/1. Se conserva la etiqueta M/M/1 del enunciado.

Con estos parámetros, cada cajero recibe un cliente cada 4,65 min y lo atiende en 3,6 min en promedio (ρ teórico ≈ 0,774).

## Métricas

| Métrica | Definición |
|---|---|
| `Wq` | Espera en cola (min) |
| `W` | Tiempo en el sistema = espera + servicio (min) |
| `ρ` | Utilización = tiempo total de servicio / tiempo observado |
| `Lq` | Longitud media de cola, por la ley de Little (suma de esperas / tiempo observado) |
| `P(Wq>5)` | Proporción de clientes que esperan más de 5 minutos |

### Criterios de decisión

| Métrica | Valor aceptable | Valor crítico |
|---|---|---|
| Wq | < 3 min | > 5 min |
| W | < 5 min | > 8 min |
| Utilización | 60 % – 85 % | > 90 % |
| Lq | < 3 clientes | > 5 clientes |
| P(Wq > 5 min) | < 10 % | > 20 % |

Regla adoptada: un escenario es aceptable si **ninguna** métrica queda en zona crítica. Entre los aceptables se elige el de menos cajeros.

## Herramientas

- **Entorno:** Google Colab (también corre en Jupyter).
- **Lenguaje:** Python 3.
- **Librerías:** `numpy` (generación de variables aleatorias y simulación), `pandas` (tablas), `scipy.stats` (intervalos de confianza, ANOVA, pruebas t y Kolmogorov-Smirnov), `matplotlib` (gráficas) e `IPython.display` (visualización de tablas en el notebook).

Todas vienen preinstaladas en Colab. En un entorno local:

```bash
pip install numpy pandas scipy matplotlib ipython
```

## Estructura del código

El notebook tiene seis celdas que se ejecutan **en orden**.

| Celda | Contenido | Salidas |
|---|---|---|
| 1 | Parámetros, teoría M/M/1 por tipo, teoría de la mezcla (Pollaczek-Khinchine) y motor de simulación (`lindley`, `simular`, `recortar`, `metricas`) | Tabla teórica por tipo; ρ de la mezcla; Wq teórico |
| 2 | Número de réplicas (promedio acumulado) y detección del transitorio (método de Welch) | Gráficas de estabilización y de Welch; `R_FINAL`, `CORTE` |
| 3 | Punto 1 (estadísticas por cajero), Punto 2 (usuarios por tipo) y Punto 3 (escenarios y criterios) | Tablas y gráficas de cajeros, tipos y escenarios |
| 4 | Punto 4: verificación, calibración, validación y diagrama del proceso | Pruebas contra la teoría; diagrama V&V |
| 5 | Punto 5: comparación con y sin estado transitorio | Gráfica de 4 paneles y tabla comparativa |
| 6 | Escenarios combinados (más cajeros + mejora de interfaz) y figura resumen | Tabla de 7 escenarios, clasificación y gráfica de 3 paneles |

### Funciones principales

- `lindley(gap, s)`: espera en cola de cada cliente (FIFO, un servidor).
- `simular(R, K, N, factor_llegada, serv, acoplado)`: simula R réplicas de K cajeros con N clientes cada uno.
- `recortar(sim, R)`: se queda con las primeras R réplicas.
- `metricas(sim, d)`: métricas por réplica y cajero, descartando los primeros `d` clientes.
- `evaluar(nombre, K, serv)`: simula un escenario de K cajeros y devuelve sus métricas sin transitorio.

## Cómo ejecutarlo

1. Abrir el notebook en Google Colab.
2. Ejecutar las celdas de la 1 a la 6, en orden (`Entorno de ejecución → Ejecutar todas`).
3. Revisar que no aparezca ningún aviso `OJO` en la celda 2. Si aparece, ver la sección siguiente.

El tiempo de ejecución es de pocos minutos: la recursión de Lindley está vectorizada sobre réplicas y cajeros.

## Parámetros ajustables

| Variable | Dónde | Valor por defecto | Qué controla |
|---|---|---|---|
| `N_CLIENTES` | Celda 1 | 2000 | Clientes por cajero en cada réplica. Si el aviso `OJO` dice que el transitorio ocupa más de la mitad, súbelo |
| `PROB` | Celda 1 | `[.25, .20, .275, .275]` | Proporción de cada tipo de usuario |
| `R_MAX` | Celda 2 | 600 | Réplicas piloto. Con ellas se determina `R_FINAL` y se dibuja la curva de Welch |
| `EPS` | Celda 2 | 0,02 | Precisión relativa exigida al IC 95 % del promedio acumulado |
| `V`, `TOL` | Celda 2 | 50, 0,05 | Ventana de suavizado y banda de tolerancia para el fin del transitorio |
| `CRIT` | Celda 3 | Ver tabla de criterios | Límites aceptable y crítico de cada métrica |
| `serv_ux` | Celda 3 | Servicio de lentos y muy lentos × 0,75 | Mejora de interfaz simulada |

## Resultados principales

Con semilla `2026`: 105 réplicas, 2000 clientes por cajero y transitorio de 109 clientes por cajero.

| Escenario | Wq (min) | W (min) | Utilización | Lq | P(Wq>5) | Métricas críticas |
|---|---|---|---|---|---|---|
| 3 cajeros (actual) | 15,70 | 19,31 | 77,4 % | 3,375 | 61,1 % | 3 |
| 4 cajeros | 6,47 | 10,07 | 58,1 % | 1,046 | 37,4 % | 3 |
| 5 cajeros | 4,09 | 7,70 | 46,5 % | 0,528 | 26,4 % | 1 |
| 6 cajeros | 3,03 | 6,62 | 38,7 % | 0,326 | 20,3 % | 1 |
| 3 cajeros + mejora | 5,99 | 8,91 | 62,4 % | 1,285 | 37,5 % | 3 |
| 4 cajeros + mejora | 3,25 | 6,16 | 47,0 % | 0,525 | 22,8 % | 1 |
| 5 cajeros + mejora | 2,28 | 5,19 | 37,7 % | 0,295 | 16,4 % | 0 |

- Tres cajeros no bastan: tres métricas quedan en zona crítica.
- Los tres cajeros no se diferencian entre sí (ANOVA, p = 0,156). El "mejor" y el "peor" son ruido.
- Solo **5 cajeros + mejora de interfaz** deja todas las métricas fuera de la zona crítica.
- Los seis cajeros quedan al límite (P(Wq>5) = 20,3 % contra un umbral de 20 %).
- La mejora del 25 % en el servicio de lentos y muy lentos es un supuesto, no un dato medido.

## Verificación, calibración y validación

- **Verificación:** traza manual de 5 clientes (esperado `[0, 2, 1, 1, 0]`) y casos extremos (servicio casi nulo → Wq ≈ 0; ρ > 1 → Wq crece sin límite).
- **Calibración:** como no hay datos reales, se comprueba que el generador reproduce proporciones, medias y forma exponencial de las entradas (prueba de Kolmogorov-Smirnov).
- **Validación:** M/M/1 puro por tipo contra las fórmulas teóricas (errores menores al 1 %); el tipo normal (ρ = 1) confirma que no hay estado estable; la mezcla con llegadas Poisson se compara con Pollaczek-Khinchine.

```mermaid
flowchart TD
    A["Definición del problema<br/>(enunciado y parámetros)"] --> B["Construcción del modelo<br/>(Lindley + tipos de usuario)"]
    B --> C["VERIFICACIÓN<br/>traza manual, casos extremos"]
    C --> D["CALIBRACIÓN<br/>medias, proporciones, KS exponencial"]
    D --> E["VALIDACIÓN<br/>M/M/1 teórico y Pollaczek-Khinchine"]
    E --> F["Modelo validado:<br/>réplicas, transitorio y resultados"]

    C -. "¿falla?<br/>corregir código" .-> B
    E -. "¿no coincide?<br/>revisar modelo" .-> B

    classDef caja fill:#e8f1fa,stroke:#1f4e79,stroke-width:1.5px,color:#000
    class A,B,C,D,E,F caja

    linkStyle 5,6 stroke:#ff0000,stroke-width:2px,color:#ff0000
```

## Reproducibilidad

- La semilla es fija (`np.random.default_rng(2026)`).
- Las celdas comparten un único generador aleatorio, así que **el orden de ejecución importa**. Ejecutar la celda 3 antes de la 2, o repetir una celda por separado, cambia los números (no las conclusiones).
- Las celdas 1 a 6, ejecutadas en orden con esa semilla, reproducen las tablas del informe.

## Limitaciones

- Los supuestos de la sección *Modelo* (reparto 27,5 %/27,5 %, acople tipo–llegada, reparto parejo de la demanda) no están contrastados con datos reales del parqueadero.
- Las filas independientes dejan fuera el cambio de fila, que los conductores reales sí hacen.
- La mejora de interfaz es hipotética y el código no estima su costo ni el de agregar cajeros.
- El transitorio (109 clientes por cajero, unas 8,5 horas de operación) es largo respecto a un día de servicio. Si la salida arranca vacía cada mañana, el estado estable sobrestima la espera de un día normal.
- Con 105 réplicas, diferencias de unas pocas milésimas (por ejemplo, 0,203 contra 0,200 en `P(Wq>5)`) no se distinguen del azar.


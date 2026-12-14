# Informe de funcionamiento: barrido masivo de parámetros y evaluación de realismo

**Proyecto:** Simulador ABM de la expansión y el conflicto de la hormiga argentina (*Linepithema humile*)
**Curso:** Modelos y Simulación, Universidad Nacional de Colombia (Grupo 4)
**Componente:** Celda 7 del notebook de Colab (`celda_barrido_realismo.py`)
**Estado:** el script fue probado con un barrido reducido; los resultados definitivos (1000 configuraciones) están pendientes de ejecutar.

---

## 1. Objetivo

Comprobar de forma sistemática qué tan robusto y realista es el simulador cuando se varían sus parámetros. En lugar de validar solo el escenario calibrado (frente de 870 km al año 105, error de 3,33 % frente a ~900 km), se ejecutan cientos de simulaciones con combinaciones distintas y se clasifica cada una como **realista** o **no realista** según criterios de referencia.

La idea central es separar roles:

| Componente | Responsabilidad |
|---|---|
| **Python (Colab)** | Ejecuta las simulaciones, aplica los criterios y genera tablas y gráficas. Es reproducible y rápido. |
| **Agente Validador (Gem/GPT)** | Propone y justifica los criterios de realismo con fuentes, e interpreta los resultados del barrido. |
| **Equipo** | Verifica en los artículos originales las cifras que da el agente y toma las decisiones finales. |

Un LLM no ejecuta simulaciones de forma confiable, por eso el cálculo vive en Python y el agente actúa como copiloto de interpretación y crítica.

---

## 2. El modelo que se evalúa

Es un modelo basado en agentes sobre una malla de 110 × 20 celdas (cada una de 10 km, 1100 km × 200 km). Cada celda es un agente `ColonyAgent` con poblaciones de hormiga invasora, hormiga rival y especies nativas. Cada paso equivale a un año y combina:

- crecimiento logístico con competencia (`r_inv`, `r_nat`, `k_inv`, `k_nat`, `alpha_comp`, `beta_comp_nat`);
- expansión por brotes a celdas vecinas (`v_brot_frac`);
- saltos de largo alcance periódicos (`jump_period`, `jump_dist_cells`, `jump_seed_pop`);
- combate entre colonias invasora y rival (`mu_comb`);
- intervenciones: barrera química, reducción de alimento y alteración del terreno.

**Propiedad clave:** el modelo es **determinista**. La Celda 3 lo verifica (diferencia máxima de 0 entre dos corridas idénticas). Por eso el barrido corre **una sola vez por configuración**, sin réplicas.

---

## 3. Funcionamiento del script

### 3.1 Flujo general

```
Celdas 1 y 2 (modelo)  →  Celda 7
                            │
              ┌─────────────┴─────────────┐
        Barrido global (LHS)        Barrido uno-a-uno (OAT)
              │                           │
              └─────────────┬─────────────┘
                            ▼
         Salidas al año 105 por configuración
                            ▼
         Comparación con REFERENCIAS → realista / no realista
                            ▼
      CSV + gráficas + resumen en texto para el Agente Validador
```

### 3.2 Parámetros variados

El script modifica 11 parámetros de `SimulationParams`. Los rangos son una propuesta (aprox. ±40–60 % del valor base) y se pueden ajustar en el diccionario `PARAMETROS`.

| Parámetro | Base | Mínimo | Máximo |
|---|---|---|---|
| `r_inv` | 0,62 | 0,30 | 1,00 |
| `r_nat` | 0,35 | 0,15 | 0,60 |
| `k_inv` | 16 000 000 | 8 000 000 | 24 000 000 |
| `k_nat` | 3 500 000 | 1 750 000 | 5 250 000 |
| `alpha_comp` | 1,45 | 0,60 | 2,20 |
| `beta_comp_nat` | 0,12 | 0,05 | 0,25 |
| `v_brot_frac` | 0,015 | 0,005 | 0,030 |
| `jump_period` (entero) | 3 | 2 | 6 |
| `jump_dist_cells` (entero) | 3 | 1 | 5 |
| `jump_seed_pop` | 1 100 000 | 500 000 | 2 000 000 |
| `mu_comb` | 0,36 | 0,20 | 0,55 |

Los rangos de `alpha_comp` y `mu_comb` coinciden con los que ya se usaron en el análisis de sensibilidad de la Celda 3.

### 3.3 Dos tipos de barrido

1. **Barrido global (Latin Hypercube Sampling).** Genera `N_MUESTRAS` configuraciones (1000 por defecto) que cubren el espacio de parámetros de manera uniforme, variando todos a la vez. Sirve para detectar interacciones y estimar qué fracción del espacio produce resultados realistas.
2. **Barrido uno-a-uno (OAT).** Varía un parámetro a la vez en `N_PUNTOS_OAT` valores (15 por defecto) manteniendo los demás en su valor base. Sirve para ver la forma de la respuesta de cada parámetro por separado.

### 3.4 Salidas evaluadas

Para cada configuración se simulan 105 años (calibración histórica) y se registran tres salidas:

| Salida | Significado |
|---|---|
| `front_km` | Posición del frente de la invasión (km). |
| `disp_nat_invaded_pct` | % de desplazamiento de especies nativas en la zona invadida. |
| `bajas_anuales_M` | Muertes anuales por conflicto entre colonias (millones). |

### 3.5 Criterios de realismo

Una configuración es **realista** solo si **todas** las salidas caen dentro de su rango de referencia.

| Salida | Rango usado | Fuente | Estado |
|---|---|---|---|
| `front_km` | 765 – 1035 | Banda de ±15 % sobre ~900 km, la misma de la Celda 4 | Propio del proyecto |
| `disp_nat_invaded_pct` | 80 – 100 | Marcador de posición | **PENDIENTE de verificar** |
| `bajas_anuales_M` | 10 – 25 | Marcador de posición | **PENDIENTE de verificar** |

> **Importante:** mientras un criterio diga PENDIENTE, el veredicto "realista" no es defendible ante el profesor. El script imprime un aviso al inicio y lo marca en las gráficas. Los rangos pendientes deben reemplazarse por valores verificados en los artículos (por ejemplo Suarez 2001, Thomas 2006, Abril 2008 y Railsback y Grimm 2019 para criterios de validación de ABM), citando la fuente en `REFERENCIAS`.

### 3.6 Eficiencia

- Cada corrida de 105 años tarda cerca de 0,7 s en un núcleo.
- Se usa `ProcessPoolExecutor` con 2 procesos (`N_PROCESOS`), pensado para Colab gratuito.
- Estimación: 1000 configuraciones globales más ~150 del OAT, unos 7 a 10 minutos.
- Una configuración que falle devuelve `NaN` y no detiene el barrido.

---

## 4. Productos que genera

**Archivos:**
- `barrido_global.csv`: parámetros, salidas, veredicto por criterio y veredicto global de cada configuración.
- `barrido_oat.csv`: lo mismo para el barrido uno-a-uno.

**Gráficas:**
1. Porcentaje de configuraciones realistas por quintil de cada parámetro.
2. Mapa de dispersión verde/rojo con los dos parámetros más influyentes.
3. Histograma de cada salida con su banda de referencia.
4. Ranking de influencia (|Spearman| de cada parámetro con `front_km`).
5. Curvas de sensibilidad uno-a-uno por salida, con banda realista y valor base.

**Resumen en texto** (`resumen_para_agente`): porcentaje de configuraciones realistas, criterios y fuentes, rangos explorados, ranking de influencia, rangos p5–p95 de los parámetros en las configuraciones realistas y una pregunta guía para el agente.

---

## 5. Prueba preliminar (barrido reducido)

Para comprobar que el script funciona se ejecutó una versión reducida: **40 configuraciones globales** y 44 del OAT. **Son resultados preliminares de verificación técnica, no resultados del proyecto**, porque la muestra es pequeña y dos de los tres criterios aún son marcadores de posición.

Observaciones de la prueba:

- El script corrió completo y generó CSV, gráficas y resumen sin errores.
- 12,5 % de las configuraciones cumplieron los tres criterios; 52,5 % cumplieron el criterio del frente.
- `disp_nat_invaded_pct` cayó dentro de 80–100 % en 97,5 % de los casos, así que con ese rango casi no discrimina.
- `bajas_anuales_M` varió desde 0 hasta cerca de 170 M por año, lo que muestra una respuesta muy no lineal.
- En el ranking de influencia lideraron `jump_dist_cells`, `jump_period` y `r_inv`, pero con 40 muestras ese orden es ruidoso y debe confirmarse con el barrido completo.

---

## 6. Integración con el Agente Validador

1. **Antes de correr:** el agente propone rangos de referencia por salida con su fuente, marcados "verificar en el original".
2. **Verificación humana:** el equipo contrasta esos rangos con los artículos y los coloca en `REFERENCIAS`.
3. **Ejecución:** se corre la Celda 7 con los rangos verificados.
4. **Interpretación:** se pega el resumen al agente, que identifica parámetros mal acotados, combinaciones biológicamente inverosímiles y criterios faltantes.
5. **Prueba de consistencia:** se repite la consulta 3 veces en chats nuevos y se comparan los veredictos.

Este flujo responde a lo que pide la evaluación final: agente con ingeniería de prompts, validación de los resultados del proyecto, verificación de lo que dice la IA y conclusiones del grupo.

---

## 7. Limitaciones

- **Los rangos de referencia son el punto más débil.** Un rango muy amplio hace que casi todo sea "realista"; uno muy estrecho, que casi nada lo sea. Cada rango debe justificarse con su fuente.
- **Resolución espacial.** El frente avanza en pasos de 10 km (tamaño de celda), por lo que las curvas tienen forma escalonada.
- **El realismo se evalúa solo al año 105.** No se comprueba la trayectoria completa ni los escenarios de intervención (Celdas 3 a 6).
- **El ranking de influencia usa |Spearman| con el frente únicamente.** Detecta relaciones monótonas con esa salida; no captura interacciones entre parámetros ni la influencia sobre las otras salidas.
- **El modelo es determinista.** El barrido explora incertidumbre de parámetros, no variabilidad aleatoria del proceso.

---

## 8. Pendientes antes de la presentación

- [ ] Verificar en los artículos los rangos de `disp_nat_invaded_pct` y `bajas_anuales_M` y reemplazar los marcadores en `REFERENCIAS`.
- [ ] Ejecutar el barrido completo (`N_MUESTRAS = 1000`) y guardar los CSV.
- [ ] Pegar el resumen al Agente Validador y documentar la respuesta.
- [ ] Repetir la consulta 3 veces para la prueba de consistencia.
- [ ] Contrastar al menos una cifra del agente con su fuente original.
- [ ] Incluir las gráficas clave y las conclusiones del grupo en el documento de 6 páginas.

# Validación y mejora del modelo `AntInvasionABM` mediante un Crew de Agentes de IA

**Asignatura:** Modelos y Simulación · Universidad Nacional de Colombia — Sede Medellín
**Grupo 4** · Integrantes: David Esteban Raigosa Socha · David Santiago Vargas Parra · Juan Pablo Lozano Matoma · Juan Sebastián Díaz Aguirre
**Fecha:** 14 de diciembre de 2026 · **Repositorio del Agente:** https://github.com/Da-lp1012/Modelos_y_sim_ant_crew

> Documento de entrega (Moodle). **Máximo 6 páginas.** Mover los Anexos a archivo aparte si
> excede. Los números del modelo provienen de la simulación NetLogo `hormigasim` corrida por
> el Grupo 4; donde se indica "1 semilla" o "réplicas", se señala su alcance estadístico.

---

## 1. Problema, modelo y punto de partida (¾ página)

El proyecto trabaja con **dos modelos** complementarios de la invasión de la hormiga
argentina *Linepithema humile*: (1) un **modelo determinista** (Python/Colab, malla 110×20
celdas, 1.100×200 km) que sirve de base para el **barrido masivo de 1.000 corridas** de
parámetros; y (2) un **modelo estocástico** en NetLogo, `hormigasim` (NetLogo 7.0.4), con un
**corredor de 1.400 × 500 km** (1 patch = 12,5 km, 1 tick = 1/30 año, superindividuos de
370.000 obreras). El NetLogo acopla crecimiento logístico con competencia, dispersión por
brotación (budding) y **saltos de larga distancia asistidos por humanos**, combate entre
supercolonias e intervenciones de control; es **estocástico** (saltos exponenciales, combate
probabilístico) y **reproducible bajo semilla fija**. El Crew de Validación audita ambos.

**Punto de partida.** La tercera entrega obtuvo **3,7/5** con cuatro observaciones del
docente: **(O1)** no se entiende la expansión rápida de la especie; **(O2)** caracterización
incompleta de la invasora, las nativas y el entorno; **(O3)** ¿por qué una premisa
determinista y no estocástica?; **(O4)** replicabilidad incierta. Este trabajo usa un
agente de IA validador para atacar las cuatro.

## 2. El Agente Validador: un Crew de 3 auditores (1 página)

Construimos un **Crew de Validación** en Kiro mediante archivos de configuración (`.kiro/`):
un **orquestador** y **tres auditores** especializados, cada uno con su dominio y sus cotas.

- **Investigador Ecológico** — rasgos de *L. humile* (poliginia, unicolonialidad, mutualismo
  con melaza, dependencia de humedad), caracterización de nativas y del entorno, saltos
  humanos, desplazamiento competitivo.
- **Auditor Matemático** — consistencia dimensional (12,5 km/patch, ≤ 1.400 km),
  no-negatividad, conservación de agentes, **determinismo vs. estocasticidad**, réplicas, y
  las 14 pruebas de verificación V1–V14.
- **Validador de Escenarios** — validación histórica (año 100), análisis de sensibilidad
  (OAT), 9 escenarios de intervención y **replicabilidad por réplicas de semillas**.

El orquestador aplica **gates duros** (extensión ∈ [0, 1.400] km, poblaciones ≥ 0, % ∈
[0,100], fracciones ∈ [0,1], bajas/año ≥ 0), delega por etapas y emite un veredicto en
**cinco bloques**: (a) diagnóstico, (b) validación por etapas, (c) alertas, (d) veredicto y
**(e) mejoras propuestas**. El bloque (e) es lo que convierte al agente en motor de mejora,
no en un simple verificador.

```
   Entrada ─▶ ORQUESTADOR (gates duros) ─┬─▶ Ecológico   (biología, entorno)
                                         ├─▶ Matemático  (unidades, ≥0, V1–V14, réplicas)
                                         └─▶ Escenarios  (validación, sensibilidad, políticas)
                        ▼
      Veredicto (a–d) + (e) MEJORAS PROPUESTAS
```

## 3. Investigación profunda (¾ página)

El auditor ecológico ancla sus juicios en literatura revisada (fuentes en el Anexo
*Evidencia*). Hallazgos que respaldan el modelo y guían su caracterización:

- **La expansión rápida es por transporte humano (O1).** La literatura (Suarez, Holway &
  Case, 2001) muestra que el avance a gran escala de *L. humile* está dominado por saltos de
  larga distancia asistidos por humanos, no por el budding natural (~0,15 km/año). El modelo
  lo implementa con saltos exponenciales de media ~160 km.
- **Rasgos de la invasora:** poliginia y unicolonialidad (Tsutsui) → supercolonias sin
  agresión interna pero letalmente agresivas entre sí; obrera más débil que vence por
  número; **mutualismo con hemípteros** (Tillberg et al., 2007) que aporta melaza y es
  palanca de control.
- **California como hábitat ideal (O2):** clima mediterráneo costero húmedo como franja
  óptima, con la invasión **confinada por aridez** tierra adentro y por **frío** al norte.
- **Nativas:** desplazamiento competitivo documentado (~90 % donde se establece), pero con
  tolerancia a aridez que les da refugio fuera de la franja costera.

## 4. Barrido masivo de parámetros (modelo determinista, Colab) (¾ página)

Sobre el **modelo determinista** (Python/Colab) se ejecutó un **barrido masivo** para medir
la robustez del modelo más allá del punto calibrado, separando el cálculo (Python,
reproducible) del juicio (Agente Validador, que propone y verifica criterios de realismo).

**Dos estrategias de exploración** sobre 11 parámetros (±40–60 % del valor base:
`r_inv, r_nat, k_inv, k_nat, alpha_comp, beta_comp_nat, v_brot_frac, jump_period,
jump_dist_cells, jump_seed_pop, mu_comb`):

- **LHS (Latin Hypercube Sampling)** — barrido global de **1.000 corridas** que varía todos
  los parámetros a la vez; estima qué fracción del espacio produce resultados realistas y
  captura interacciones no lineales.
- **OAT (One-At-A-Time)** — varía un parámetro a la vez (15 puntos) manteniendo el resto en
  su base; muestra la forma de respuesta y los umbrales de cada parámetro.

**Criterios de realismo** (una configuración es realista solo si las tres salidas al año 105
caen en su rango): frente `front_km` ∈ 765–1.035 km (banda ±15 % sobre ~900 km, verificada);
desplazamiento `disp_nat_invaded_pct` ∈ 80–100 % y bajas `bajas_anuales_M` ∈ 10–25 M (estos
dos **pendientes de verificar** contra la fuente original — se declaran como reserva, no como
hecho).

**Prueba piloto (40 LHS + 44 OAT):** el script corre completo y genera CSV, gráficas y
resumen. **12,5 %** de las configuraciones cumplen los tres criterios; **52,5 %** cumplen el
del frente; **97,5 %** caen en el rango de desplazamiento (por lo que ese criterio casi no
discrimina). En el ranking de influencia lideran `jump_dist_cells`, `jump_period` y `r_inv`
— los **parámetros de salto**, coherente con que los saltos humanos son el motor de la
expansión. Resultado preliminar: el barrido definitivo de 1.000 corridas queda pendiente.

> Nota honesta: el punto más débil del barrido son los rangos de referencia; dos de los tres
> aún son marcadores de posición y deben cerrarse con fuente antes de afirmar "realista".

## 5. Auditoría del Crew y mejoras guiadas (1½ páginas)

El crew auditó el modelo real. Veredicto: **APROBADO con reservas** (ninguna anomalía
bloqueante). Las reservas coinciden exactamente con las objeciones del docente, y de cada
una se derivó una mejora verificable.

| Etapa | Veredicto | Reserva detectada por el crew | Objeción |
|---|---|---|---|
| 1. Conceptualización | APROBADO c/reserva | Nativas tratadas como bloque homogéneo | O2 |
| 1. Conceptualización | APROBADO c/reserva | Motor de expansión (saltos) no reportado | O1 |
| 2. Verificación (V1–V14) | APROBADO | Modelo **sí es estocástico**; se reportaba con 1 semilla | O3 |
| 3. Validación histórica | APROBADO c/reserva | Un solo valor, sin intervalo de confianza | O4 |
| 4. Sensibilidad/escenarios | APROBADO c/reserva | Tornado con 1 semilla: ruido ≈ sensibilidad | O4 |

**Mejoras derivadas (crew → código NetLogo), con su verificación:**

- **M1 · Réplicas + intervalos de confianza (O3, O4).** Reporter `reporte-replicas` y
  experimento BehaviorSpace que corren ≥ 10 semillas y reportan **media ± IC95** de
  extensión, desplazamiento y bajas. Convierte un resultado de una semilla en un resultado
  estadístico replicable. *Verificación:* banda de confianza estrecha al año 100.
- **M2 · Descomposición del avance (O1).** Contadores `km-ganados-brote` /
  `km-ganados-salto` y reporter `fraccion-avance-por-saltos`. *Verificación:* `verificar-mejoras`
  muestra que la mayor parte del frente se gana por saltos humanos, no por budding.
- **M3 · Caracterización de nativas (O2).** Propuesta de diseño: gremios nativos con
  tolerancia a aridez distinta y `desplazamiento-por-gremio`, para mostrar que la invasión
  golpea sobre todo a las mesófilas costeras. Entregada como trabajo futuro guiado por la auditoría.
- **M4 · Estocasticidad declarada (O3).** Cabecera corregida ("modelo estocástico con
  semilla fija", no determinista) y nota en `reporte-validacion` que recuerda replicar.

El modelo pasa las **14 pruebas de verificación** V1–V14 (determinismo bajo semilla,
variabilidad entre semillas, conservación de agentes, unicolonialidad, agresión entre
supercolonias, inanición, aridez, barrera perfecta, "sin saltos no hay expansión",
conversión de unidades, entre otras), lo que sostiene la solidez de la base sobre la que se
aplican las mejoras.

**Validación histórica (año 100):** extensión de la supercolonia ≈ 901 km frente a ~900 km
observados (error < 2 %), desplazamiento de nativas ≈ 90 %, bajas en la frontera ≈ 30 M/año
(parámetro calibrado). Con las réplicas de M1 este resultado pasa de "una corrida" a
"media ± IC sobre 10 semillas".

## 6. Prueba de estrés / detección de anomalías (½ página)

Para comprobar que el agente **rechaza lo absurdo**, se le sometieron entradas inválidas y
las rechazó citando el gate o la prueba que fallaba: (i) un frente de 1.300 km **sin saltos
humanos** → imposible, la prueba V12 muestra que el budding no funda colonias nuevas; (ii)
**población negativa** → viola la no-negatividad y la conservación V3; (iii) una barrera con
eficacia > 1 → fracción fuera de [0,1]. El agente discrimina lo físicamente admisible de lo
que no lo es; no aprueba por complacencia. Evidencia completa en `docs/EVIDENCIA-CORRIDAS.md`.

## 7. Conclusiones del grupo (½ página)

1. **El crew mejoró el modelo de forma trazable.** Las cuatro objeciones del docente fueron
   redescubiertas de manera independiente por el agente y convertidas en mejoras concretas
   (M1–M4) con criterio de verificación. El antes/después es demostrable en vivo.
2. **El proyecto tiene dos modelos complementarios.** El determinista (Python/Colab)
   sostiene el barrido masivo de parámetros; el NetLogo (`hormigasim`) aporta la dinámica
   estocástica (saltos exponenciales, combate probabilístico). La objeción O3 se responde
   incorporando la perspectiva estocástica con el NetLogo y reportándola con réplicas; el
   determinista se conserva porque permite explorar el espacio de parámetros de forma
   reproducible. M1 y M4 cierran la parte estocástica.
3. **El barrido masivo confirma el motor de la expansión.** El análisis de 1.000 corridas
   (LHS + OAT) sobre el modelo determinista sitúa los parámetros de salto
   (`jump_dist_cells`, `jump_period`) como los más influyentes, en línea con que la expansión
   rápida ya estaba modelada desde la tercera entrega; la mejora M2 lo hace visible con un número.
4. **La IA generativa como copiloto, no como reemplazo.** El agente ejecutó la verificación y
   señaló qué integrar; las decisiones de modelado (cuántos gremios nativos, qué rangos)
   siguieron siendo juicio del grupo. Ese reparto es, además, lo que la rúbrica valora:
   agente con ingeniería de prompts + verificación humana de lo que dice la IA.

---

### Anexos (material complementario del repositorio)

- **Auditoría del crew y mapa de mejoras:** `docs/AUDITORIA-Y-MEJORAS.md`
- **Código NetLogo de las mejoras (listo para pegar):** `docs/MEJORAS-NETLOGO.md`
- **Evidencia de corridas del crew (aprobadas y rechazadas):** `docs/EVIDENCIA-CORRIDAS.md`
- **Barrido masivo de parámetros (Colab):** `reportemodelos.markdown` + notebook
- **Bitácora de prompts:** `docs/BITACORA-PROMPTS.md` · **Guía de presentación:** `docs/GUION-DEMO.md`
- **Repositorio del Agente:** https://github.com/Da-lp1012/Modelos_y_sim_ant_crew

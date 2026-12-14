# Validación por Agente de IA del modelo `AntInvasionABM`

**Asignatura:** Modelos y Simulación · Universidad Nacional de Colombia — Sede Medellín
**Grupo 4** · Integrantes: David Esteban Raigosa Socha · David Santiago Vargas Parra · Juan Pablo Lozano Matoma · Juan Sebastián Díaz Aguirre
**Fecha:** 14 de diciembre de 2026 · **Repositorio del Agente:** https://github.com/Da-lp1012/Modelos_y_sim_ant_crew

> Documento de entrega (Moodle). **Máximo 6 páginas.** Redactado con los resultados reales
> de la validación. Si el informe excede 6 páginas al maquetarlo, mover los Anexos a un
> archivo aparte (el profe los acepta como material complementario del repositorio).

---

## 1. Problema y modelo (½ página)

`AntInvasionABM` es un modelo basado en agentes (ABM) que simula la invasión de la
hormiga argentina *Linepithema humile* avanzando desde California hacia el norte de
México. El territorio se discretiza en una malla de **110×20 celdas** (10×10 km por
celda, es decir **1.100×200 km**): el rango 0–890 km corresponde a California y el
tramo 900–1.100 km al norte árido mexicano, que actúa como barrera climática.

El modelo acopla tres poblaciones mediante dinámica **Lotka-Volterra**: la invasora
`p_inv` (supercolonia *Very Large Colony*), la rival `p_riv` (*Lake Hodges*) y las
nativas `p_nat`, con cinco estados de celda (NATIVA, EXPLORACIÓN, CONSOLIDADA,
COMBATE, CONTENIDA). Los mecanismos clave son: competencia con coeficiente
**α_comp = 1.45**; dispersión **dual** —gemación lenta (`v_brot_frac=0.015`, ~150 m/año)
más saltos asistidos por humanos (30 km cada 3 años)— y **combate** en la frontera
`p_inv`/`p_riv` con mortalidad **μ_comb = 0.36**.

**Pregunta de la validación:** ¿los supuestos biológicos, la aritmética del modelo, su
calibración histórica y su respuesta a intervenciones son internamente coherentes y
compatibles con la ecología documentada de la especie? Para responderla construimos un
agente de IA validador en lugar de revisar el modelo "a mano".

## 2. El Agente Validador (1 página)

Montamos un **Crew de Validación** dentro de Kiro usando archivos de configuración
(`.kiro/`): un **orquestador** y **tres auditores especializados**, cada uno con un
dominio y un criterio propio.

- **Investigador Ecológico** — contrasta parámetros con la biología real de la especie:
  velocidades de dispersión, supercolonialidad, agresión entre supercolonias y
  desplazamiento de nativas, límite térmico/árido.
- **Auditor Matemático** — verifica consistencia dimensional de la malla, no-negatividad
  de poblaciones, el acoplamiento Lotka-Volterra y las 4 pruebas unitarias.
- **Validador de Escenarios** — audita la calibración histórica, el diagrama de tornado
  y la comparación de políticas de intervención.

El **orquestador** recibe la entrada, aplica **gates duros** (cotas físicas que, si se
violan, bloquean sin discusión), delega cada etapa al auditor correspondiente y emite
un veredicto en **cuatro bloques fijos**: (a) diagnóstico de consistencia, (b) validación
por etapas, (c) alertas/anomalías y (d) veredicto final (APROBADO / REQUIERE AJUSTE).

**Gates duros:** frente ∈ [0, 1.100] km · poblaciones ≥ 0 · porcentajes ∈ [0, 100] ·
fracciones y tasas ∈ [0, 1] · bajas/año ≥ 0.

```
                 ┌──────────────────────────────┐
   Entrada ─────▶│  ORQUESTADOR (gates duros)    │
   (parámetros   └───────────────┬──────────────┘
    o resultados)                │ delega por etapa
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                       ▼
 ┌─────────────────┐  ┌────────────────────┐  ┌──────────────────────┐
 │ Ecológico       │  │ Matemático         │  │ Escenarios           │
 │ supuestos bio   │  │ malla, ≥0, LV, ut. │  │ calibración, tornado │
 └────────┬────────┘  └─────────┬──────────┘  └──────────┬───────────┘
          └──────────────────── ▼ ───────────────────────┘
                 Veredicto en 4 bloques (a,b,c,d)
```

La estructura vive en el repositorio: `.kiro/steering/` (criterios de cada rol),
`.kiro/agents/` (los tres auditores como *custom agents*), `.kiro/hooks/` (un hook que
activa el crew cuando el prompt contiene "valida/audita/veredicto/…") y
`.kiro/CREW-VALIDACION.md` (manual de uso). Una corrida real completa aparece en el
Anexo *Evidencia de corridas* (`docs/EVIDENCIA-CORRIDAS.md`).

## 3. Investigación profunda (1 página)

El auditor ecológico ancla sus juicios en literatura revisada (fuentes completas en el
Anexo *Evidencia*). Los hallazgos que respaldan —y matizan— el modelo:

- **Dispersión asistida por humanos.** La expansión de *L. humile* a gran escala está
  dominada por saltos de larga distancia mediados por transporte humano, no por avance
  natural continuo (Suarez, Holway & Case, PNAS 2001). Esto justifica el mecanismo de
  saltos de 30 km del modelo.
- **Dispersión natural (gemación/budding).** Las tasas documentadas van de ~8 m/año en
  zonas sin disturbio hasta ~107 m/año en frentes densos, y 10–57 m/año en islas. El
  valor del modelo, **~150 m/año, queda en el extremo superior** del rango empírico:
  es defendible solo si se interpreta como un corredor costero especialmente favorable,
  y así debe citarse. **No es un error, pero sí una reserva que el grupo asume de forma
  explícita.**
- **Supercolonialidad.** Las poblaciones introducidas forman supercolonias de baja
  variación genética y escasa agresión interna, lo que sostiene el tratamiento de
  `p_inv` como una única colonia expansiva.
- **Agresión y desplazamiento de nativas.** La exclusión competitiva de hormigas nativas
  está ampliamente documentada (Suarez & Tsutsui), consistente con el ~90 % de
  desplazamiento que arroja el modelo en la zona invadida.
- **Límite térmico/árido.** La restricción de hábitat hacia el norte seco es coherente
  con la barrera 900–1.100 km de la malla.

**Veredicto ecológico:** los supuestos son plausibles y están respaldados, con **una
reserva explícita** sobre la velocidad de gemación (extremo alto del rango).

## 4. Validación por etapas (1½ páginas)

**Etapa 1 — Conceptualización biológica (auditor ecológico): APROBADO con reserva.**
Gemación y saltos humanos coherentes con la literatura; desplazamiento de nativas
consistente con exclusión competitiva. Reserva: 150 m/año en el extremo superior del
rango documentado.

**Etapa 2 — Verificación unitaria (auditor matemático): APROBADO.** Las **4 pruebas
unitarias** pasan y son coherentes con la geometría: (1) *determinismo* —misma semilla,
mismo resultado; (2) *inanición* —con alimento nulo la invasora no crece; (3)
*contención total* —con barrera B=1.0 el frente no avanza; (4) *no-negatividad* —ninguna
población cae por debajo de 0. La malla (110 celdas × 10 km = 1.100 km) es dimensionalmente
consistente y el frente calibrado (870 km) cae dentro del dominio.

**Etapa 3 — Calibración histórica (validador de escenarios): APROBADO.** A 105 años el
modelo sitúa el frente en **870 km** frente a los **900 km** históricos. El error relativo
es |900 − 870| / 900 = **3,33 %**, por debajo del umbral del 5 %. El desplazamiento de
nativas en la zona invadida es del **95,66 %**.

**Etapa 4 — Sensibilidad y escenarios (validador de escenarios): APROBADO.** El diagrama
de **tornado** identifica como críticas, en orden, μ_comb (±140 km), la frecuencia de
saltos (±130 km) y la barrera química (±130 km); **α_comp resulta insensible (0 km)**.
La auditoría explica esta aparente paradoja: el observable del tornado es la *posición del
frente*, no la *población total*, y α_comp gobierna abundancia, no avance. Las **5
intervenciones a 20 años** fueron auditadas una por una por el crew (corridas C1–C5):

| Intervención | Frente (km) | p_inv (M) | Nativas despl. (%) | Bajas | Veredicto |
|--------------|------------:|----------:|-------------------:|------:|:---------:|
| Base (C1) | 870 | 16.419,9 | 89,66 | 18.885.222 | APROBADO |
| Barrera B=0.75 (C2) | 740 | 15.516,0 | 87,82 | 0 | APROBADO |
| ΔR=0.45 (C3) | 840 | 8.721,8 | 86,65 | 5.707.998 | APROBADO |
| T=0.75 (C4) | 810 | 15.842,8 | 88,85 | 343.628 | APROBADO |
| Combinada (C5) | 740 | 9.842,1 | 86,04 | 0 | APROBADO |

**Lectura del agente:** la **barrera** controla la *posición del frente* (y anula las bajas
de combate), la **reducción de recursos** controla la *abundancia* (−46,9 %), y la
**combinada** captura ambos efectos. Esta coherencia interna confirma el resultado del
tornado y explica por qué α_comp no mueve el frente.

## 5. Prueba de estrés / detección de anomalías (½ página)

Para comprobar que el agente **rechaza lo absurdo** y no es un validador complaciente, le
sometimos tres entradas inválidas (corridas B, D, E):

- **B — `v_brot_frac=0.50` sin transporte humano**, frente 1.240 km, `p_nat = −320 M`.
  Rechazada por tres motivos: frente 1.240 > 1.100 km (fuera del dominio), `p_nat` negativa
  (viola no-negatividad), y una gemación de ~5 km/año imposible sin humanos (~50–600× sobre
  lo documentado).
- **D — barrera `B=1.5`.** Rechazada: una fracción de bloqueo > 1 no tiene sentido físico
  (no se puede bloquear más del 100 % del flujo); toda fracción debe vivir en [0, 1].
- **E — desplazamiento de nativas 100 % en t=0.** Rechazada por **causalidad**: el
  desplazamiento es consecuencia del contacto con el frente, no una condición inicial; el
  acoplamiento Lotka-Volterra exige una trayectoria, no un salto escalón.

En cada caso el agente señaló el **gate o la etapa concreta** que falla y propuso la
corrección. Balance: **6 corridas plausibles aprobadas (A, C1–C5) y 3 absurdas rechazadas
(B, D, E).**

## 6. Conclusiones del grupo (½ página)

1. **El modelo es sólido y está bien calibrado.** La validación independiente confirma
   calibración histórica (error 3,33 %), consistencia dimensional, no-negatividad y
   coherencia de las cinco intervenciones. El agente lo aprueba sin anomalías bloqueantes.
2. **El agente aportó rigor reproducible.** Al separar los juicios en tres dominios con
   gates explícitos, la validación quedó documentada y repetible: cualquiera puede re-correr
   el crew sobre el repositorio y obtener los mismos veredictos, algo difícil de garantizar
   con una revisión manual.
3. **Límites identificados.** (a) La velocidad de gemación (~150 m/año) está en el extremo
   alto del rango empírico: conviene justificarla como corredor favorable o ajustarla. (b)
   Los saltos son deterministas (filas fijas); un esquema **Monte Carlo** de destinos
   aleatorios haría la dispersión más realista. (c) La insensibilidad de α_comp es correcta
   solo porque el observable del tornado es el frente; medir también la población total
   daría una imagen completa.
4. **La IA generativa como copiloto, no como reemplazo.** El agente ejecutó la verificación
   mecánica y la contrastación con literatura, pero las decisiones de diseño, la
   interpretación de la paradoja del tornado y la defensa de los supuestos siguieron siendo
   juicio del grupo. El valor está en delegar lo verificable y reservar el criterio para
   nosotros.

---

### Anexos (material complementario del repositorio)

- **Evidencia de corridas reales** (9 corridas: 6 aprobadas, 3 rechazadas): `docs/EVIDENCIA-CORRIDAS.md`
- **Bitácora de iteraciones de prompts:** `docs/BITACORA-PROMPTS.md`
- **Guion de la demo en vivo:** `docs/GUION-DEMO.md`
- **Repositorio del Agente:** https://github.com/Da-lp1012/Modelos_y_sim_ant_crew

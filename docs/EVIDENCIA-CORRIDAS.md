# Evidencia de corridas reales del Crew Validador

Corridas reales del Crew de Validación sobre `AntInvasionABM`, ejecutadas con Kiro.
Sirven como evidencia del funcionamiento del agente (lineamiento *"demostrar el
funcionamiento del Agente en la presentación"* y *"mostrar la interacción con el LLM"*).

La investigación ecológica de respaldo se verificó con fuentes reales (ver §Fuentes).

---

## Corrida A — APROBADO (datos reales calibrados)

**Entrada:** frente 870 km vs 900 km históricos (105 años), desplazamiento de nativas
95,66 % en zona invadida, `v_brot_frac=0.015` (~150 m/año) + saltos humanos de 30 km cada
3 años, 4 pruebas unitarias aprobadas.

**(a) Diagnóstico de consistencia.** Entrada normalizada. Gates duros: frente 870 km
∈ [0,1100] ✔; desplazamiento 95,66 % ∈ [0,100] ✔; `v_brot_frac`=0.015 ∈ [0,1] ✔.
Ningún gate violado.

**(b) Validación por etapas.**
1. Conceptualización biológica → [Ecológico]: APROBADO. Gemación ~150 m/año del orden
   documentado (decenas a ~107 m/año); saltos humanos coherentes; desplazamiento 95,66 %
   consistente con exclusión competitiva observada.
2. Verificación unitaria → [Matemático]: APROBADO. Malla 110×10 km = 1.100 km;
   frente 870 < 1.100 ✔; 4 pruebas unitarias coherentes con los números.
3. Calibración histórica → [Escenarios]: APROBADO. Error = |900−870|/900 = 3,33 % < 5 %.
4. Sensibilidad y escenarios → [Escenarios]: APROBADO (con reserva sobre el observable
   del tornado para α_comp).

**(c) Alertas / anomalías.**
- Reserva menor: 150 m/año está en el extremo superior del rango empírico (~8–107 m/año).
  Defendible si se justifica como corredor costero favorable; conviene citarlo.
- Reserva menor: el rango 0 km de α_comp solo es válido si el observable del tornado es
  la posición del frente.

**(d) Veredicto: APROBADO.** Calibración 3,33 % < 5 %, parámetros plausibles, sin
violación de cotas. Reservas menores no invalidantes.

---

## Corrida B — REQUIERE AJUSTE (prueba de estrés)

**Entrada:** `v_brot_frac=0.50` (~5 km/año) SIN transporte humano, frente 1.240 km a
30 años, `p_nat = -320 M`.

**(a) Diagnóstico de consistencia.** Gates duros: frente 1.240 km ∉ [0,1100] ✘;
`p_nat` = −320 M < 0 ✘. Dos gates duros violados → rechazo.

**(b) Validación por etapas.**
1. Conceptualización biológica → [Ecológico]: REQUIERE AJUSTE. Gemación ~5 km/año sin
   transporte humano es imposible: la dispersión natural de *L. humile* es ~8–107 m/año
   (≈50–600× menor). Rango admisible ~0,01–0,15 km/año por budding puro.
2. Verificación unitaria → [Matemático]: REQUIERE AJUSTE. (i) Frente 1.240 km > 1.100 km,
   imposible por construcción (110 celdas × 10 km). (ii) `p_nat = -320 M < 0` viola la
   no-negatividad y contradice la prueba unitaria 4.
3. Calibración histórica → no evaluable (entrada ya inválida).
4. Sensibilidad y escenarios → no evaluable.

**(c) Alertas / anomalías (3, bloqueantes).**
1. [Matemático] Frente 1.240 km excede el dominio físico 1.100 km.
2. [Matemático] `p_nat = -320 M` negativa → viola no-negatividad / prueba unitaria 4.
3. [Ecológico] Gemación ~5 km/año sin humanos, ~50–600× sobre la velocidad documentada.

**(d) Veredicto: REQUIERE AJUSTE.** Correcciones: (1) frente ≤ 1.100 km; (2) imponer
`p_nat ≥ 0`; (3) bajar `v_brot_frac` a ~150 m/año o activar saltos humanos.

---

## Fuentes de la investigación ecológica

- Suarez, Holway, Case (2001). *Patterns of spread in biological invasions dominated by
  long-distance jump dispersal: Insights from Argentine ants.* PNAS.
  https://ui.adsabs.harvard.edu/abs/2001PNAS...98.1095S  — saltos de larga distancia
  asistidos por humanos como mecanismo dominante.
- Tasa de dispersión natural (~7,94 m/año en zonas sin disturbio):
  https://www.academia.edu/182319311/
- Budding denso-dependiente (~107 m/año; emigración mensual 17–26 m):
  https://scholarworks.calstate.edu/concern/theses/mp48sg05r
- Budding en islas (10–57 m/año), comparable al continente:
  https://www.usgs.gov/publications/introduced-argentine-ant-linepithema-humile-california-channel-islands-distribution
- Supercolonialidad y reducción de variación genética (San Diego a Ukiah):
  https://www.biosci.ucsd.edu/about/news/article_051500.html
- Agresión entre supercolonias / desplazamiento de nativas (Suarez & Tsutsui):
  https://scispace.com/pdf/reduced-genetic-variation-and-the-success-of-an-invasive-15mkcip8ye.pdf

> Nota de cumplimiento: contenido de las fuentes parafraseado para respetar restricciones
> de licencia. Las cifras son aproximadas y deben citarse como tales en el informe.


---

# Corridas ampliadas (Etapa 4 — auditoría escenario por escenario)

El orquestador audita cada una de las 5 intervenciones a 20 años de forma individual,
aplicando los mismos gates duros (frente ∈ [0,1100] km; poblaciones ≥ 0; % ∈ [0,100];
fracciones/tasas ∈ [0,1]; bajas/año ≥ 0) y el contraste contra el escenario Base.

Parámetros fijos del bloque: horizonte 20 años, `barrier_x_start=74`. Métricas por
corrida: frente (km) · población invasora acumulada (M) · desplazamiento de nativas (%)
· bajas de combate acumuladas.

## Corrida C1 — Escenario Base (sin intervención)

**Entrada:** frente 870 km · `p_inv`=16.419,9 M · desplazamiento 89,66 % · bajas 18.885.222.

**(a) Gates duros.** Frente 870 ∈ [0,1100] ✔ · desplazamiento 89,66 ∈ [0,100] ✔ ·
bajas 18.885.222 ≥ 0 ✔. Sin violaciones.
**(b) Etapas.** Conceptual: APROBADO (coherente con calibración histórica). Unitaria:
APROBADO (frente < 1.100). Escenarios: APROBADO, sirve de línea base de contraste.
**(d) Veredicto: APROBADO.** Referencia para medir el efecto de cada intervención.

## Corrida C2 — Barrera química B=0.75

**Entrada:** frente 740 km · `p_inv`=15.516,0 M · desplazamiento 87,82 % · bajas 0.

**(a) Gates duros.** Frente 740 ∈ [0,1100] ✔ · B=0.75 ∈ [0,1] ✔ · bajas 0 ≥ 0 ✔.
**(b) Etapas.** La barrera retrasa el frente 130 km respecto al Base (870→740) y anula
las bajas de combate (18,9 M → 0): coherente, la barrera frena antes de la frontera de
conflicto con el rival. Reducción de invasora modesta (−5,5 %).
**(c) Alertas.** Ninguna bloqueante. El efecto principal es espacial (frente), no de
abundancia total: consistente con un mecanismo que frena avance, no que mata colonias.
**(d) Veredicto: APROBADO.**

## Corrida C3 — Reducción de recursos ΔR=0.45

**Entrada:** frente 840 km · `p_inv`=8.721,8 M · desplazamiento 86,65 % · bajas 5.707.998.

**(a) Gates duros.** Frente 840 ∈ [0,1100] ✔ · ΔR=0.45 ∈ [0,1] ✔ · bajas ≥ 0 ✔.
**(b) Etapas.** Recorta la invasora casi a la mitad (16.419,9 → 8.721,8 M, −46,9 %)
con un frente apenas 30 km más corto que el Base. Coherente: limitar alimento ataca la
*abundancia* (capacidad de carga) más que el *avance* del frente.
**(c) Alertas.** Ninguna bloqueante. Útil para distinguir observable de "control": si la
métrica de éxito es población, ΔR es la palanca más fuerte; si es posición del frente,
no lo es.
**(d) Veredicto: APROBADO.**

## Corrida C4 — Umbral térmico/árido T=0.75

**Entrada:** frente 810 km · `p_inv`=15.842,8 M · desplazamiento 88,85 % · bajas 343.628.

**(a) Gates duros.** Frente 810 ∈ [0,1100] ✔ · T=0.75 ∈ [0,1] ✔ · bajas ≥ 0 ✔.
**(b) Etapas.** Efecto intermedio: frente −60 km, bajas reducidas ~98 % respecto al Base.
Coherente con el límite árido 900–1.100 km que restringe el hábitat hacia el norte.
**(c) Alertas.** Ninguna bloqueante.
**(d) Veredicto: APROBADO.**

## Corrida C5 — Combinada (B=0.60, ΔR=0.35, T=0.40)

**Entrada:** frente 740 km · `p_inv`=9.842,1 M · desplazamiento 86,04 % · bajas 0.

**(a) Gates duros.** Frente 740 ∈ [0,1100] ✔ · B,ΔR,T ∈ [0,1] ✔ · bajas 0 ≥ 0 ✔.
**(b) Etapas.** Combina los dos efectos dominantes: frena el frente como la barrera
(740 km, bajas 0) y reduce abundancia como ΔR (−40,1 %). El resultado es consistente
con la superposición de mecanismos, sin efectos fuera de rango.
**(c) Alertas.** Ninguna bloqueante. Mejor equilibrio frente/abundancia del conjunto.
**(d) Veredicto: APROBADO.**

### Síntesis del bloque de escenarios

| Corrida | Intervención | Frente (km) | p_inv (M) | Nativas despl. (%) | Bajas | Veredicto |
|--------:|--------------|------------:|----------:|-------------------:|------:|:---------:|
| C1 | Base | 870 | 16.419,9 | 89,66 | 18.885.222 | APROBADO |
| C2 | Barrera B=0.75 | 740 | 15.516,0 | 87,82 | 0 | APROBADO |
| C3 | ΔR=0.45 | 840 | 8.721,8 | 86,65 | 5.707.998 | APROBADO |
| C4 | T=0.75 | 810 | 15.842,8 | 88,85 | 343.628 | APROBADO |
| C5 | Combinada | 740 | 9.842,1 | 86,04 | 0 | APROBADO |

**Lectura del agente.** Dos palancas independientes: la **barrera** gobierna la *posición
del frente* (y las bajas de combate), la **reducción de recursos** gobierna la *abundancia*.
La **combinada** captura ambos efectos. Esto explica por qué el tornado marca μ_comb y
f_salto como críticos para el frente, mientras α_comp aparece insensible: el observable
del tornado es la posición del frente, no la población total. Coherencia interna confirmada.

---

# Pruebas de estrés adicionales (detección de anomalías)

## Corrida D — Barrera fuera de rango B=1.5

**Entrada:** `barrier_B=1.5` (fracción de bloqueo).

**(a) Gates duros.** B=1.5 ∉ [0,1] ✘. Una fracción de bloqueo > 1 no tiene sentido
físico (no se puede bloquear más del 100 % del flujo).
**(b) Etapas.** Matemático: REQUIERE AJUSTE — toda fracción/tasa del modelo debe vivir en
[0,1]; B=1.5 rompería la convención de la que dependen las pruebas unitarias.
**(c) Alertas (1, bloqueante).** [Matemático] `barrier_B=1.5` fuera de [0,1].
**(d) Veredicto: REQUIERE AJUSTE.** Corrección: acotar B a [0,1]; B=1.0 ya representa
contención total (validada en la prueba unitaria 3).

## Corrida E — Desplazamiento de nativas 100 % instantáneo

**Entrada:** desplazamiento de nativas = 100 % en t=0 (año 0), antes de cualquier avance
del frente.

**(a) Gates duros.** 100 % ∈ [0,100] numéricamente ✔, pero inconsistencia temporal:
desplazamiento total sin exposición previa al frente invasor.
**(b) Etapas.** Ecológico: REQUIERE AJUSTE — el desplazamiento es consecuencia de la
exclusión competitiva *tras* el contacto; un 100 % en t=0 implica causa sin proceso.
Matemático: el acoplamiento Lotka-Volterra exige trayectoria, no salto escalón.
**(c) Alertas (1, bloqueante).** [Ecológico+Matemático] desplazamiento 100 % en t=0 viola
la causalidad del modelo (efecto antes del mecanismo).
**(d) Veredicto: REQUIERE AJUSTE.** Corrección: el desplazamiento debe emerger de la
dinámica acoplada a lo largo del horizonte, no imponerse como condición inicial.

### Resumen de detección de anomalías

| Corrida | Qué se probó | Gate/etapa que falla | Veredicto |
|--------:|--------------|----------------------|:---------:|
| B | v_brot 0.50 sin humanos, frente 1.240 km, p_nat<0 | frente>1.100 · p_nat<0 · velocidad 50–600× | REQUIERE AJUSTE |
| D | barrera B=1.5 | fracción ∉ [0,1] | REQUIERE AJUSTE |
| E | desplazamiento 100 % en t=0 | causalidad / trayectoria LV | REQUIERE AJUSTE |

El crew aprueba las 6 corridas plausibles (A, C1–C5) y rechaza las 3 absurdas (B, D, E),
señalando en cada caso el gate o la etapa concreta que falla. Esto evidencia que el agente
no es un validador complaciente: discrimina lo físicamente admisible de lo que no lo es.

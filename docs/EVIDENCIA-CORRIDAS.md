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

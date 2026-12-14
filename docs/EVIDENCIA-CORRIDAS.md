# Evidencia de corridas del Crew Validador sobre `hormigasim`

Corridas del Crew de Validación sobre el modelo NetLogo real (`hormigasim`, tercera
entrega), ejecutadas con Kiro. Sirven como evidencia del funcionamiento del agente
(lineamiento *"demostrar el funcionamiento del Agente"* y *"mostrar la interacción con el
LLM"*). La escala del modelo es 1 patch = 12,5 km, corredor 1.400×500 km, 1 tick = 1/30 año,
estocástico con semilla fija. Fuentes ecológicas en la última sección.

---

## Corrida A — APROBADO con reservas (modelo base, 1 semilla)

**Entrada:** modelo base, semilla 42. Al año 100: extensión ≈ 901 km (observado ~900),
desplazamiento de nativas ≈ 90 %, bajas en frontera ≈ 30 M/año. Las 14 pruebas V1–V14 pasan.

**(a) Diagnóstico de consistencia.** Gates duros: extensión 901 km ∈ [0,1400] ✔;
desplazamiento 90 % ∈ [0,100] ✔; bajas 30 M/año ≥ 0 ✔; fracciones ∈ [0,1] ✔. **Reserva de
replicabilidad:** resultado presentado con una sola semilla.

**(b) Validación por etapas.**
1. Conceptualización biológica → [Ecológico]: APROBADO con reserva. Poliginia,
   unicolonialidad, mutualismo con melaza, dependencia de humedad y saltos humanos están
   bien planteados. Reserva: nativas tratadas como bloque homogéneo (O2); motor de la
   expansión no reportado en las salidas (O1).
2. Verificación unitaria → [Matemático]: APROBADO. 14 pruebas V1–V14 coherentes;
   conversión de unidades correcta (V13). El modelo **es estocástico** (V1 fija semilla,
   V2 confirma variabilidad); no es determinista (O3).
3. Validación histórica (año 100) → [Escenarios]: APROBADO con reserva. Error de extensión
   < 2 %. Reserva: sin intervalo de confianza, una sola semilla (O4).
4. Sensibilidad y escenarios → [Escenarios]: APROBADO con reserva. Coherentes (V12
   confirma que sin saltos no hay expansión). Reserva: tornado con 1 semilla por punto (O4).

**(c) Alertas / anomalías.** Ninguna bloqueante. Cuatro reservas de presentación/robustez
(R1 nativas; R2 expansión no reportada; R3 estocasticidad no evidenciada; R4 sin réplicas).

**(d) Veredicto: APROBADO con reservas.** Modelo sólido y bien calibrado; las reservas
explican la nota 3,7/5.

**(e) Mejoras propuestas.** M1 réplicas + IC; M2 descomposición del avance; M3 gremios
nativos; M4 declarar estocasticidad. Detalle en `docs/MEJORAS-NETLOGO.md`.

---

## Corrida B — REQUIERE AJUSTE (prueba de estrés: expansión sin saltos)

**Entrada:** `factor-saltos = 0` (sin transporte humano) pero el frente llega a 1.300 km en
30 años, con población nativa negativa en la costa.

**(a) Diagnóstico.** Gate duro: población nativa < 0 ✘. Incoherencia física con `factor-saltos=0`.

**(b) Validación por etapas.**
1. Ecológico: REQUIERE AJUSTE. Sin saltos humanos, *L. humile* avanza solo por budding
   (~0,154 km/año): en 30 años ~4,6 km, no 1.300. La expansión rápida exige transporte humano.
2. Matemático: REQUIERE AJUSTE. (i) Prueba V12 demuestra que sin saltos no se fundan
   colonias nuevas en 10 años. (ii) Población negativa viola la no-negatividad y la
   conservación de agentes (V3: vivas = creadas − muertas).

**(c) Alertas (2, bloqueantes).** [Ecológico+Matemático] frente 1.300 km con saltos nulos,
imposible (V12); [Matemático] población nativa negativa (viola V3).

**(d) Veredicto: REQUIERE AJUSTE.** Corrección: con `factor-saltos=0` el frente debe quedar
casi estático; imponer poblaciones ≥ 0.

---

## Corrida C — REQUIERE AJUSTE (prueba de estrés: eficacia fuera de rango)

**Entrada:** intervención con `eficacia-cebo = 1.4`.

**(a) Diagnóstico.** Gate duro: eficacia 1.4 ∉ [0,1] ✘. Una probabilidad de eliminación
> 1 no tiene sentido.

**(b) Matemático:** REQUIERE AJUSTE — toda eficacia/mortalidad/fracción vive en [0,1].
**(c) Alerta (1, bloqueante).** [Matemático] `eficacia-cebo = 1.4` fuera de [0,1].
**(d) Veredicto: REQUIERE AJUSTE.** Acotar a [0,1]; 1.0 ya es eliminación total.

---

## Corrida D — REQUIERE AJUSTE (prueba de estrés: extensión fuera del dominio)

**Entrada:** extensión reportada de 1.600 km al año 120.

**(a) Diagnóstico.** Gate duro: 1.600 km > 1.400 km (largo del corredor) ✘.
**(b) Matemático:** REQUIERE AJUSTE — imposible por construcción (112 patches × 12,5 km =
1.400 km). V13 fija la conversión de unidades.
**(c) Alerta (1, bloqueante).** [Matemático] extensión 1.600 km excede el dominio 1.400 km.
**(d) Veredicto: REQUIERE AJUSTE.** Revisar el reporter de extensión o la escala.

---

## Resumen de las corridas

| Corrida | Qué se auditó | Resultado |
|--------:|----------------|:---------:|
| A | Modelo base real (año 100, 1 semilla) | APROBADO con reservas → mejoras M1–M4 |
| B | Frente 1.300 km sin saltos + pob. negativa | REQUIERE AJUSTE (V12, V3) |
| C | Eficacia de cebo 1.4 | REQUIERE AJUSTE (fracción ∉ [0,1]) |
| D | Extensión 1.600 km | REQUIERE AJUSTE (dominio ≤ 1.400 km) |

El crew aprueba el modelo plausible (con reservas que se vuelven mejoras) y rechaza las
tres entradas absurdas (B, C, D) citando la prueba o el gate concreto que falla.

---

## Fuentes de la investigación ecológica

- Suarez, Holway, Case (2001). *Patterns of spread in biological invasions dominated by
  long-distance jump dispersal: Insights from Argentine ants.* PNAS.
  https://ui.adsabs.harvard.edu/abs/2001PNAS...98.1095S — saltos asistidos por humanos como
  mecanismo dominante de la expansión rápida.
- Tasa de dispersión natural (budding, decenas a ~107 m/año):
  https://scholarworks.calstate.edu/concern/theses/mp48sg05r
- Budding en islas (10–57 m/año), comparable al continente:
  https://www.usgs.gov/publications/introduced-argentine-ant-linepithema-humile-california-channel-islands-distribution
- Unicolonialidad y reducción de variación genética (Tsutsui):
  https://www.biosci.ucsd.edu/about/news/article_051500.html
- Agresión entre supercolonias / desplazamiento de nativas (Suarez & Tsutsui):
  https://scispace.com/pdf/reduced-genetic-variation-and-the-success-of-an-invasive-15mkcip8ye.pdf
- Mutualismo con hemípteros (melaza) — Tillberg et al. (2007), citado en el documento del proyecto.

> Nota de cumplimiento: contenido de las fuentes parafraseado para respetar restricciones
> de licencia. Las cifras son aproximadas y deben citarse como tales.

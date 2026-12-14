# Respuestas a las preguntas del profesor (guion para la sustentación)

Preparado para el **Expositor 4**. Cada pregunta trae una respuesta corta (lo que dices) y
el respaldo (por si repregunta). Habla con seguridad: todo esto está en el repositorio.

---

## P1. ¿Cómo estamos validando este modelo?

**Respuesta corta.** Con un crew de tres agentes auditores coordinados por un orquestador,
que valida el modelo **por etapas de construcción**, no de una sola vez:

1. **Conceptualización biológica** — un auditor ecológico comprueba que los supuestos
   (poliginia, unicolonialidad, mutualismo con melaza, dependencia de humedad, saltos
   humanos) y la caracterización de nativas y entorno sean plausibles frente a la literatura.
2. **Verificación unitaria** — un auditor matemático comprueba unidades (12,5 km/patch,
   ≤ 1.400 km), no-negatividad, conservación de agentes y las 14 pruebas V1–V14.
3. **Validación histórica** — se compara el año 100 contra el dato observado (~900 km,
   ~90 % desplazamiento, ~30 M bajas) y se calcula el error.
4. **Sensibilidad y escenarios** — se auditan el análisis OAT y los 9 escenarios de
   intervención, exigiendo réplicas con intervalo de confianza.

El orquestador aplica **gates duros** (cotas físicas: extensión ∈ [0,1400] km, poblaciones
≥ 0, fracciones ∈ [0,1]) y emite un veredicto en cinco bloques, el último de los cuales
son **mejoras propuestas**.

**Respaldo:** `.kiro/steering/00-orquestador-crew.md` y `docs/AUDITORIA-Y-MEJORAS.md`.

---

## P2. ¿Es necesario rehacer todo lo que hace el modelo para verificar que está bien?

**Respuesta corta.** No. Validar no es re-simular. El agente **no recalcula la simulación**;
comprueba otra cosa: que los resultados sean **coherentes, consistentes en unidades y
dentro de las cotas físicas y biológicas**, y que las pruebas de verificación del propio
modelo (V1–V14) sean sanas. Rehacer la simulación en otra herramienta solo movería el
problema de confianza a esa segunda herramienta.

**Cómo lo distinguimos (dos capas):**
- **Verificación** (¿el modelo está bien construido?): las 14 pruebas V1–V14 que corren
  **dentro** de NetLogo (determinismo, conservación de agentes, inanición, aridez, barrera,
  "sin saltos no hay expansión", conversión de unidades). Eso sí ejecuta el modelo, y lo
  hace el modelo mismo.
- **Validación** (¿los resultados tienen sentido frente al mundo real?): el crew contrasta
  las salidas con la ecología documentada y con el dato histórico, sin re-simular.

**Matiz honesto si insiste:** el agente verifica *coherencia*, no *corrección numérica
absoluta*. Si le diéramos un número mal calculado pero dentro de las cotas, lo aprobaría.
Por eso la verificación numérica fuerte vive en las pruebas V1–V14 del modelo, y el agente
se apoya en ellas. Las dos capas se complementan.

**Respaldo:** procedimiento `verificar` del modelo (`hormigasim`) y
`.kiro/steering/02-auditor-matematico.md`.

---

> **Nota sobre los dos modelos.** El proyecto tiene **dos modelos**: el **determinista**
> (Python/Colab, base del barrido masivo de 1.000 corridas) y el **estocástico** (NetLogo
> `hormigasim`). El crew valida ambos. La objeción O3 del profesor ("¿por qué determinista?")
> se responde mostrando que el proyecto **sí incorpora la perspectiva estocástica** con el
> modelo NetLogo, y que el determinista se conserva porque es lo que permite el barrido
> sistemático y reproducible de parámetros. No son rivales: se complementan.

## P3. ¿Qué soluciona este agente?

**Respuesta corta.** Soluciona el problema que nos costó la nota: el modelo era bueno pero
**no se entendía de forma integral**. El agente detectó, por su cuenta, las mismas cuatro
debilidades que usted señaló, y cada una la convirtió en una mejora concreta y verificable:

| Objeción | Qué solucionó el agente |
|---|---|
| O1 Expansión rápida no se entiende | **M2:** descompone el avance del frente y muestra con un número que la mayoría es por saltos humanos, no por budding. |
| O2 Caracterización incompleta | **M3:** propone gremios nativos con tolerancia a aridez distinta, para mostrar a quién golpea la invasión. |
| O3 ¿Por qué determinista? | **M4:** el proyecto tiene dos modelos; el NetLogo **es estocástico** (saltos exponenciales, combate probabilístico). Faltaba declararlo y reportarlo como tal. |
| O4 Replicabilidad incierta | **M1:** réplicas con media ± intervalo de confianza sobre ≥ 10 semillas. |

Lo que NO hace: no reemplaza nuestro juicio. Ejecuta la verificación y nos dice qué falta
integrar; las decisiones de modelado las tomamos nosotros.

**Respaldo:** `docs/AUDITORIA-Y-MEJORAS.md` (cadena auditoría→mejora) y
`docs/MEJORAS-NETLOGO.md` (el código de las mejoras).

---

## P4. ¿Cómo se aseguraron de la investigación profunda?

**Respuesta corta.** Con tres filtros, no con una sola pasada del LLM:

1. **El agente propone** cada afirmación biológica **con su fuente** (Suarez & Holway sobre
   saltos humanos, Tsutsui sobre unicolonialidad, Tillberg sobre el mutualismo con melaza,
   Suarez & Tsutsui sobre desplazamiento de nativas).
2. **El grupo verifica** cada cifra contra el artículo original; una afirmación sin fuente
   contrastable se marca como reserva, no como hecho.
3. **Prueba de consistencia:** repetimos la consulta en sesiones nuevas y comparamos; si el
   veredicto cambia, el prompt no era lo bastante robusto y se ajusta (bitácora de prompts).

Además, el agente **distingue lo aproximado de lo exacto**: por ejemplo, la velocidad de
budding (~0,15 km/año) se cita como orden de magnitud, no como valor fijo.

**Respaldo:** `docs/EVIDENCIA-CORRIDAS.md` (sección Fuentes, con enlaces),
`docs/BITACORA-PROMPTS.md` (iteraciones y prueba de consistencia) y el agente
`.kiro/agents/investigador-ecologico.md` (tiene acceso a búsqueda web).

---

## Si el profe pregunta algo que no sabemos

Decir la verdad y acotar: *"Esa parte es una reserva que el agente marcó y que dejamos como
trabajo futuro; no la afirmamos como resuelta."* Es mejor que inventar: el valor del trabajo
es precisamente que el agente separa lo verificado de lo pendiente.

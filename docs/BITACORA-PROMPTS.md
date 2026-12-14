# Bitácora de Ingeniería de Prompts — Crew Validador

Documenta cómo evolucionaron los prompts del Agente Validador hasta producir respuestas
consistentes y rigurosas. Cubre el lineamiento *"mostrar la interacción con el LLM, las
iteraciones y llegar a respuestas consistentes"*.

> **Nota de verificación.** Los prompts de sistema definitivos de cada rol **no son una
> reconstrucción**: están versionados en este repositorio, en `.kiro/steering/` y
> `.kiro/agents/`. Esta bitácora resume *por qué* evolucionaron hacia esa forma. Para la
> sustentación, cada integrante debe adjuntar además una **captura real** de su sesión de
> Kiro ejecutando el crew (ver `docs/GUION-DEMO.md`).

---

## Iteración 1 — Prompt inicial (ingenuo)

**Prompt usado:**
> "Valida los resultados de mi modelo de hormigas."

**Problema detectado:** respuesta genérica, sin criterios, sin veredicto. El LLM
"aprobaba" todo sin verificar cotas ni distinguir etapas de construcción del modelo.

**Aprendizaje:** hace falta darle rol, cotas numéricas explícitas y un formato de salida
fijo. Sin cotas, un LLM tiende a validar por complacencia.

---

## Iteración 2 — Añadir rol y cotas duras

**Prompt usado:**
> "Actúa como auditor de un ABM de invasión. Verifica que el frente esté entre 0 y
> 1100 km y que las poblaciones sean ≥ 0. Dame un veredicto."

**Mejora:** ya rechazaba frentes imposibles (>1.100 km) y poblaciones negativas.
**Problema restante:** no auditaba biología (aceptaba gemación de km/año sin humanos) ni
separaba las 4 etapas de construcción. El veredicto variaba entre corridas.

---

## Iteración 3 — Separar roles en un crew + formato fijo (versión final)

**Cambio:** se dividió el agente en 3 auditores con un orquestador, cada uno con sus
cotas, y se fijó el formato de salida en 4 bloques (a–d) con veredicto `APROBADO` /
`REQUIERE AJUSTE`. **Estos son los prompts de sistema reales del repositorio:**

- **Orquestador** (`.kiro/steering/00-orquestador-crew.md`): normaliza la entrada →
  aplica gates duros (frente ∈ [0,1100], poblaciones ≥ 0, % ∈ [0,100], fracciones/tasas
  ∈ [0,1], bajas/año ≥ 0) → delega a los 3 auditores → consolida (APROBADO solo si los
  tres aprueban) → emite los 4 bloques.
- **Investigador Ecológico** (`.kiro/steering/01-...`): cota dura "gemación en km/año sin
  transporte humano es biológicamente absurda"; checklist de 5 puntos (velocidad, saltos
  humanos, agresión entre supercolonias, desplazamiento de nativas, freno árido).
- **Auditor Matemático** (`.kiro/steering/02-...`): 110×10 km = 1.100 km; no-negatividad;
  fracciones en [0,1]; α_comp > 1; las 4 pruebas unitarias; detección de contradicción
  (p. ej. "la prueba 4 pasa" pero p_nat < 0).
- **Validador de Escenarios** (`.kiro/steering/03-...`): recálculo del error 3,33 %;
  monotonía (toda intervención deja frente ≤ 870 km); bajas = 0 ⇒ frontera no alcanzada;
  reserva sobre el observable del tornado para α_comp.

**Resultado:** respuestas consistentes y reproducibles; cada anomalía queda atribuida a
un auditor y citada contra su cota o ley. **Esta es la versión del repositorio.**

---

## Iteración 4 — Alinear el crew con el modelo NetLogo real + derivar mejoras

Al conectar el crew con el modelo real (`hormigasim`), se ajustaron las cotas a la escala
verdadera (12,5 km/patch, corredor 1.400 km, 14 pruebas V1–V14) y se añadió el bloque **(e)
Mejoras propuestas** al formato de salida: el agente ya no solo valida, también deriva
mejoras accionables sobre el código. Resultados en `docs/AUDITORIA-Y-MEJORAS.md`:

- Auditoría del modelo base → `APROBADO con reservas`, con cuatro reservas que coinciden con
  las objeciones del profesor (expansión, caracterización, estocasticidad, replicabilidad).
- Cada reserva se mapeó a una mejora verificable del modelo (M1 réplicas + IC, M2
  descomposición del avance, M3 gremios nativos, M4 estocasticidad declarada).

## Iteración 5 — Pruebas de estrés (validación del rechazo)

Para comprobar que el crew no aprueba por defecto, se le sometieron entradas inválidas.
Resultados en `docs/EVIDENCIA-CORRIDAS.md`:

- **B:** frente 1.300 km con `factor-saltos=0` + población nativa negativa → `REQUIERE
  AJUSTE` (prueba V12 y conservación V3).
- **C:** `eficacia-cebo=1.4` (fracción > 1) → `REQUIERE AJUSTE`.
- **D:** extensión 1.600 km > 1.400 km (dominio) → `REQUIERE AJUSTE`.

Confirma que el agente rechaza con justificación numérica/ecológica, no solo nombra el
error.

---

## Resumen de la evolución

| Iteración | Qué faltaba | Qué se añadió | Evidencia en repo |
|-----------|-------------|---------------|-------------------|
| 1 | Todo | — | — |
| 2 | Biología, etapas, consistencia | Rol + cotas numéricas duras | — |
| 3 | Consistencia entre corridas | Crew de 3 roles + formato fijo | `.kiro/steering/`, `.kiro/agents/` |
| 4 | Conexión con modelo real + mejoras | Cotas reales (12,5 km, V1–V14) + bloque (e) mejoras | `docs/AUDITORIA-Y-MEJORAS.md` |
| 5 | Evidencia de rechazo | 3 pruebas de estrés documentadas | `docs/EVIDENCIA-CORRIDAS.md` |

> **Pendiente del grupo:** adjuntar capturas reales de las sesiones de Kiro (una por
> integrante) donde se vea el chat ejecutando `#00-orquestador-crew`. Eso cierra el
> lineamiento "mostrar la interacción con el LLM" con evidencia de primera mano.

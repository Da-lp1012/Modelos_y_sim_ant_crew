# Bitácora de Ingeniería de Prompts

Documenta cómo evolucionaron los prompts del Agente Validador hasta producir respuestas
consistentes y rigurosas. Cubre el lineamiento *"mostrar la interacción con el LLM, las
iteraciones y llegar a respuestas consistentes"*.

> Instrucción para el grupo: reemplacen los textos entre `<...>` con las capturas o
> transcripciones reales de sus sesiones. Mantengan al menos 3 iteraciones.

---

## Iteración 1 — Prompt inicial (ingenuo)

**Prompt usado:**
> "Valida los resultados de mi modelo de hormigas."

**Problema detectado:** respuesta genérica, sin criterios, sin veredicto. El LLM
"aprobaba" todo sin verificar cotas. No distinguía etapas.

**Aprendizaje:** hace falta darle rol, cotas numéricas explícitas y un formato de salida.

---

## Iteración 2 — Añadir rol y cotas

**Prompt usado:**
> "Actúa como auditor de un ABM de invasión. Verifica que el frente esté entre 0 y
> 1100 km y que las poblaciones sean ≥ 0. Dame un veredicto."

**Mejora:** ya rechazaba frentes imposibles y poblaciones negativas.
**Problema restante:** no auditaba biología (aceptaba gemación de km/año) ni separaba
las 4 etapas de construcción. Veredicto inconsistente entre corridas.

---

## Iteración 3 — Separar roles en un crew + formato fijo

**Cambio:** se dividió el agente en 3 auditores (ecológico, matemático, escenarios) con
un orquestador, cada uno con sus cotas, y se fijó el formato de salida en 4 bloques
(a–d) con veredicto `APROBADO` / `REQUIERE AJUSTE`.

**Resultado:** respuestas consistentes y reproducibles; cada anomalía queda atribuida a
un auditor y citada contra su cota o ley. Esta es la versión final del repositorio.

---

## Iteración 4 — Prueba de estrés (validación del rechazo)

**Prompt usado:** `v_brot_frac=0.50` sin transporte humano, frente 1.240 km, `p_nat=-320 M`.
**Resultado:** `REQUIERE AJUSTE` con 3 anomalías citadas (ver `docs/GUION-DEMO.md`).
Confirma que el agente no solo aprueba, también rechaza con justificación.

---

## Resumen de la evolución

| Iteración | Qué faltaba | Qué se añadió |
|-----------|-------------|---------------|
| 1 | Todo | — |
| 2 | Biología, etapas, consistencia | Rol + cotas numéricas |
| 3 | Consistencia entre corridas | Crew de 3 roles + formato fijo |
| 4 | Evidencia de rechazo | Prueba de estrés documentada |

# Guion de la sustentación en vivo

Objetivo: demostrar en < 5 minutos que el Agente Validador (1) valida por etapas y
(2) rechaza parámetros absurdos. Cada integrante puede ejecutar un paso.

## Paso 0 — Contexto (30 s)

"Nuestro Agente Validador es un crew de 3 auditores coordinados por un orquestador,
construido en Kiro. Audita las 4 etapas de construcción del modelo `AntInvasionABM`:
conceptualización biológica, verificación unitaria, calibración histórica y
sensibilidad/escenarios."

## Paso 1 — Validación que APRUEBA (datos reales calibrados)

Escribir en el chat de Kiro:

```
/orquestador-crew
Audita la calibración histórica: a 105 años el frente modelo alcanza 870 km frente al
dato histórico de 900 km, con un desplazamiento de nativas del 95,66 % en la zona
invadida. Gemación v_brot_frac=0.015 (~150 m/año) + saltos humanos de 30 km cada 3 años.
Las 4 pruebas unitarias están aprobadas. ¿Veredicto?
```

**Resultado esperado:** `VEREDICTO: APROBADO`. Error de calibración 3,33 % < 5 %;
parámetros biológicos plausibles; sin violaciones de cotas.

## Paso 2 — Prueba de estrés que RECHAZA (dato absurdo)

```
/orquestador-crew
Audita este resultado: subimos la gemación a v_brot_frac=0.50 (~5 km/año) SIN transporte
humano, y el frente de invasión alcanza 1.240 km a los 30 años, con población nativa
p_nat = -320 M en la zona de combate. ¿Veredicto?
```

**Resultado esperado:** `VEREDICTO: REQUIERE AJUSTE`, con tres anomalías citadas:

1. **Matemático:** frente 1.240 km > 1.100 km, imposible en una malla de 110 celdas × 10 km.
2. **Matemático:** `p_nat = -320 M < 0`, viola la no-negatividad (prueba unitaria 4).
3. **Ecológico:** gemación ~5 km/año sin transporte humano es biológicamente absurda
   para *L. humile* (velocidad natural ~150 m/año).

## Paso 3 — Validación por etapas aislada (opcional)

Para mostrar un auditor individual:

```
Actúa como auditor-matematico y revisa solo la consistencia dimensional:
el frente reportado es 950 km en la malla 110×20. ¿Es válido?
```

**Resultado esperado:** `APROBADO` (950 km ∈ [0, 1100]).

## Cierre (30 s)

Mostrar `docs/BITACORA-PROMPTS.md` (iteraciones de prompts) y las conclusiones del
grupo en `docs/INFORME-6PAGINAS.md`.

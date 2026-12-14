# Guía de presentación — "El Crew de Agentes mejoró el modelo"

Objetivo de la sustentación: demostrar que el **Crew de Validación** (agente de IA
multi-rol en Kiro) auditó el modelo NetLogo, detectó las mismas debilidades que marcó el
profesor y **guió mejoras concretas que subieron la calidad del modelo**. Duración objetivo
8–10 min. Cada integrante puede tomar un bloque.

> Hilo narrativo (dilo en voz alta al abrir): *"Recibimos 3,7 con cuatro observaciones.
> En vez de corregir a ciegas, construimos un crew de agentes validadores que auditó el
> modelo, encontró esas mismas cuatro debilidades por su cuenta, y cada hallazgo se
> convirtió en una mejora verificable del modelo."*

---

## Bloque 0 — El problema y la nota de partida (1 min)

- Mostrar el modelo `hormigasim` abierto en NetLogo.
- Leer las 4 objeciones del profesor (O1 expansión, O2 caracterización, O3 estocástico,
  O4 replicabilidad). Dejarlas visibles: son el criterio de éxito de la demo.

## Bloque 1 — El Agente Validador en acción (3 min) ⬅ lo más importante

Abrir una sesión de Kiro sobre el repositorio y ejecutar el crew en vivo.

**Paso 1.1 — Auditoría del modelo real (que APRUEBA con reservas):**

```
/orquestador-crew
Audita el modelo hormigasim con sus parámetros base, corrida de una sola semilla (42):
al año 100 la extensión es ~901 km (observado ~900), desplazamiento de nativas ~90 %,
bajas en frontera ~30 M/año. Escala 12,5 km/patch, corredor 1.400x500 km. Las 14 pruebas
V1-V14 pasan. ¿Veredicto y qué mejorarías?
```

**Resultado esperado:** `APROBADO con reservas`, con las 4 reservas (nativas poco
caracterizadas, expansión no explicada en las salidas, carácter estocástico no evidenciado,
falta de réplicas) y el bloque (e) MEJORAS. Señalar en voz alta: *"el agente encontró solo
las mismas cuatro cosas que el profe"*.

**Paso 1.2 — Prueba de estrés (que RECHAZA lo absurdo):**

```
/orquestador-crew
Audita este resultado: subimos los saltos a cero (sin transporte humano) pero el frente
igual llega a 1.300 km en 30 años, con población nativa negativa en la costa. ¿Veredicto?
```

**Resultado esperado:** `REQUIERE AJUSTE`. (i) sin saltos la expansión no puede llegar tan
lejos (prueba V12: el budding de 0,154 km/año no funda colonias nuevas en 10 años); (ii)
población negativa viola no-negatividad y la conservación V3. Mostrar que el agente **no
aprueba por complacencia**.

## Bloque 2 — Las mejoras que guió el crew (3 min)

Abrir `docs/MEJORAS-NETLOGO.md` y mostrar, pegadas ya en el modelo, las mejoras. Correr en
vivo en el Command Center de NetLogo:

**M2 — expansión explicada (responde a O1):**
```
descomponer-avance
```
Mostrar que la mayor parte del avance del frente es por **saltos humanos**, no por budding.
*"Ahora el modelo responde en números por qué la expansión es tan rápida."*

**M1 — replicabilidad (responde a O3 y O4):**
```
reporte-replicas "base" 101 10
```
Mostrar la extensión al año 100 como **media ± IC sobre 10 semillas**. *"No es un modelo
determinista: es estocástico, y aquí está la banda de confianza que prueba que los
resultados son replicables."*

**M4 — estocasticidad declarada:** mostrar la cabecera corregida y la nota al final de
`reporte-validacion`.

> Si no diera tiempo a pegar las mejoras en NetLogo antes de la sustentación, mostrar los
> bloques de `docs/MEJORAS-NETLOGO.md` y explicar el resultado esperado documentado allí.

## Bloque 3 — Antes / después y cierre (2 min)

- Mostrar la tabla antes/después de `docs/AUDITORIA-Y-MEJORAS.md` §3.
- Cerrar con la bitácora de prompts (`docs/BITACORA-PROMPTS.md`) y las conclusiones.
- Frase de cierre: *"El agente no reemplazó nuestro juicio: ejecutó la verificación y nos
  mostró qué faltaba integrar. Las decisiones de modelado siguieron siendo nuestras."*

---

## Prompts de respaldo (por si piden ver un auditor individual)

```
Actúa como auditor-matematico y revisa solo: ¿es determinista o estocástico un modelo que
usa random-exponential para las distancias de salto y resuelve el combate con
fuerza/(fuerza+fuerza)? ¿Qué implica para la replicabilidad?
```
**Esperado:** estocástico; reproducible bajo semilla fija; exige réplicas con IC.

```
Actúa como investigador-ecologico y revisa: ¿las especies nativas del modelo están
caracterizadas de forma completa o como un bloque homogéneo? ¿Qué faltaría?
```
**Esperado:** bloque homogéneo; faltan gremios con tolerancia a aridez distinta (mejora M3).

---

## Checklist técnico antes de presentar

- [ ] Abrir una sesión de Kiro sobre el repo y confirmar que `/orquestador-crew` responde.
- [ ] Verificar que invocar `auditor-matematico` / `investigador-ecologico` por nombre
      funciona; si no, usar solo `/orquestador-crew`.
- [ ] Pegar M1, M2, M4 en `hormigasim` y correr `verificar` (14/14 pasan) y
      `verificar-mejoras`.
- [ ] Tener listo `reporte-replicas "base" 101 10` (tarda ~1–2 min; correrlo antes).
- [ ] Exportar la figura de bandas de confianza del experimento BehaviorSpace.

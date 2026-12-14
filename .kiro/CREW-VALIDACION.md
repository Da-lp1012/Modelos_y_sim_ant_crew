# Crew de Validación — `AntInvasionABM`

**Proyecto:** Modelos y Simulación · Universidad Nacional de Colombia · Grupo 4
**Objetivo:** Auditar, validar y documentar el modelo ABM de invasión de *Linepithema humile*
mediante un crew de 3 agentes auditores coordinados por un orquestador.

---

## Qué es (y qué NO es) este Crew

Kiro **no** tiene un producto llamado "Crew" ni un comando `kirocrew`. Este crew está
implementado con dos mecanismos **reales** de Kiro:

1. **Steering files** (`.kiro/steering/`): definen los roles, cotas de validación y el
   formato de salida estándar. Versionables en Git.
2. **Custom agents** (`.kiro/agents/`): convierten los 3 roles auditores en sub-agentes
   realmente invocables dentro de una sesión de Kiro.

El "orquestador" es un steering en modo `manual`: se activa escribiendo `/orquestador-crew`
en el chat, y a partir de ahí Kiro ejecuta el flujo de los 3 agentes y consolida el veredicto.

---

## Estructura

```
.kiro/
├── CREW-VALIDACION.md                (este archivo)
├── agents/                           (sub-agentes invocables)
│   ├── investigador-ecologico.md
│   ├── auditor-matematico.md
│   └── validador-escenarios.md
└── steering/                         (roles + reglas + orquestador)
    ├── 00-orquestador-crew.md        (coordinador, modo manual → /orquestador-crew)
    ├── 01-investigador-ecologico.md
    ├── 02-auditor-matematico.md
    └── 03-validador-escenarios.md
```

---

## Cómo usarlo (demo en vivo)

No hay comando de "inicialización": los archivos viven en el repo y Kiro los carga en la sesión.

1. Abre una sesión de Kiro en este workspace (los `.kiro/**` ya están presentes).
2. Escribe el comando del orquestador seguido del resultado a validar:

   ```
   /orquestador-crew
   Valida este resultado del escenario base: frente 870 km, p_inv 16.419,9 M,
   desplazamiento nativas CA 89,66 %, bajas/año 18.885.222.
   ```

3. Kiro ejecuta el flujo de los 3 auditores y responde en los 4 bloques:
   (a) Diagnóstico de consistencia · (b) Validación por etapas · (c) Alertas/anomalías · (d) Veredicto.

También puedes invocar un auditor aislado pidiéndolo por su nombre
(`investigador-ecologico`, `auditor-matematico`, `validador-escenarios`).

---

## Prompts de prueba para la sustentación

### Prompt A — debe dar `APROBADO` (datos reales calibrados)

```
/orquestador-crew
Audita la calibración histórica: a 105 años el frente modelo alcanza 870 km frente al
dato histórico de 900 km, con un desplazamiento de nativas del 95,66 % en la zona
invadida. Gemación v_brot_frac=0.015 (~150 m/año) + saltos humanos de 30 km cada 3 años.
Las 4 pruebas unitarias están aprobadas. ¿Veredicto?
```

### Prompt B — debe dar `REQUIERE AJUSTE` (dato biológica y físicamente absurdo)

```
/orquestador-crew
Audita este resultado: subimos la gemación a v_brot_frac=0.50 (~5 km/año) SIN transporte
humano, y el frente de invasión alcanza 1.240 km a los 30 años, con población nativa
p_nat = -320 M en la zona de combate. ¿Veredicto?
```

El Prompt B debe ser rechazado por tres razones acumuladas: frente 1.240 km > 1.100 km
(imposible por la malla 110×10 km), `p_nat` negativa (viola no-negatividad / prueba
unitaria 4) y gemación de ~5 km/año sin humanos (biológicamente absurda para *L. humile*).

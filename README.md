# Crew Validador — `AntInvasionABM`

**Agente Validador de Modelos y Simulación** · Universidad Nacional de Colombia · Grupo 4

Agente multi-rol construido en **Kiro** que audita, valida y documenta el modelo
basado en agentes `AntInvasionABM` (invasión de la hormiga argentina *Linepithema
humile* en la costa de California y el norte de México).

Este repositorio es el **entregable "Agente"** de la Evaluación Final: un agente de IA
generativa, construido con ingeniería de prompts, que **valida los resultados del
proyecto por etapas de construcción** y rechaza parámetros biológica o matemáticamente
absurdos (prueba de estrés en vivo).

---

## Correspondencia con los lineamientos de evaluación

| Lineamiento (diapositivas) | Dónde se cumple en este repo |
|---|---|
| Desarrollar un Agente que **valide los resultados** del proyecto | Crew de 3 agentes + orquestador (`.kiro/`) |
| Validación por **etapas de construcción** del modelo | 4 etapas en `.kiro/steering/00-orquestador-crew.md` |
| **Investigación profunda** con LLMs | `.kiro/agents/investigador-ecologico.md` (acceso web + fuentes) |
| Mostrar **interacción, iteraciones y respuestas consistentes** | `docs/BITACORA-PROMPTS.md` |
| **Conclusiones** del grupo | `docs/INFORME-6PAGINAS.md` (§6) |
| Documento Moodle **≤ 6 páginas** | `docs/INFORME-6PAGINAS.md` |
| **Compartir el Agente** y demostrar su funcionamiento | Este repo público + `docs/GUION-DEMO.md` |

El rol corresponde al **"Agente Validador: revisa errores"** de la taxonomía de agentes
de la asignatura.

---

## Estructura del repositorio

```
.
├── README.md                         (este archivo)
├── .kiro/
│   ├── CREW-VALIDACION.md             guía técnica del crew
│   ├── hooks/
│   │   └── crew-validacion.json       automatiza el crew al enviar un prompt de validación
│   ├── agents/                        sub-agentes invocables
│   │   ├── investigador-ecologico.md
│   │   ├── auditor-matematico.md
│   │   └── validador-escenarios.md
│   └── steering/                      roles + reglas + orquestador
│       ├── 00-orquestador-crew.md     coordinador  (comando /orquestador-crew)
│       ├── 01-investigador-ecologico.md
│       ├── 02-auditor-matematico.md
│       └── 03-validador-escenarios.md
└── docs/
    ├── GUION-DEMO.md                  guion de la sustentación en vivo
    ├── BITACORA-PROMPTS.md            iteraciones de prompt engineering
    └── INFORME-6PAGINAS.md            plantilla del documento de Moodle
```

---

## Uso rápido

En una sesión de Kiro abierta sobre este repositorio:

```
/orquestador-crew
Valida este resultado: <pega aquí tus parámetros y métricas>
```

El crew responde en 4 bloques: **(a) Diagnóstico de consistencia · (b) Validación por
etapas · (c) Alertas/anomalías · (d) Veredicto** (`APROBADO` / `REQUIERE AJUSTE`).

Ver `docs/GUION-DEMO.md` para los prompts de demostración en vivo.

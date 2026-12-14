# Crew Validador — `AntInvasionABM` (NetLogo)

**Agente Validador de Modelos y Simulación** · Universidad Nacional de Colombia · Grupo 4

Agente multi-rol construido en **Kiro** que audita el modelo NetLogo `hormigasim`
(invasión de *Linepithema humile*) y **guía mejoras concretas** sobre él. El crew detectó
de forma independiente las mismas debilidades que marcó la retroalimentación del profesor
(nota 3,7/5) y cada hallazgo se convirtió en una mejora verificable del modelo.

**Narrativa del entregable:** *el crew de agentes mejoró el modelo.* Ver la cadena completa
auditoría → mejora en `docs/AUDITORIA-Y-MEJORAS.md`.

---

## El modelo auditado

`hormigasim` (NetLogo 7.0.4, tercera entrega): ABM espacialmente explícito.
- **Escala:** 1 patch = 12,5 km · corredor 1.400 × 500 km · 1 tick = 1/30 año.
- **Estocástico con semilla fija:** saltos exponenciales, combate probabilístico;
  reproducible con `random-seed`, variabilidad medida con réplicas.
- **14 pruebas de verificación** (V1–V14) y validación histórica al año 100
  (~900 km, ~90 % desplazamiento, ~30 M bajas/año).

---

## Correspondencia con los lineamientos de evaluación

| Lineamiento (diapositivas) | Dónde se cumple |
|---|---|
| Agente que **valida los resultados** del proyecto | Crew de 3 agentes + orquestador (`.kiro/`) |
| Validación por **etapas de construcción** | 4 etapas en `.kiro/steering/00-orquestador-crew.md` |
| **Investigación profunda** con LLMs | `.kiro/agents/investigador-ecologico.md` + fuentes |
| Mostrar **interacción, iteraciones, respuestas consistentes** | `docs/BITACORA-PROMPTS.md` |
| **Conclusiones** del grupo | `docs/INFORME-6PAGINAS.md` (§6) |
| Documento Moodle **≤ 6 páginas** | `docs/INFORME-6PAGINAS.md` |
| **Compartir el Agente** y demostrar su funcionamiento | Este repo + `docs/GUION-DEMO.md` |
| **Responder la retroalimentación** (3,7/5) | `docs/AUDITORIA-Y-MEJORAS.md` + `docs/MEJORAS-NETLOGO.md` |

---

## Estructura del repositorio

```
.
├── README.md
├── hormigasim                         modelo NetLogo auditado
├── reportemodelos.markdown            barrido masivo de parámetros (Colab)
├── Simulacion_Hormiga_Argentina_Colab.ipynb
├── .kiro/
│   ├── CREW-VALIDACION.md             guía técnica del crew
│   ├── hooks/crew-validacion.json     activa el crew en prompts de validación
│   ├── agents/                        sub-agentes invocables
│   │   ├── investigador-ecologico.md
│   │   ├── auditor-matematico.md
│   │   └── validador-escenarios.md
│   └── steering/                      roles + reglas + orquestador
│       ├── 00-orquestador-crew.md     coordinador  (#00-orquestador-crew)
│       ├── 01-investigador-ecologico.md
│       ├── 02-auditor-matematico.md
│       └── 03-validador-escenarios.md
└── docs/
    ├── INFORME-6PAGINAS.md            documento de Moodle (informe fusionado)
    ├── AUDITORIA-Y-MEJORAS.md         auditoría del crew → mapa de mejoras M1–M4
    ├── MEJORAS-NETLOGO.md             código NetLogo de las mejoras (listo para pegar)
    ├── EVIDENCIA-CORRIDAS.md          corridas del crew (aprobadas y rechazadas)
    ├── GUION-DEMO.md                  guía de la sustentación en vivo
    └── BITACORA-PROMPTS.md            iteraciones de prompt engineering
```

---

## Uso rápido

En una sesión de Kiro abierta sobre este repositorio:

```
#00-orquestador-crew
Audita el modelo hormigasim (base, semilla 42): extensión al año 100 ~901 km,
desplazamiento ~90 %, bajas ~30 M/año, 14 pruebas V1-V14 pasan. ¿Veredicto y mejoras?
```

El crew responde en 5 bloques: **(a) Diagnóstico · (b) Validación por etapas · (c)
Alertas · (d) Veredicto · (e) Mejoras propuestas**. Ver `docs/GUION-DEMO.md` para la demo.

> El `#` referencia un steering manual por **nombre de archivo** (`#00-orquestador-crew`),
> no con `/`. En **Kiro Web** los custom agents de `.kiro/agents/` se usan como sub-agentes
> (no como agente principal de la sesión): carga el orquestador con `#` y deja que delegue.

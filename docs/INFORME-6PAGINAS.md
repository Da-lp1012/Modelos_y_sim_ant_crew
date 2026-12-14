# Validación por Agente de IA del modelo `AntInvasionABM`

**Asignatura:** Modelos y Simulación · Universidad Nacional de Colombia
**Grupo 4** · Integrantes: `<nombres>`
**Fecha:** `<fecha>` · **Enlace al Agente:** `<URL del repositorio GitHub>`

> Plantilla del documento de Moodle. **Máximo 6 páginas.** Rellenen los `<...>` y
> recorten para no exceder el límite. Cada sección mapea un lineamiento de evaluación.

---

## 1. Problema y modelo (½ página)

Resumen del ABM `AntInvasionABM`: malla 110×20 (10×10 km/celda = 1.100×200 km),
poblaciones acopladas `p_inv` / `p_riv` / `p_nat`, dinámica Lotka-Volterra con
α_comp = 1.45, dispersión dual (gemación ~150 m/año + saltos humanos de 30 km cada 3
años) y combate en frontera (μ_comb = 0.36). `<ampliar brevemente>`

## 2. El Agente Validador (1 página)

Arquitectura del crew: orquestador + 3 auditores (ecológico, matemático, escenarios).
Qué valida cada uno y el formato de salida en 4 bloques. Incluir el diagrama de flujo.
`<insertar captura de la estructura .kiro/ y una corrida real>`

## 3. Investigación profunda (1 página)

Ecología real de *L. humile* que respalda los parámetros: dispersión asistida por
humanos, supercolonialidad y agresión entre supercolonias rivales, desplazamiento de
nativas, límites térmico/árido. `<citar fuentes: Suarez, Holway, Tsutsui y afines>`

## 4. Validación por etapas (1½ páginas)

- **Etapa 1 — Conceptualización biológica:** veredicto del auditor ecológico.
- **Etapa 2 — Verificación unitaria:** 4 pruebas unitarias y veredicto matemático.
- **Etapa 3 — Calibración histórica:** 870 km vs 900 km, error 3,33 %; veredicto.
- **Etapa 4 — Sensibilidad y escenarios:** tornado + tabla de 5 intervenciones; veredicto.

`<pegar las respuestas reales del agente para cada etapa>`

## 5. Prueba de estrés / detección de anomalías (½ página)

Caso rechazado (`v_brot_frac=0.50` sin humanos, frente 1.240 km, `p_nat` negativa) y las
3 anomalías que el agente citó. Demuestra que el agente rechaza lo absurdo.

## 6. Conclusiones del grupo (½ página)

`<2–4 conclusiones propias del grupo: qué aportó el agente a la validación, límites del
modelo (p. ej. saltos deterministas mejorables con Monte Carlo), y aprendizajes sobre
IA generativa como copiloto de validación — no como reemplazo del juicio del grupo.>`

---

### Anexos (no cuentan dentro de las 6 páginas si el profe lo permite)

- Bitácora de iteraciones de prompts: `docs/BITACORA-PROMPTS.md`
- Guion de la demo: `docs/GUION-DEMO.md`
- Repositorio del agente: `<URL GitHub>`

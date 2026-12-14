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
   Audita el modelo hormigasim (base, semilla 42): al año 100 la extensión es ~901 km
   (observado ~900), desplazamiento de nativas ~90 %, bajas en frontera ~30 M/año.
   Escala 12,5 km/patch, corredor 1.400x500 km. Las 14 pruebas V1-V14 pasan. ¿Veredicto
   y qué mejorarías?
   ```

3. Kiro ejecuta el flujo de los 3 auditores y responde en los 5 bloques:
   (a) Diagnóstico · (b) Validación por etapas · (c) Alertas · (d) Veredicto · (e) Mejoras propuestas.

También puedes invocar un auditor aislado pidiéndolo por su nombre
(`investigador-ecologico`, `auditor-matematico`, `validador-escenarios`).

El modelo auditado es `hormigasim` (NetLogo 7.0.4): 1 patch = 12,5 km, corredor 1.400×500 km,
1 tick = 1/30 año, estocástico con semilla fija. La correspondencia completa entre cada
reserva del crew y la retroalimentación del profesor está en `docs/AUDITORIA-Y-MEJORAS.md`.

---

## Prompts de prueba para la sustentación

### Prompt A — debe dar `APROBADO con reservas` (modelo real)

```
/orquestador-crew
Audita el modelo hormigasim con parámetros base, corrida de una sola semilla (42):
al año 100 la extensión es ~901 km (observado ~900), desplazamiento de nativas ~90 %,
bajas en frontera ~30 M/año. Escala 12,5 km/patch. Las 14 pruebas V1-V14 pasan.
¿Veredicto y qué mejorarías?
```

Esperado: `APROBADO con reservas` + cuatro reservas (nativas poco caracterizadas, expansión
no reportada, carácter estocástico no evidenciado, falta de réplicas) + bloque (e) con las
mejoras M1–M4. Esas reservas coinciden con las objeciones O1–O4 del profesor.

### Prompt B — debe dar `REQUIERE AJUSTE` (dato físicamente absurdo)

```
/orquestador-crew
Audita este resultado: ponemos los saltos humanos en cero (factor-saltos 0) pero el
frente igual llega a 1.300 km en 30 años, con población nativa negativa en la costa.
¿Veredicto?
```

Rechazo por: (i) sin saltos la expansión no puede llegar tan lejos (prueba V12: el budding
de 0,154 km/año no funda colonias nuevas en 10 años); (ii) población negativa viola la
no-negatividad y la conservación de agentes (prueba V3).

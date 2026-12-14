# Guion de la demostración en vivo del Crew (Expositor 4)

Guion corto y a prueba de fallos para mostrar el Crew Validador funcionando y para
responder la pregunta clave del profesor. Duración objetivo: 3–4 minutos.

---

## Antes de empezar (preparación, hazlo ANTES de la sustentación)

1. Abre **Kiro Web** → *Select repository* → `Da-lp1012/Modelos_y_sim_ant_crew`, branch `main`.
2. Ensaya el prompt de abajo y confirma que responde en los 5 bloques.
3. **Red de seguridad:** toma una **captura de pantalla** de esa corrida que funcionó. Si
   la conexión falla en vivo, muestras la captura y sigues sin perder tiempo.
4. Ten este archivo abierto en otra pestaña para leer la respuesta a la pregunta del profe.

---

## Paso 1 — Qué decir al abrir (20 s)

> "Les muestro el Crew Validador funcionando. Es un agente de IA en Kiro, construido con
> ingeniería de prompts, que audita nuestro modelo por etapas. No calcula la simulación:
> la valida. Ahora verán por qué esa distinción es deliberada."

## Paso 2 — Corrida que APRUEBA con reservas (60 s)

Pega en el chat de Kiro:

```
#00-orquestador-crew
Audita el modelo hormigasim (base, semilla 42): al año 100 la extensión es ~901 km
(observado ~900), desplazamiento de nativas ~90 %, bajas en frontera ~30 M/año.
Escala 12,5 km/patch. Las 14 pruebas V1–V14 pasan. Responde en los 5 bloques (a–e).
¿Veredicto y qué mejorarías?
```

> Si el `#` no autocompleta, usa la forma explícita:
> *"Lee y sigue .kiro/steering/00-orquestador-crew.md como ORQUESTADOR del Crew,
> delegando en los auditores de .kiro/agents/, y audita: …"* (mismo dato).

**Mientras responde, señala en voz alta:** "Fíjense que da `APROBADO con reservas` y las
reservas son las mismas cuatro observaciones del profesor, y propone las mejoras M1–M4."

## Paso 3 — Corrida que RECHAZA (prueba de estrés) (40 s)

```
#00-orquestador-crew
Audita este resultado: ponemos los saltos humanos en cero (factor-saltos 0) pero el
frente igual llega a 1.300 km en 30 años, con población nativa negativa en la costa.
¿Veredicto?
```

**Di:** "Le damos un dato absurdo y lo rechaza citando la prueba V12 (sin saltos no hay
expansión) y la no-negatividad. No aprueba por complacencia."

## Paso 4 — Cierre (20 s)

> "El agente separó lo verificable de lo que faltaba integrar, y eso guió la mejora del
> modelo. El juicio de modelado siguió siendo nuestro."

---

# Respuesta a la pregunta del profesor

**Pregunta:** *"¿Por qué no usar el agente para calcular directamente los resultados? ¿El
agente no era capaz de hacer el cálculo? ¿Por qué lo definieron como agente validador?"*

## Respuesta corta (lo que dices en voz alta)

> "Porque calcular y validar son dos tareas distintas, y un LLM es confiable en una pero no
> en la otra. **No definimos un agente calculador porque un LLM no ejecuta una simulación de
> forma confiable ni reproducible.** Un modelo basado en agentes como el nuestro corre miles
> de interacciones estocásticas paso a paso; eso lo hace bien un motor determinista como
> NetLogo o Python, no un modelo de lenguaje, que *estimaría* números sin ejecutar el
> proceso. Si le pidiéramos al agente que calcule el frente de invasión, nos daría una cifra
> plausible pero inventada, imposible de reproducir. Por eso lo definimos como **validador**:
> esa es la tarea donde la IA sí aporta valor real: contrastar nuestros resultados contra la
> ecología documentada y contra cotas físicas y matemáticas."

## Respaldo (si repregunta)

**1. El LLM no calcula, estima.** Un LLM predice texto; no corre bucles ni mantiene estado
numérico exacto a lo largo de 3.600 ticks. Pedirle el resultado de la simulación es pedirle
que adivine la salida de un programa sin ejecutarlo. La cifra saldría distinta cada vez y sin
trazabilidad: justo lo contrario de la **replicabilidad** que exige el curso.

**2. Separación de responsabilidades (diseño intencional):**
- **Motor de cálculo** (NetLogo / Python): ejecuta la simulación, de forma reproducible.
- **Agente validador** (IA): juzga si esos resultados son coherentes y plausibles, con
  fuentes. No recalcula; audita.
- **Grupo**: decide y verifica las fuentes que cita la IA.

**3. Si el agente calculara, se perdería la validación independiente.** Un validador debe
ser *independiente* de lo que valida. Si el mismo agente generara el número y lo aprobara,
no habría control: sería juez y parte. Al separar cálculo (modelo) de juicio (agente), el
agente puede detectar errores del modelo; un calculador no podría detectar los suyos propios.

**4. Lo confirma nuestra arquitectura de dos capas:**
- La **verificación numérica fuerte** vive DENTRO del modelo: las 14 pruebas V1–V14 que
  corre NetLogo (determinismo, conservación de agentes, no-negatividad, etc.).
- El **agente** se apoya en esas pruebas y añade la capa de sentido ecológico y de cotas.

## Matiz honesto (si el profe presiona)

> "El agente verifica *coherencia*, no *corrección numérica absoluta*: si le diéramos un
> número mal calculado pero dentro de las cotas, lo aprobaría. Por eso el cálculo fuerte está
> en el modelo (pruebas V1–V14) y el agente lo complementa. Son dos capas, no una sola."

## Frase de bolsillo (para cerrar la pregunta)

> "El agente no calcula porque un LLM no es un motor de simulación; lo definimos validador
> porque validar es precisamente donde la IA es fiable y aporta: contrasta, cita y detecta
> incoherencias, sin inventar los números."


---

# Respuesta a la pregunta del profesor: ¿Cómo validar al agente validador?

**Pregunta:** *"¿Cómo validan el agente validador?"* (el problema de "¿quién vigila al
vigilante?": si el agente valida el modelo, ¿qué nos asegura que el agente está bien?)

## Respuesta corta (lo que dices en voz alta)

> "Lo validamos igual que se valida cualquier instrumento de medición: **dándole casos con
> respuesta conocida y viendo si acierta.** No le creemos porque sí. Hicimos tres cosas:
> primero, le dimos **datos absurdos a propósito** (un frente imposible, una población
> negativa, una eficacia mayor que 1) y verificamos que los **rechaza** citando la regla que
> se viola; segundo, le dimos el **caso bueno conocido** (nuestra calibración histórica) y
> verificamos que lo **aprueba**; tercero, comprobamos **consistencia**: repetimos la misma
> consulta en sesiones nuevas y el veredicto no cambia. Un validador que aprueba lo correcto,
> rechaza lo imposible y es consistente, está calibrado."

## Respaldo: cuatro formas concretas en que validamos al validador (con evidencia en el repo)

**1. Casos con veredicto conocido (como un test de laboratorio).** Un instrumento se calibra
con patrones de referencia. Igual el agente:
- **Casos que DEBE rechazar** (`docs/EVIDENCIA-CORRIDAS.md`, corridas B, C, D): frente de
  1.300 km sin saltos, población negativa, eficacia 1.4, extensión 1.600 km. El agente los
  rechaza citando la prueba o la cota concreta (V12, no-negatividad V3, fracción ∉ [0,1],
  dominio ≤ 1.400 km). Si aprobara uno de estos, el validador estaría roto.
- **Caso que DEBE aprobar** (corrida A): la calibración histórica real (~901 km vs ~900).
  El agente la aprueba con reservas. Acierta el positivo.
- Esto es, literalmente, probar al validador con **falsos conocidos y verdaderos conocidos**:
  su tabla de aciertos es su validación.

**2. Sus criterios NO son opinión del LLM: son cotas verificables por nosotros.** El agente
no inventa los umbrales; aplica reglas que cualquiera puede comprobar a mano:
- cotas físicas (extensión ∈ [0,1400] km, poblaciones ≥ 0, fracciones ∈ [0,1]);
- las 14 pruebas V1–V14, que corren DENTRO de NetLogo, no en el LLM;
- fuentes ecológicas citadas que el grupo verificó en el artículo original.
Como los criterios son externos y comprobables, podemos auditar al auditor: revisamos si
aplicó bien la regla. El veredicto es trazable, no un "porque la IA lo dice".

**3. Prueba de consistencia (reproducibilidad del juicio).** Repetimos la misma consulta en
**sesiones nuevas** y comparamos: el veredicto (APROBADO / REQUIERE AJUSTE) y las alertas se
mantienen, aunque la redacción cambie. Un validador cuyo veredicto fluctúa al azar no es
fiable; el nuestro es estable. (Documentado en `docs/BITACORA-PROMPTS.md`.)

**4. Separación en tres roles con veredicto consolidado.** Al dividir el juicio en tres
auditores independientes (ecológico, matemático, escenarios) con reglas distintas, un error
de uno no contamina a los otros, y el orquestador exige acuerdo. Es un control cruzado: tres
criterios en vez de uno reducen el riesgo de un fallo silencioso.

## El límite honesto (dilo tú, antes de que lo diga el profe)

> "Ningún validador se valida a sí mismo del todo: por eso el juicio final es nuestro. El
> agente es una **primera línea** que detecta incoherencias y nos ahorra trabajo, pero la
> decisión la toma el grupo verificando sus criterios. La validación del agente no es 'confiar
> en la IA', es 'comprobar que la IA aplica reglas que nosotros podemos verificar'."

## Frase de bolsillo (para cerrar)

> "Al validador lo validamos con casos de respuesta conocida: aprueba lo correcto, rechaza lo
> imposible y es consistente entre sesiones. Y sus criterios son cotas que nosotros podemos
> comprobar a mano, no opiniones del modelo."

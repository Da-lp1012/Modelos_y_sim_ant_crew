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

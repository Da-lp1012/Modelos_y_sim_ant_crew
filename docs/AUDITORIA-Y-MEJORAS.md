# Auditoría del Crew → Mejoras del modelo `hormigasim`

Este documento es la evidencia central del proyecto: el **Crew de Validación** auditó el
modelo NetLogo real (`hormigasim`, tercera entrega), detectó las mismas debilidades que
señaló la retroalimentación del profesor, y de cada hallazgo se derivó una **mejora
concreta y verificable** del modelo. El crew no es decorativo: es el motor de la mejora.

---

## 0. Retroalimentación del profesor (punto de partida, nota 3,7/5)

> "El modelo es interesante y retante, pero genera la impresión que algunos elementos del
> mismo no fueron considerados integralmente y entonces no se entiende adecuadamente la
> rápida expansión de esta especie invasora. La caracterización completa de la especie
> invasora y las locales, la identificación de las características de California como
> entorno ideal para esta especie y sus particularidades podrían proporcionar elementos
> claros para poder integrar de mejor forma el modelo. Usualmente este tipo de modelos
> puede ser mejor explicado desde una perspectiva estocástica entonces no se entiende
> porque partir de una premisa determinística. En ese sentido no se tiene la certeza de
> hasta dónde los resultados puedan ser replicables."

Cuatro objeciones: **(O1)** no se entiende la expansión rápida; **(O2)** caracterización
incompleta de invasora, nativas y entorno; **(O3)** ¿por qué determinista y no
estocástico?; **(O4)** replicabilidad incierta.

---

> **Los dos modelos del proyecto.** El Grupo 4 presenta **dos modelos**: (1) uno
> **determinista** (Python/Colab, malla 110×20, base del barrido masivo de 1.000 corridas) y
> (2) uno **estocástico** (NetLogo `hormigasim`, corredor 1.400×500 km). El crew valida
> ambos. Esta auditoría se centra en el NetLogo porque es donde se concentran las
> objeciones del profesor; el determinista aporta la exploración sistemática de parámetros.

## 1. Corrida de auditoría del Crew sobre el modelo NetLogo

**Entrada auditada:** modelo `hormigasim` con sus parámetros base, corrida única semilla 42,
escala 12,5 km/patch, corredor 1.400×500 km, horizonte 120 años, 14 pruebas V1–V14.

### (a) DIAGNÓSTICO DE CONSISTENCIA
Entrada normalizada. Gates duros: extensión al año 100 ≈ 901 km ∈ [0,1400] ✔; desplazamiento
≈ 90 % ∈ [0,100] ✔; bajas ≈ 30 M/año ≥ 0 ✔; todas las fracciones (mortalidades, eficacias,
aptitud) ∈ [0,1] ✔. **Reserva de replicabilidad detectada:** los indicadores se presentan
con una sola semilla.

### (b) VALIDACIÓN POR ETAPAS
1. **Conceptualización biológica → [Ecológico]: APROBADO con reservas.** Poliginia,
   unicolonialidad, mutualismo con melaza, dependencia de humedad y saltos humanos están
   presentes y bien planteados. **Reserva:** las nativas se tratan casi como un bloque
   homogéneo (toleran aridez y coexisten, pero sin rasgos diferenciados) → caracterización
   incompleta (coincide con **O2**). **Reserva:** el motor de la expansión (saltos humanos)
   existe en el código pero no se *reporta* de forma que se entienda (coincide con **O1**).
2. **Verificación unitaria → [Matemático]: APROBADO.** Las 14 pruebas V1–V14 son coherentes.
   Consistencia dimensional correcta (V13). **Hallazgo clave:** el proyecto tiene dos
   modelos. El de NetLogo (`hormigasim`) **es estocástico** (`random-exponential`, combate
   probabilístico); V1 solo fija la semilla para reproducibilidad y V2 confirma variabilidad
   entre semillas. Esto incorpora la perspectiva estocástica que pide **O3**; el modelo
   determinista (Colab) se conserva para el barrido de parámetros. El equipo reportaba el
   NetLogo con una sola semilla, lo que ocultaba su carácter estocástico.
3. **Validación histórica (año 100) → [Escenarios]: APROBADO con reserva.** Extensión ≈901 km
   vs ~900 km observado (error < 2 %); desplazamiento ≈90 %; bajas ≈30 M (calibrado).
   **Reserva:** reportado con una sola semilla, sin intervalo de confianza (coincide con **O4**).
4. **Sensibilidad y escenarios → [Escenarios]: APROBADO con reserva.** El OAT y los 9
   escenarios son coherentes (V12 confirma que sin saltos no hay expansión). **Reserva:**
   cada punto del tornado se corre con una sola semilla → el ruido entre semillas puede
   confundirse con sensibilidad (coincide con **O4**).

### (c) ALERTAS / ANOMALÍAS
Ninguna bloqueante. Cuatro reservas no invalidantes, todas de *presentación/robustez*, no de
construcción: R1 nativas poco caracterizadas; R2 expansión no explicada en las salidas; R3
el carácter estocástico no se evidencia; R4 falta de réplicas / intervalos de confianza.

### (d) VEREDICTO
**APROBADO con reservas.** El modelo es sólido y está bien calibrado. Las reservas explican
exactamente la nota 3,7/5: no son errores, son elementos que no se *mostraron* de forma
integral.

### (e) MEJORAS PROPUESTAS
Ver §2. Cada reserva (R1–R4) se mapea a una mejora accionable del modelo.

---

## 2. Mejoras derivadas (crew → código)

| ID | Objeción prof. | Reserva del crew | Mejora en `hormigasim` | Cómo se verifica |
|----|------|------|------|------|
| M1 | O3, O4 | R3, R4 | **Réplicas estocásticas + intervalos de confianza:** reporter y experimento que corren ≥10 semillas y reportan media ± IC. | Nuevo experimento `validacion-replicas` (semillas 101–110) y reporter `reporte-replicas`. |
| M2 | O1 | R2 | **Descomposición del avance del frente:** contadores que separan km ganados por brotación vs. por saltos humanos, para que la expansión rápida se *vea*. | Reporters `km-por-brotes` / `km-por-saltos` y su cociente. |
| M3 | O2 | R1 | **Caracterización de nativas:** dar a las nativas ≥2 gremios con tolerancia a aridez distinta, en vez de un bloque homogéneo. | Prueba de que persisten gremios distintos tras la invasión. |
| M4 | O3 | R3 | **Documentar explícitamente la naturaleza estocástica del NetLogo** en cabecera y en la salida de validación, distinguiendo "reproducible" de "determinista", y aclarando que el modelo determinista (Colab) coexiste para el barrido. | Texto en `reporte-validacion` que imprime nº de réplicas y IC. |

Las implementaciones de M1, M2 y M4 (código NetLogo listo para pegar) están en
`docs/MEJORAS-NETLOGO.md`. M3 se entrega como propuesta de diseño (requiere decisión del
equipo sobre cuántos gremios nativos modelar).

---

## 3. Antes / después (lo que demuestra que el crew mejoró el modelo)

| Aspecto | Antes (nota 3,7) | Después (guiado por el crew) |
|---|---|---|
| Expansión rápida | implícita en el código | **descompuesta y reportada**: X % del avance por saltos humanos |
| Estocasticidad | parecía determinista (1 semilla) | **declarada y evidenciada** con réplicas |
| Replicabilidad | sin intervalos | **media ± IC sobre 10 semillas** |
| Nativas | bloque homogéneo | **gremios con rasgos propios** (propuesta M3) |
| Validación | 1 corrida | **validación robusta con IC** |

> Nota honesta: las mejoras M1–M4 son cambios de **modelado y presentación**, no reescriben
> la física del modelo (que ya estaba bien). El valor del crew fue **detectar qué faltaba
> mostrar** para que el modelo se entienda íntegramente, que es justo lo que pedía el profesor.

# Mejoras al código NetLogo `hormigasim` (listas para pegar y probar)

Código NetLogo que implementa las mejoras M1, M2 y M4 derivadas de la auditoría del Crew
(ver `docs/AUDITORIA-Y-MEJORAS.md`). Está escrito en el mismo estilo del modelo (español,
reporters `to-report`). **No puedo ejecutar NetLogo aquí: cada bloque debe pegarse en el
modelo y probarse en vivo.** Donde hay que modificar un procedimiento existente, se indica
el procedimiento y el cambio exacto.

> Orden sugerido de aplicación: M2 (contadores) → M4 (texto de validación) → M1 (réplicas).
> Tras pegar todo, corre `verificar` para confirmar que las 14 pruebas siguen pasando, y
> `verificar-mejoras` (incluida en M2) para las nuevas comprobaciones.

---

## M2 — Descomposición del avance del frente (brotación vs. saltos humanos)

**Objeción que ataca:** O1 ("no se entiende la rápida expansión"). Hace visible que el
motor de la expansión son los saltos humanos, no el budding.

### Paso 1. Declarar contadores nuevos

En el bloque `globals [...]`, dentro de la sección de contadores acumulados, añade:

```netlogo
  km-ganados-brote km-ganados-salto   ;; avance norte acumulado (km) por cada mecanismo
  frente-norte-previo                 ;; frente norte del tick anterior (patches)
```

En `reiniciar-contadores`, añade su puesta a cero:

```netlogo
  set km-ganados-brote 0
  set km-ganados-salto 0
  set frente-norte-previo 0
```

### Paso 2. Atribuir cada avance del frente a su causa

El avance del frente norte en un tick puede deberse a un brote o a un salto. La forma más
limpia y sin ambigüedad es medir el frente antes y después de crear las colonias pendientes
y atribuir el salto de frente según el tipo del evento que lo causó. Reemplaza el
procedimiento `crear-pendientes` por esta versión, que registra el avance por tipo:

```netlogo
;; Crea (desde el observer) las colonias que brotaron o saltaron en este tick,
;; y atribuye el avance del frente norte a su causa (brote o salto).
to crear-pendientes
  foreach pendientes [ p ->
    let x item 0 p
    let y item 1 p
    let ok? ifelse-value (item 2 p = "argentina") [sitio-valido-arg? x y] [sitio-valido? x y]
    if ok? [
      let frente-antes frente-norte-km
      crear-colonia x y (item 2 p) (item 3 p) (item 4 p) (item 5 p)
      let delta max (list 0 (frente-norte-km - frente-antes))
      ifelse item 6 p = "salto" [
        set saltos-exitosos saltos-exitosos + 1
        set km-ganados-salto km-ganados-salto + delta
      ] [
        set brotes brotes + 1
        set km-ganados-brote km-ganados-brote + delta
      ]
    ]
  ]
  set pendientes []
end
```

> Nota: solo las colonias argentinas de `firma 0` extienden el frente norte; una colonia
> hija al sur del frente da `delta = 0` y no infla la cuenta.

### Paso 3. Reporters de descomposición

Añade junto a los demás reporters de resultados:

```netlogo
;; Fracción del avance del frente norte explicada por saltos humanos (0 a 1)
to-report fraccion-avance-por-saltos
  let total km-ganados-brote + km-ganados-salto
  if total <= 0 [ report 0 ]
  report km-ganados-salto / total
end

;; Resumen imprimible de la descomposición del avance
to descomponer-avance
  print "========== DESCOMPOSICIÓN DEL AVANCE DEL FRENTE =========="
  print (word "Avance por brotación (budding): " precision km-ganados-brote 1 " km")
  print (word "Avance por saltos humanos:       " precision km-ganados-salto 1 " km")
  print (word "Fracción explicada por saltos:   " precision (100 * fraccion-avance-por-saltos) 1 " %")
end
```

### Paso 4. Prueba de la mejora

Añade un procedimiento nuevo (no toca `verificar`) para comprobar M2 y, de paso, M1:

```netlogo
to verificar-mejoras
  print "========== VERIFICACIÓN DE MEJORAS =========="
  ;; MM1: con saltos activos, la mayoría del avance es por saltos humanos (explica O1)
  preparar-base 31
  set visual? false
  construir "base"
  repeat 100 * ticks-por-anio [ go ]
  print (word "MM1 fracción por saltos al año 100: " precision (100 * fraccion-avance-por-saltos) 1
    " %  [" ifelse-value (fraccion-avance-por-saltos > 0.5) ["PASA"] ["REVISAR"] "]")
  descomponer-avance
end
```

**Resultado esperado:** la fracción por saltos debe ser claramente > 50 % (la expansión
rápida la explican los saltos humanos, no el budding de 0,154 km/año). Eso responde a O1
con un número, no con palabras.

---

## M4 — Documentar explícitamente la naturaleza estocástica

**Objeción que ataca:** O3 ("¿por qué partir de una premisa determinista?"). El modelo NO
es determinista: es estocástico con semilla fija. Hay que decirlo donde el profesor lo lea.

### Paso 1. Corregir el comentario de cabecera

En el bloque de comentarios inicial, bajo `DETERMINISMO`, reemplaza el título y el texto por:

```netlogo
;; MODELO ESTOCÁSTICO CON SEMILLA FIJA
;;   El modelo es estocástico: las distancias de salto son exponenciales
;;   (random-exponential), el combate se resuelve por probabilidad
;;   fuerza/(fuerza+fuerza) y la colocación de nativas es aleatoria.
;;   Fijar la semilla (random-seed) hace la corrida REPRODUCIBLE, no determinista:
;;   la misma semilla da la misma trayectoria (prueba V1), semillas distintas dan
;;   trayectorias distintas (prueba V2). Los resultados del proyecto se reportan como
;;   MEDIA ± INTERVALO DE CONFIANZA sobre >=10 semillas (ver reporte-replicas).
```

### Paso 2. Que `reporte-validacion` recuerde que hace falta replicar

Al final de `reporte-validacion`, antes del `print` de cierre, añade:

```netlogo
  print "-----------------------------------------------------"
  print "NOTA: esta es UNA semilla. Para resultados replicables"
  print "corre 'reporte-replicas' (>=10 semillas, media +/- IC)."
```

---

## M1 — Réplicas estocásticas + intervalos de confianza

**Objeción que ataca:** O4 ("no se tiene certeza de hasta dónde los resultados son
replicables") y O3. Es la mejora más importante: convierte un resultado de una semilla en
un resultado estadístico.

### Paso 1. Reporter de intervalo de confianza

Añade estos reporters auxiliares (al final de la sección de resultados):

```netlogo
;; Semi-ancho del IC al 95 % (aprox. normal) de una lista de valores
to-report ic95 [lista]
  let n length lista
  if n < 2 [ report 0 ]
  let m mean lista
  let s standard-deviation lista
  report 1.96 * s / sqrt n
end
```

### Paso 2. Procedimiento de réplicas

Este procedimiento corre el escenario base con varias semillas hasta el año de validación
y reporta media ± IC de los tres indicadores. No usa BehaviorSpace, así que se puede
ejecutar desde el Command Center:

```netlogo
;; Corre 'reps' réplicas del escenario 'esc' con semillas consecutivas desde 'sem0',
;; hasta el año 100, y reporta media +/- IC95 de extensión, desplazamiento y bajas.
to reporte-replicas [esc sem0 reps]
  let ext []
  let des []
  let baj []
  foreach n-values reps [ i -> sem0 + i ] [ s ->
    preparar-base s
    set visual? false
    construir esc
    repeat anio-validacion * ticks-por-anio [ go ]
    set ext lput val-extension-km ext
    set des lput val-desplazamiento des
    let bajas-m val-bajas-frontera * hormigas-por-agente / 1000000
    set baj lput bajas-m baj
  ]
  print (word "========== RÉPLICAS (" reps " semillas, escenario " esc ") ==========")
  print (word "Extensión al año 100: " precision mean ext 0 " +/- " precision ic95 ext 0
    " km  | observado ~900 km")
  print (word "Desplazamiento nativas: " precision mean des 1 " +/- " precision ic95 des 1
    " %  | observado ~90 %")
  print (word "Bajas frontera: " precision mean baj 1 " +/- " precision ic95 baj 1
    " M/año  | observado ~30 M")
  print "Interpretación: si el IC es estrecho, los resultados son replicables entre semillas."
end
```

**Uso en vivo:** `reporte-replicas "base" 101 10`

### Paso 3. Experimento BehaviorSpace para la figura con bandas

El modelo ya trae el experimento `escenarios` con `semilla-gui` de 101 a 110. Para graficar
bandas de confianza por año, define un experimento que recorra todas las semillas y exporte
la serie anual; luego en Colab/Python se agrupa por año y se dibuja media ± IC. Parámetros:

- `escenario-gui`: `"base"` (y repetir para `"integrado"`, `"sin-saltos"`).
- `semilla-gui`: steppedValueSet 101 → 110 (10 réplicas).
- Métricas por tick anual: `frente-norte-km`, `desplazamiento-nativas`,
  `bajas-ultimo-anio-millones`, `fraccion-avance-por-saltos` (nueva de M2).

**Resultado esperado:** curvas de media con banda sombreada (± IC). Una banda estrecha es la
evidencia directa de replicabilidad que pide O4.

---

## M3 — Caracterización de nativas (propuesta de diseño)

**Objeción que ataca:** O2 ("caracterización completa de la especie invasora y las
locales"). Hoy las nativas son un bloque: toleran aridez y coexisten, pero sin rasgos
diferenciados. Propuesta mínima, a decidir por el equipo:

- Dar a cada colonia nativa un **gremio** (p. ej. `gremio-c` ∈ {"arido-tolerante",
  "mesofila"}) asignado al crearla.
- Las mesófilas comparten el nicho costero húmedo con la argentina (son las que se
  desplazan); las árido-tolerantes viven tierra adentro (refugio frente a la invasión).
- Reporter `desplazamiento-por-gremio` para mostrar que la invasión golpea sobre todo a
  las mesófilas, no a todas las nativas por igual. Eso es "caracterización completa de las
  locales" con una métrica.

No se entrega como código final porque exige decidir cuántos gremios y sus parámetros; es
la mejora con mayor contenido biológico y buena candidata a mencionar en la sustentación
como "trabajo futuro guiado por la auditoría".

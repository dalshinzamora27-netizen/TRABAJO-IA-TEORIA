# Guion de exposición — Grupo 14: Actor-Critic para el riego de papa

Duración: unos 9 minutos (deja 1 minuto de margen). Hablando con calma son unas 130 palabras por minuto.
En cada parte se indica **qué página del informe mostrar**.

---

## PARTE 1 — Entender el trabajo (para ti, no se lee en voz alta)

### La idea en una frase
Hicimos un programa que **aprende solo a regar la papa**: decide cada día cuántos milímetros de agua echar, usando el clima real de Ayacucho.

### Analogía principal: el aprendiz y el maestro
- **Actor** = un aprendiz de agricultor. Cada día **decide** cuánto regar.
- **Critic** = un maestro que lo observa. No riega; **evalúa**: "en esta situación esperaba que te fuera así de bien".
- Al final del día se compara lo que pasó con lo que el maestro esperaba:
  - salió **mejor** de lo esperado → el aprendiz repite más esa decisión;
  - salió **peor** → la repite menos.
- Esa diferencia ("me fue mejor o peor de lo esperado") se llama **error TD** (ecuación 2). Es la pieza clave del Actor-Critic.

### ¿Por qué es "aprendizaje por refuerzo"?
- **Supervisado** = un profesor te da las respuestas correctas (ej.: fotos con su etiqueta "gato").
- **No supervisado** = buscas grupos parecidos sin respuestas.
- **Por refuerzo** = nadie te da la respuesta; **pruebas, recibes premio o castigo y mejoras**. Como enseñarle a un perro con galletas.
- Nadie sabe "la cantidad correcta de riego de cada día", por eso es **por refuerzo**.

### Palabras que debes saber
| Palabra | Explicación simple |
|---|---|
| **Agente** | El programa que decide (Actor + Critic). |
| **Entorno** | El "videojuego" donde practica: un terreno de papa simulado día a día. |
| **Estado** | Lo que el agente "ve" cada mañana: qué tan seco está el suelo, día del cultivo, tamaño de la planta (Kc), evaporación, temperaturas y lluvia de los últimos 3 y 7 días. |
| **Acción** | Cuántos mm regar (de 0 a 20). |
| **Recompensa** | La "nota" del día: alta si la planta tuvo toda el agua que necesitaba, se resta un poco por cada mm regado y por el agua que se pierde. |
| **Episodio / campaña** | Una siembra completa de 150 días desde el 1 de octubre. |
| **ET0** | Cuánta agua "se lleva" el sol y el calor ese día (mm). Se calculó con la fórmula de **Hargreaves** solo con temperaturas. |
| **Kc** | Qué tan grande está la papa: pequeña 0,5 → adulta 1,15 → madura 0,75. |
| **ETc** | Agua que la papa necesita ese día = ET0 × Kc. |
| **Balance hídrico (FAO-56)** | El suelo es como una **tina**: la lluvia y el riego la llenan, la planta la vacía. Si se rebalsa, esa agua se pierde (**percolación**). Si queda muy vacía, la planta sufre (**estrés**). |
| **Rendimiento relativo** | Qué porcentaje de la cosecha máxima se lograría (100 % = sin sufrir sed). |
| **A2C** | "Advantage Actor-Critic": la versión de Actor-Critic que usamos. |

### Los datos
- 9 estaciones del **SENAMHI** en Ayacucho, de 1962 a 2014: cada fila es un día con lluvia, temperatura máxima y mínima. `-99.9` = sin dato.
- 3 estaciones (LAMPA, LLAUTA, LUCANAS) no tenían temperaturas → se descartaron.
- Con las otras 6 se armaron **116 campañas** de 150 días.
- **Entrenamiento:** 92 campañas sembradas antes de 2009. **Prueba:** 24 campañas de 2009 a 2013, que el agente **nunca vio**. Es como estudiar con exámenes pasados y rendir uno nuevo.

### Los resultados (memoriza esto)
| Estrategia | Agua usada | Rendimiento |
|---|---|---|
| Sin riego | 0 mm | 51 % (la mitad de la cosecha) |
| Riego fijo 4 mm diarios | 600 mm | 99 % pero desperdicia 479 mm |
| Regla FAO (expertos) | 305 mm | 99 % |
| **Nuestro agente** | **348 mm** | **98,7 %** |

- **42 % menos agua** que el riego fijo, casi igual rendimiento.
- Casi iguala a la regla FAO, que fue hecha por expertos y conoce exactamente el agua del suelo. El agente aprendió **solo**, sin que nadie le explique agronomía.
- Descubrió por sí mismo **regar poco todos los días (3–5 mm), como un riego por goteo**, y **dejar de regar cuando llegan las lluvias**.

---

## PARTE 2 — Lo que vas a decir (guion)

### 1. Presentación — 0:00 a 0:45 · Mostrar: **Carátula (pág. 1)**
> Buenos días, ingeniero y compañeros. Somos el Grupo 14 y nos tocó el algoritmo número 43, **Actor-Critic**. Nuestro trabajo se titula: "Implementación de un agente Actor-Critic para la optimización del riego en el cultivo de papa en la región Ayacucho 2026".
> El grupo lo integramos [decir los nombres o "los seis compañeros que aparecen aquí"].
> Este trabajo corresponde al **aprendizaje por refuerzo**, y en un momento explicaré por qué.

### 2. El problema — 0:45 a 1:45 · Mostrar: **Introducción (pág. 6) y Problemas (pág. 7)**
> En Ayacucho la papa es un cultivo muy importante, pero la lluvia es muy irregular: llueve mucho entre enero y marzo y casi nada entre mayo y noviembre.
> El agricultor tiene que decidir **cada día cuánta agua echar**. Si riega poco, la planta sufre sed y produce menos. Si riega de más, desperdicia agua, que es escasa, y la pudre.
> Además, lo que decide hoy afecta a mañana, porque el agua queda en el suelo. Por eso nuestro problema general es: **¿cómo puede un agente Actor-Critic aprender a optimizar la cantidad diaria de riego de la papa en Ayacucho con datos reales del SENAMHI?**

### 3. Objetivo — 1:45 a 2:15 · Mostrar: **Objetivos (págs. 7–8)**
> Nuestro objetivo general fue implementar ese agente. Para lograrlo nos propusimos: preparar los datos, construir el estado del agente, diseñar un entorno de riego, entrenar el agente y compararlo con otras formas de regar.

### 4. ¿Qué es Actor-Critic? — 2:15 a 3:45 · Mostrar: **Tabla 1 (pág. 9) y ecuación 2**
> El aprendizaje por refuerzo funciona como entrenar a una mascota: nadie le dice la respuesta correcta, el agente **prueba, recibe un premio o un castigo y mejora**. Por eso es aprendizaje por refuerzo y no supervisado: no existe una etiqueta con "el riego correcto" de cada día.
> En la Tabla 1 se ve cómo lo aplicamos: el **agente** es el programa que decide; el **entorno** es un terreno de papa simulado; la **acción** es regar de 0 a 20 milímetros; y la **recompensa** premia que la planta tenga agua y castiga el desperdicio.
> El método Actor-Critic tiene dos partes, como un aprendiz y su maestro. El **Actor** decide cuánto regar. El **Critic** evalúa qué tan buena es la situación. Después de cada día se compara lo que pasó con lo que el Critic esperaba: esa diferencia es el **error TD** de la ecuación 2. Si salió mejor de lo esperado, el Actor repite más esa decisión; si salió peor, la evita.
> Usamos la variante **A2C**, en la que el Actor y el Critic son dos redes neuronales.

### 5. Los datos — 3:45 a 5:00 · Mostrar: **Tabla 3 (pág. 13), Figura 2 (pág. 14), Tabla 5 (pág. 15)**
> Usamos datos diarios de **nueve estaciones del SENAMHI** en Ayacucho, desde 1962 hasta 2014: lluvia, temperatura máxima y mínima.
> En la Tabla 3 se ve que tres estaciones no tenían temperaturas, así que trabajamos con seis.
> Limpiamos los datos: quitamos valores imposibles, rellenamos huecos de hasta tres días y descartamos lo demás.
> Con las temperaturas calculamos cuánta agua se evapora cada día con la fórmula de **Hargreaves**, y con el coeficiente de cultivo **Kc** de la FAO, cuánta agua necesita la papa según su etapa.
> La Figura 2 muestra el problema: de abril a diciembre la evaporación, en naranja, supera a la lluvia, en azul. La papa necesita riego.
> Formamos **116 campañas de 150 días**: 92 antiguas para entrenar y 24 recientes, de 2009 a 2013, para probar. El agente nunca vio las de prueba.

### 6. El entorno y el entrenamiento — 5:00 a 6:15 · Mostrar: **Tabla 8 (pág. 17), ecuación 10, Figura 5 (pág. 19)**
> El entorno simula el suelo como una tina de agua, según el método **FAO-56**: la lluvia y el riego la llenan, la planta la vacía. Si se rebalsa, el agua se pierde; si se vacía demasiado, la planta sufre estrés.
> Cada mañana el agente ve ocho datos: qué tan seco está el suelo, el día del cultivo, el tamaño de la planta, la evaporación, las temperaturas y la lluvia de los últimos días. **No sabe si lloverá hoy**, igual que un agricultor real.
> La recompensa de la ecuación 10 da un punto si la planta tuvo toda el agua que necesitaba y resta un poco por cada milímetro regado y por cada milímetro desperdiciado.
> Entrenamos durante **2000 campañas simuladas**. En la Figura 5 se ve que la recompensa sube de 113 a 126: el agente mejoró, y la pérdida del Critic baja casi a cero, es decir, aprendió a evaluar bien las situaciones.

### 7. Resultados — 6:15 a 8:00 · Mostrar: **Tabla 10 y Figura 6 (pág. 19), Figura 7 (pág. 21)**
> Comparamos al agente con tres estrategias en las 24 campañas de prueba. Tabla 10:
> **Sin riego**, la papa solo logra el **51 %** de su cosecha.
> **Regando 4 milímetros todos los días**, se logra 99 %, pero usa **600 milímetros** y desperdicia 479.
> La **regla de la FAO**, hecha por expertos, usa 305 milímetros con 99 %.
> **Nuestro agente** logra **98,7 % con 348 milímetros**: **42 % menos agua que el riego fijo** y muy cerca de la regla de los expertos.
> Lo importante es que la regla FAO conoce exactamente el agua del suelo y fue diseñada por agrónomos; el agente llegó casi al mismo resultado **aprendiendo solo**, por ensayo y error.
> En la Figura 7 vemos una campaña en Pauza: la regla FAO riega en forma de serrucho, deja secar y luego llena de golpe. Nuestro agente descubrió por sí solo **regar poco todos los días, como un riego por goteo**, y **reducir el riego cuando llegan las lluvias**, cerca del día 115. Nadie le enseñó eso: lo aprendió de la recompensa.

### 8. Conclusiones y cierre — 8:00 a 9:00 · Mostrar: **Conclusiones (pág. 22)**
> Concluimos que:
> Primero, el agente Actor-Critic aprendió a regar la papa con datos reales de Ayacucho, con 98,7 % de rendimiento y 42 % menos agua que el riego fijo.
> Segundo, el tratamiento de datos permitió armar 116 campañas confiables sin mezclar los datos de entrenamiento y de prueba.
> Tercero, el agente adaptó el riego al clima de cada estación: más en Pauza, que es más seca, y menos en Vilcashuamán.
> Como recomendación, agregar pronósticos de lluvia y probar con distintos tipos de suelo.
> Todos los datos, códigos y resultados están en nuestro repositorio de GitHub, indicado en el Anexo A. Muchas gracias, quedamos atentos a sus preguntas.

---

## PARTE 3 — Posibles preguntas del ingeniero

**¿Por qué es por refuerzo y no supervisado?**
Porque no hay datos con "el riego correcto". El agente aprende probando y recibiendo una recompensa.

**¿Qué diferencia hay entre el Actor y el Critic?**
El Actor decide la acción (cuánto regar). El Critic estima qué tan buena es la situación (valor V(s)) y corrige al Actor con el error TD.

**¿Qué es el error TD?**
La diferencia entre lo que pasó (recompensa + valor del día siguiente) y lo que el Critic esperaba. Positivo = mejor de lo esperado.

**¿Por qué el agente no le ganó a la regla FAO?**
Porque la regla FAO conoce exactamente el agua del suelo y fue diseñada con conocimiento experto. El agente no sabe la lluvia del día y aprendió desde cero. Aun así quedó muy cerca.

**¿Por qué usaron Hargreaves y no Penman-Monteith?**
Porque Penman-Monteith necesita radiación, humedad y viento, y los datos del SENAMHI solo tenían lluvia y temperaturas.

**¿Por qué separaron por años y no al azar?**
Para no hacer trampa: si mezclamos años, el agente vería información del "futuro". Entrenamos con años antiguos y probamos con años nuevos, como en la vida real.

**¿Qué es la recompensa?**
ETa/ETc − 0,03 × riego − 0,05 × percolación: un punto si la planta no sufrió sed, menos un pequeño costo por el agua usada y desperdiciada.

**¿Cuánto tardó el entrenamiento?**
Unos dos minutos en una computadora normal, 2000 campañas simuladas.

**¿Qué herramientas usaron?**
Python en Google Colab, con pandas y NumPy para los datos, PyTorch para las redes neuronales y Matplotlib para los gráficos.

**¿Qué limitaciones tiene?**
Un solo tipo de suelo para todas las estaciones, evaporación estimada solo con temperatura, pocas campañas de prueba en algunas estaciones y una sola semilla de entrenamiento.

---

## Consejos
- No leas todo: usa el guion para practicar 2 o 3 veces y luego habla con tus palabras.
- Si se reparte entre varios: 1–3 una persona, 4 otra, 5–6 otra, 7–8 otra.
- Señala con el cursor la tabla o figura cuando la nombres.
- La cifra que todos deben recordar: **98,7 % de rendimiento con 42 % menos agua.**

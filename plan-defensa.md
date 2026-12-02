# Plan de defensa: que el jurado entienda qué hiciste

Estado: plan aprobado como documento. La presentación HTML no se ha modificado.

El trabajo, si más adelante se ejecuta, es solo de relato y de rótulos. Los números, el JSON embebido y las cuentas de las gráficas se quedan como están.

## Qué hay hoy

La defensa vive en `tesis-prefill-decode-Ureta-Granda.html`. `index.html` solo redirige ahí. `tesis-prefill-decode-Ureta-Granda-original.html` es la copia anterior y no se toca.

Es un mazo de 9 láminas (portada + 8 secciones), con flechas, clicker y pantalla completa. Los gráficos salen de mediciones propias en el clúster de CEDIA, NVIDIA A100-SXM4-40GB, generadas el 20 de noviembre de 2026. El autor es José Andrés Ureta Granda. Tutor: Ing. Andrés Xavier Rubio Proaño. Código: ITI-TFG-B26-0017, Universidad Indoamérica.

En el repositorio no está el documento de la tesis ni `RESUMEN_TESIS.md`, aunque el JSON lo cita como fuente. Los objetivos formales del capítulo 1 hay que alinearlos contigo antes de escribirlos en una lámina. Lo que sigue sale de lo que la presentación ya afirma.

## Por qué un jurado de ITI se pierde

La portada ya supone que saben qué es prefill, decode, Qwen3 y una A100. Las láminas 2 a 8 son hallazgos. No hay lámina de problema, ni de qué hiciste tú, ni de método. El cierre es un tablero de proyecto (cerrado / parcial / falta), no una conclusión.

Términos que hoy aparecen sin traducción y que el jurado no tiene por qué conocer: token, prompt, prefill, decode, TTFT, TPOT, ITL, tok/s, FLOP/byte, intensidad aritmética, techo (roofline), MIG, vLLM, Ollama, NFS, EngineCore, loadavg, glibc, BF16, INT4, MAPE.

Tres trampas concretas, con los datos que ya están en el archivo:

1. La portada dice que el trabajo es de Qwen3, pero el ×1,99 y el 0,95 % son de Nemotron-3-nano 30B en Ollama (de 170 a 2390 tokens de entrada). En Qwen3-Coder 30B el prefill sube ×1,57, no ×1,99. El 80 % del techo sí es Qwen3-8B, medido con vLLM. Son tres experimentos distintos en una sola fila de cifras.
2. “El 94 % del TTFT” es el peor caso (Qwen3-Coder, 195 tokens: 1 655 ms de carga frente a 1 758 ms hasta la primera palabra). En los seis puntos la carga sigue siendo la mayor parte, entre 67 % y 94 %. Decirlo como si fuera siempre 94 % invita a una pregunta incómoda.
3. La primera gráfica abre en `nemotron-3-nano:30b`. Quien lee el título y luego el botón piensa que mediste el modelo equivocado.
4. Los valores exactos de varias gráficas solo salen al pasar el mouse. En un proyector, sin hover, el jurado ve ejes que dicen “prefill (tok/s)” y “TPOT (ms/token)”.
5. El cierre dice que la campaña de Qwen3-14B corre este fin de semana y que el acceso al clúster cierra el lunes 30 de noviembre. Hoy es 28 de noviembre. Si la defensa es después, esa frase queda vieja. Si es ahora, el jurado oye “todavía no terminé”.

## Principio de la reescritura

Cada lámina lleva tres capas, en este orden:

1. Una frase en español que un profesor de redes o de software pueda repetir.
2. El término técnico, una sola vez, entre paréntesis, para que si preguntan respondas con el nombre correcto.
3. El número medido, con el modelo y la herramienta al lado.

Analogía fija, usada en la lámina 2 y no repetida en todas:

- Leer la pregunta es pasar el texto una vez y repartir ese costo entre todas las palabras de entrada.
- Escribir la respuesta obliga a volver a traer el modelo completo desde la memoria de la tarjeta por cada trozo de palabra que sale.

“Token” se dice la primera vez como “trozo de palabra” y después se puede usar “token” porque ya quedó anclado.

## Arco oral, unos 15 minutos

Se conservan las 9 láminas y se insertan 2 nuevas. Total: 11. Si el tiempo de exposición es de 10 minutos, las láminas 7 y 9 pasan a respaldo (siguen en el archivo, se saltan con el clicker).

| Min | Lámina | Qué tiene que quedar en la sala |
| --- | --- | --- |
| 0:00 | 1. Portada | Quién eres y la frase de la tesis |
| 0:40 | 2. La pregunta | Qué problema mediste |
| 2:30 | 3. Qué hice | Tu trabajo, no el de la herramienta |
| 5:00 | 4. Dos comportamientos | Alargar la pregunta acelera la lectura; la escritura casi no se mueve |
| 7:30 | 5. Lo que ve el usuario | Casi todo ese tiempo es el modelo abriéndose |
| 9:30 | 6. La prueba | La variación no viene del modelo |
| 11:00 | 7. Varias personas a la vez | Opcional si vas justo de tiempo |
| 12:00 | 8. El límite de la tarjeta | Escribir ya está contra la memoria de la A100 |
| 13:30 | 9. El laboratorio real | Por qué vLLM no llegó a responder, y por qué eso no tira las otras medidas |
| 14:30 | 10. Qué afirmo | Tres frases demostradas y el límite honesto del alcance |
| 15:00 | 11. Cierre | Una frase y te callas |

## Lámina por lámina

### 1. Portada — reescribir, no rediseñar

Título propuesto:

> Una tarjeta gráfica, dos trabajos distintos

Subtítulo, en una línea:

> Medí cuánto tarda un modelo de lenguaje en leer una pregunta y en escribir la respuesta, en una NVIDIA A100 del clúster de CEDIA.

Debajo, en tamaño pequeño, el título formal del TFG, para que coincida con el documento.

Las tres cifras se separan por experimento, con el modelo escrito en la tarjeta:

- ×1,99 — lectura de la pregunta, Nemotron 30B, Ollama, de 170 a 2 390 tokens.
- 0,95 % — variación del tiempo por palabra escrita en esa misma corrida.
- 80 % — Qwen3-8B, vLLM, qué tan cerca está de lo máximo que la tarjeta puede alimentar desde memoria.

Una línea bajo las tres tarjetas: “El mismo patrón aparece en Qwen3-Coder 30B (la lectura sube ×1,57). Nemotron está aquí para comprobar que no es cosa de un solo modelo.”

### 2. Nueva — La pregunta

Título:

> Cuando alguien espera la primera palabra, ¿qué está tardando?

Tres causas posibles, en cajas cortas:

- El modelo se está abriendo en la tarjeta.
- El modelo está leyendo la pregunta.
- El modelo está escribiendo la respuesta.

Frase de por qué importa: si no separas esas tres cosas, terminas afinando la que no duele.

Aquí se presentan los dos nombres, una vez:

- Lectura de la entrada (prefill).
- Escritura de la salida, trozo a trozo (decode).
- Tiempo hasta la primera palabra que ve quien pregunta (TTFT).
- Tiempo entre una palabra generada y la siguiente (TPOT).

Sin gráfico. Esta lámina existe para que las siguientes no tengan que definir vocabulario.

### 3. Nueva — Qué hice yo

Título:

> Monté las mediciones y separé las causas. No entrené un modelo.

Cuatro cajas, verbo en primera persona:

- Congelé un entorno en el clúster de CEDIA para poder repetir la prueba. Incluye un parche de compatibilidad porque la librería del sistema (glibc) era demasiado vieja para el programa.
- Serví modelos con dos programas: Ollama, que sí respondió, y vLLM, pensado para servir en serio y que casi no llegó a arrancar.
- Repetí cada pregunta 5 veces. Anoté lo que ve quien pregunta y lo que reporta el servidor, más el nodo y qué tan ocupado estaba.
- Dejé un criterio de validez: una medición desde fuera, sola, no dice si el tiempo es del modelo o de la carga.

Mapa de modelos, en una tabla chica, para que dejen de parecer sueltos:

| Modelo | Para qué lo usé | Qué programa | Qué salió |
| --- | --- | --- | --- |
| Nemotron 30B y Qwen3-Coder 30B | Ver si el patrón de las dos fases se repite | Ollama | Medido |
| Qwen3-0.6B en un pedazo de 5 GB de la GPU | Ver qué pasa con varias solicitudes a la vez | vLLM | Medido, piloto |
| Qwen3-8B | Comparar lo medido con el máximo físico de la tarjeta | vLLM, prueba de latencia | Medido; la corrida larga terminó por tiempo |
| Qwen3-14B | La campaña prevista del servidor | vLLM | No llegó a dar métricas de respuesta |

“Pedazo de 5 GB” se acompaña una vez de la sigla MIG.

### 4. Actual 01 — Dos comportamientos

Título nuevo:

> Alargar la pregunta acelera la lectura. Escribir la respuesta ni se entera.

Se conserva el gráfico. Cambian los ejes y la leyenda:

- Eje inferior: “tamaño de la pregunta (tokens)”.
- Eje izquierdo: “velocidad al leer la pregunta (trozos por segundo)”.
- Eje derecho: “milisegundos por cada trozo escrito”.

La nota al pie deja de ser solo la del JSON. Encima del gráfico, una frase fija con los dos números del modelo que esté seleccionado. El botón de modelo se queda, con una etiqueta: “Mismo experimento, otro modelo”. El modelo inicial pasa a Qwen3-Coder si el título de la tesis es Qwen; Nemotron queda a un clic, y la portada ya explicó por qué está. Si prefieres abrir en Nemotron porque el ×1,99 es más limpio, se dice en la portada y el botón arranca ahí. Recomendación: abrir en Qwen3-Coder para que título y primera curva coincidan, y citar el ×1,99 de Nemotron como comprobación.

Las dos tarjetas de abajo se reescriben así:

- Leer la pregunta usa sobre todo la capacidad de cálculo de la tarjeta. Por eso una pregunta más larga reparte mejor ese costo.
- Escribir cada trozo vuelve a traer los pesos del modelo desde la memoria. Alargar la pregunta no alivia eso.

“8 178 FLOP/byte” y “1,00 FLOP/byte” pasan a la segunda pulsación o a una línea pequeña. Si el jurado pregunta “¿cómo sabes que uno es cálculo y el otro es memoria?”, ahí sacas la intensidad aritmética. No hace falta para seguir la historia.

### 5. Actual 02 — Lo que ve quien pregunta

Título nuevo:

> Casi todo el tiempo hasta la primera palabra es el modelo abriéndose

Se baja el 94 % del titular. El titular es la afirmación que sí vale para los seis puntos. El 94 % queda en la nota, como el caso extremo, que es lo que el código ya calcula.

Leyenda:

- Carga del modelo.
- Lectura de la pregunta, medida en el servidor.
- Lo que sobra: red y programa cliente. En estos datos es casi nada (unos pocos milisegundos).

Frase de criterio, en voz alta: “A partir de aquí, una prueba solo es válida si separo la carga del tiempo de respuesta.”

### 6. Actual 03 — La prueba

Título nuevo:

> Si la culpa fuera del modelo, las dos series saltarían igual. No lo hacen.

Texto:

> La misma pregunta, cinco veces. La lectura que reporta el servidor casi no se mueve. El tiempo que mide quien pregunta sí. La dispersión viene de cuánto tarda en abrirse el modelo, no de la respuesta.

Ejes y leyenda en esas mismas palabras. El gráfico se conserva.

### 7. Actual 04 — Varias personas a la vez

Título nuevo:

> Con varias preguntas a la vez, lo normal aguanta y el peor caso se dispara

Texto:

> Modelo pequeño (Qwen3 de 600 millones de parámetros) en un pedazo de 5 GB de la A100. El tiempo típico entre palabras casi no cambia. Con una entrada larga y 4 solicitudes a la vez, el peor caso llega a 100 ms. Eso es la cola del programa que reparte el trabajo, no que el modelo se haya vuelto lento.

“Mediana”, “p99” e “ITL” se traducen en la leyenda: caja = casi todos los casos, línea = el caso típico, aspa = el peor caso observado. Si vas justo de tiempo, esta lámina se salta. Sigue en el archivo por si preguntan por concurrencia.

### 8. Actual 05 — El límite de la tarjeta

Título nuevo:

> Escribir la respuesta ya está contra el máximo de la tarjeta

Se conserva el gráfico del techo. Se le pone una frase de lectura, no solo el punto de equilibrio:

> Por debajo de la línea, manda la memoria. Por encima, manda el cálculo. Leer la pregunta cae del lado del cálculo. Escribir cada palabra cae del lado de la memoria. Las dos casillas naranjas salen de esa cuenta y no dependen de un modelo concreto.

Los 200,6 FLOP/byte se quedan como la cifra de la línea, con la traducción al lado.

El bloque de la derecha se dice así:

> Para Qwen3-8B medí 13,1 ms por cada trozo escrito. El mínimo físico, releyendo 15,3 GB a 1 555 GB/s, es 10,6 ms. Va al 80 % de ese techo. Aflojar parámetros no lo baja. Haría falta otra tarjeta o un modelo más liviano.

Los 17,07 ms y 37,19 ms de lectura (entrada de 128 y de 512) se quedan, con la etiqueta “tiempo de leer la pregunta”.

### 9. Actuales 06 y 07 — Una sola lámina

Título nuevo:

> El servidor previsto no llegó a responder. La causa es el laboratorio, y quedó medida.

Tres números, los que ya están:

- 13 a 26 minutos solo para abrir vLLM, porque el programa vive en un disco de red (NFS). El proceso que de verdad carga el modelo (EngineCore) paga esa espera otra vez.
- 35,8 minutos en el único intento en que los pesos llegaron a la GPU (28,1 GB). Los otros tres intentos no pasaron de 0 GB en la tarjeta.
- La ocupación del nodo, compartido con otros usuarios, osciló entre 37 y 333. Con 333, Ollama sí funcionó. Esa cifra no predice el éxito, pero sí explica que el mismo arranque tarde 13 minutos un día y 26 otro.

Una frase de consecuencia: “Por eso cada medición anota el nodo y su carga. Y por eso las conclusiones de las dos fases salen de Ollama, que sí respondió, no de un servidor que no arrancó.”

El gráfico de arranques se queda. El de carga del nodo se queda debajo o en la misma lámina si cabe; si no cabe en el proyector, la carga pasa a una pulsación (el mecanismo `data-paso` que ya existe). Se elimina la sensación de dos láminas de “esto falló”.

La copia del entorno (71 minutos, 1,2 GB de 12 GB, no terminó) y la copia de pesos (6,9 minutos, sí funciona) quedan en una línea: “Copiar los pesos a disco local sí es viable. Copiar todo el entorno, no.”

### 10. Actual 08 — Qué afirmo

Se reemplaza el tablero cerrado / parcial / falta por tres columnas con otro sentido:

**Puedo sostener con estas mediciones**

- Leer la pregunta y escribir la respuesta no comparten el mismo límite en esta A100.
- El tiempo que ve quien pregunta mezcla la apertura del modelo con la respuesta. Sin separarlas, la cifra engaña.
- En Qwen3-8B, escribir ya va cerca del máximo de memoria de la tarjeta (13,1 ms frente a 10,6 ms).

**Qué construí para poder medirlo**

- Entorno repetible, parche de glibc, banco instrumentado, piloto de calibración y el criterio de validez.

**Qué queda fuera de lo que hoy puedo afirmar**

- Campaña de Qwen3-14B en vLLM, todavía sin métricas de respuesta.
- Comparar el modelo en precisión alta (BF16) y comprimido (INT4).
- Una fórmula que prediga el tiempo, con su error (MAPE), y el prototipo del perfilador Qwen-A100.

La fecha del clúster se reescribe el día de la defensa con el estado real. Si para entonces la campaña ya corrió, esta columna cambia. Si no corrió, se dice en una frase: el acceso cierra el lunes 30 de noviembre y estas tres piezas no entran en lo que defiendo hoy. No se presenta como lista de tareas pendientes.

### 11. Nueva — Cierre

Una frase en pantalla, nada más:

> En esta A100, leer la pregunta todavía tiene margen. Escribir la respuesta ya está contra la memoria de la tarjeta. Y el tiempo que espera una persona, casi siempre, no es ninguna de las dos: es el modelo abriéndose.

Nombre, tutor, “preguntas”. Sin gráficos.

## Cómo se dice, sin cambiar el diseño

Se mantiene la fuente, los colores (morado de lectura, naranja de escritura), el modo diapositivas, las animaciones de entrada y los contadores. No se rediseña la pieza.

Cambios de interfaz, pequeños:

- Ejes, leyendas y notas de las funciones `gFases`, `gTtft`, `gDisp`, `gItl`, `gRoof`, `gArranques` y `gCarga`: solo las cadenas visibles.
- En cada gráfico, una frase de conclusión visible sin pasar el mouse. El tooltip se queda para el detalle.
- Modelos con nombre legible en los botones: “Qwen3-Coder 30B” y “Nemotron 30B”, no el identificador `qwen3-coder:30b`.

No se toca:

- El objeto `DATOS` y ningún número.
- Las escalas, las medianas y el cálculo del 94 % como caso extremo.
- `tesis-prefill-decode-Ureta-Granda-original.html`.
- `index.html`, salvo que quieras el título de la pestaña alineado con la portada nueva.

## Guion corto para las preguntas que van a hacer

Esto no va en una lámina. Lo dejo escrito para que lo ensayes. Si quieres, después lo meto como notas ocultas con la tecla N, en el mismo HTML.

- **¿Qué es un token?** Un trozo de palabra. “Universidad” puede ser una o dos piezas. Por eso no digo “palabras” cuando doy un número.
- **¿Por qué Nemotron si el título es Qwen?** Para ver si el patrón era del modelo o de la tarjeta. El patrón se repite. Las cifras de portada dicen cuál es cuál.
- **¿Qué es tuyo?** El montaje, el parche, el banco, el criterio de separar carga y respuesta, y la lectura de las mediciones. Ollama, vLLM y Qwen3 no los escribí yo.
- **¿Cinco repeticiones alcanzan?** Alcanzan para ver que la lectura del servidor casi no se mueve y que la dispersión está en la carga. No alcanzan para un intervalo de confianza fino. Si el documento pide más, se dice el número del documento.
- **¿El nodo compartido invalida esto?** Obliga a anotar la carga. No explica el patrón de las dos fases: ese patrón sale de cómo cada fase usa la tarjeta, y se ve en los dos modelos.
- **¿Por qué no está el perfilador ni el MAPE?** Porque el servidor de la campaña prevista no llegó a responder a tiempo. Lo que defiendo es lo que sí quedó medido. El error de una fórmula que todavía no existe no lo voy a inventar.

## Orden de trabajo, cuando apruebes

1. Reescribir portada y las 8 secciones en el HTML vigente.
2. Insertar las láminas 2, 3 y 11. Fundir 06 y 07 en una.
3. Traducir ejes, leyendas y notas. Dejar el término técnico entre paréntesis la primera vez.
4. Poner la frase de cada gráfico fuera del tooltip.
5. Ajustar el modelo inicial del selector según lo que confirmes.
6. Actualizar la frase del 30 de noviembre con el estado que me pases ese día.
7. Abrir el HTML en el navegador y recorrer las 11 láminas con flechas, comprobando que cada gráfico sigue dibujando y que no hay texto cortado en un portátil a 1366×768, que es el tamaño típico de un proyector de aula.

## Qué necesito que confirmes

1. Si el arco de 11 láminas te sirve, o si la defensa dura unos 10 minutos y prefieres dejar la lámina 7 como respaldo desde el principio.
2. Si la primera curva debe abrir en Qwen3-Coder (recomendado) o en Nemotron.
3. El texto literal de objetivo general y objetivos específicos del documento, para que la lámina 3 no diga algo distinto de lo que el jurado tiene impreso.
4. Si para el día de la defensa la campaña del 30 de noviembre ya tiene números, o si el cierre debe decir con claridad que eso queda fuera.

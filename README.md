# Una tarjeta gráfica, dos trabajos distintos

Presentación de defensa del trabajo de titulación **«Modelado experimental de las fases prefill y decode de Qwen3-8B y Qwen3-14B en NVIDIA A100-SXM4-40GB mediante vLLM»**.

- **Autor:** José Andrés Ureta Granda
- **Tutor:** Ing. Andrés Xavier Rubio Proaño
- **Universidad Indoamérica** · ITI-TFG-B26-0017

El trabajo mide cuánto tarda un modelo de lenguaje en procesar una pregunta (*prefill*) y en generar su respuesta (*decode*) en una NVIDIA A100 del clúster de CEDIA. Consistió en preparar e instrumentar las mediciones y analizar los resultados; no se entrenó ningún modelo.

## Ver la presentación

- En línea (GitHub Pages): `index.html` redirige a la presentación.
- Sin conexión: abrir `tesis-prefill-decode-Ureta-Granda.html` en el navegador. Las fuentes y la librería D3 están embebidas, así que no hace falta internet.

### Controles

| Tecla | Acción |
| --- | --- |
| `→` `Espacio` `Intro` `AvPág` | Siguiente paso; agotados los pasos, siguiente diapositiva |
| `←` `Retroceso` `RePág` | Paso anterior |
| `↓` / `↑` | Diapositiva entera siguiente / anterior (llega completa, para responder preguntas) |
| `Inicio` / `Fin` | Primera / última diapositiva |
| `N` | Notas del orador en una ventana aparte |
| `F` | Pantalla completa |
| `O` | Omitir la diapositiva opcional (06, concurrencia) para la versión de 10 minutos |

Cada diapositiva se revela en 2 a 4 pasos (`data-beat`); nada se mueve sin una pulsación. También funciona con clicker y deslizando en pantallas táctiles. `#n` en la URL abre la diapositiva `n`; `?corto` abre en modo corto. Con la preferencia del sistema «reducir movimiento», los pasos se mantienen y solo desaparecen las transiciones.

## Contenido (11 diapositivas, unos 15 minutos)

1. Portada
2. La pregunta: carga, lectura (prefill) y generación (decode)
3. Qué hice: entorno, instrumentación y mapa de modelos y programas
4. Dos comportamientos: la lectura mejora con preguntas largas; la generación casi no cambia
5. Lo que ve quien pregunta: la carga del modelo es entre el 67 % y el 94 % del TTFT
6. La prueba: cinco repeticiones por pregunta
7. Varias solicitudes a la vez (opcional)
8. El límite de la tarjeta: gráfico de techo (roofline) y Qwen3-8B
9. El laboratorio real: arranques de vLLM y ocupación del nodo
10. Qué puedo afirmar (tres afirmaciones con su medición) y qué queda fuera de lo demostrado
11. En una frase

## Datos

Todas las mediciones se leen del objeto `DATOS` embebido en el HTML (exportado de `datos_graficas.json`, generado el 20 de noviembre de 2026). Cada cifra indica el modelo y el programa del que sale:

- Nemotron 30B y Qwen3-Coder 30B con **Ollama**
- Qwen3-0.6B (piloto en partición MIG de 5 GB) y Qwen3-8B con **vLLM**

El techo de la tarjeta (10,56 ms por token; 200,6 FLOP/byte) es un cálculo a partir de las especificaciones de la A100, no una medición.

## Archivos

| Archivo | Descripción |
| --- | --- |
| `tesis-prefill-decode-Ureta-Granda.html` | Presentación vigente |
| `index.html` | Redirección para GitHub Pages |

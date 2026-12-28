---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-28
author: "Dario Ferrero"
---

# Qwen4-35B-A3B GSQ-RCO: a toda velocidad en local
![qwen4-ista-daslab.jpg](qwen4-ista-daslab.jpg)

*Hacer funcionar un modelo de 35 mil millones de parámetros en una tarjeta de 16 GB, a una velocidad casi triple respecto a la última prueba, es el tipo de promesa que merece una segunda mirada antes de convertirse en entusiasmo. En el [artículo anterior](https://aitalk.it/it/qwen4-35b-a3b) pusimos a prueba Qwen4-35B-A3B en la versión Q4_K_S de Unsloth, obteniendo una media de votos alrededor de 4,7 sobre 5 y unos 17 tokens por segundo en LM Studio. Votos excelentes, pero una experiencia de uso algo lenta, de esas en las que da tiempo a preparar el café mientras el modelo termina el párrafo.*

Ahora llega otro camino. [ISTA-DASLab](https://github.com/ist-daslab), el laboratorio del Institute of Science and Technology Austria conocido por sus trabajos sobre la compresión de modelos, ha publicado una [serie de cuantizaciones GSQ-RCO de Qwen4](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) que promete resultados cercanos al modelo original con un tamaño muy reducido. El modelo de Alibaba salió hace pocos días y el soporte en llama.cpp aún es reciente, así que todo lo que leerán debe tomarse como una fotografía de diciembre de 2026, no como un veredicto.

La pregunta es sencilla: si la calidad se mantiene y la velocidad se triplica, ¿cambia realmente algo? Elegí el corte IQ3_XXS, el más equilibrado entre los cuatro disponibles, y repetí la misma batería de pruebas de Unsloth, con los mismos prompts y las mismas configuraciones, para una comparación directa. Una aclaración necesaria desde ya: GSQ-RCO solo existe hasta 3,50 bits por peso (IQ3_S). No hay cortes Q4, Q5 ni Q6, y quien busque más precisión debe recurrir a otras cuantizaciones, que no tienen la optimización por tensor de la que hablaremos.

## El banco de pruebas

El laboratorio es el de siempre: Ryzen 7 7700, 32 GB de RAM DDR5 y una Radeon RX 9060 XT con 16 GB de VRAM. Los detalles están en la [primera entrega de la serie](https://aitalk.it/it/qwen3.5-locale-puntata1). Para las pruebas en chat usé LM Studio, mientras que para la prueba práctica con el agente Pi usé llama.cpp.

En LM Studio el contexto es de 30.945 tokens, con los 41 niveles completos en la GPU, 8 hilos, batch de 2048 y 512, y 8 expertos activos de 256. La caché de valores y el nivel de razonamiento se mantuvieron en los valores predeterminados, idénticos para Unsloth y para GSQ-RCO, porque una comparación honesta cambia una sola cosa cada vez. En llama.cpp el contexto sube a 200.192 tokens, con la opción `--jinja` para la llamada de herramientas. Dejé desactivada la predicción multi-token (MTP), que hace adivinar al modelo más palabras a la vez para luego verificarlas. En mi sistema, el costo de lectura del prompt anulaba la ventaja. El archivo se descargó el 12 de diciembre, así que ya contiene el nivel MTP actualizado por los autores el día 7.

*Nota técnica: el modelo se compone de dos archivos. El segundo es una tabla de 20 mil millones de parámetros, la "n-gram", que el sistema consulta fila a fila desde el disco sin ocupar VRAM. Se descarga aparte y se renombra como segundo archivo del modelo (Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002). Yo usé la versión Q8_0 de 21,76 GB. La tarjeta oficial recomienda la de BF16 de 40,96 GB, con la que se miden todos sus resultados, y declara no haber probado la primera.*

## Bits donde hacen falta

Cuantizar significa reducir la precisión con la que están escritos los números que componen un modelo, para que ocupe menos memoria. El método clásico es uniforme: el mismo número de bits para todos, como comprimir todas las fotos de un álbum a la misma calidad. ISTA-DASLab razonó de forma distinta, y el resultado nace de dos investigaciones separadas.

La primera, [GSQ](https://arxiv.org/abs/2604.18556), enseña a cada grupo de pesos qué rejilla de valores usar para perder lo mínimo posible. La segunda, [RCO](https://arxiv.org/abs/2605.00649), es una especie de jefe de obra con un presupuesto fijo de bits que repartir: decide qué tipo de cuantización asignar a cada tensor, midiendo el efecto en la tarea final. Donde una estructura sostiene el peso del modelo, recibe más bits; donde es redundante, recibe menos. En el corte IQ3_XXS, los 3,25 bits son una media. Las partes densas, como la atención, usan formatos de 4 a 6 bits, mientras que los 256 expertos por nivel bajan mucho más, con una clara prevalencia de IQ3_S en las proyecciones de salida. El nombre del corte es por tanto una etiqueta de perfil, no una descripción.

Qwen4-35B-A3B es una mezcla de expertos: 35 mil millones de parámetros totales, pero solo 3 mil millones activos por cada token, porque cada capa elige 8 expertos de 256 más uno compartido. La atención es híbrida, con 30 capas lineales y 10 de atención dispersa, y el contexto nativo llega a un millón de tokens. A estos 35 mil millones se suma la tabla de 20 mil millones mencionada antes. El modelo lee texto e imágenes (necesita un archivo separado de 0,90 GB, el proyector visual) y admite la llamada de herramientas con un modelo de chat dedicado.

Los números declarados por los autores son notables, siempre que se lean con prudencia. IQ3_XXS marca 95,00 en AIME25 frente a 95,33 del modelo original, 87,54 frente a 88,72 en GPQA-Diamond, 71,24 frente a 70,86 en LiveCodeBench, 62,9 frente a 61,8 en Terminal-Bench y 63,7 frente a 62,8 en DeepSWE. La media de las cinco tareas es 76,08 frente a 75,91, es decir el 100,2%. Pero dos resultados de cinco están ligeramente por debajo, y los mismos autores admiten que las diferencias están dentro del ruido estadístico: el error estándar es de unos dos puntos en AIME y GPQA, y dos pruebas se ejecutaron con una sola semilla. Todos los puntajes se miden además al máximo nivel de razonamiento. Decir que "supera al original" sería incorrecto, mientras que "lo iguala dentro del margen de error" es correcto y sorprendentemente suficiente.
![tabella2.jpg](tabella2.jpg)
[Imagen tomada de la tarjeta oficial en huggingface](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

## Catorce pruebas, una comparación

Para las pruebas seguí el esquema de las otras entregas, repitiendo la misma batería en ambos modelos. Las pruebas son doce, más una verificación guiada (3b) y una versión práctica de la herramienta (11b). La velocidad de Unsloth es siempre de unos 17 tokens por segundo, así que cada vez GSQ-RCO resulta casi tres veces más rápida; no lo repetiré en cada párrafo.

**Razonamiento científico, 5/5 a 50,1 t/s.** Pedí que explicara la ruptura de la simetría electrodébil, el papel del campo de Higgs y por qué el fotón permanece sin masa. La respuesta es técnicamente impecable: grupo de gauge correcto, valor esperado de 246 GeV, masas de W y Z, ángulo de Weinberg, bosones de Goldstone, conteo de grados de libertad. Calidad idéntica a la de Unsloth.

**Multimodalidad, 5/5 a 51,76 t/s.** Una tabla Excel fotografiada mal. Leyó título, hojas y columnas, reportó valores exactos (facturación 1.796.342 euros, 310 pedidos y en diciembre de 2018, −51.931 euros) e identificó estacionalidad y relación inversa entre pedidos y valor medio. A la par de Unsloth.

**Código, ciclo máximo en un grafo, 4/5 a 49,78 t/s.** Solución ambiciosa pero con bugs: poda equivocada y funciones incompletas, exactamente como su rival.

**Autocorrección guiada, 4,5/5 a 49,14 t/s.** Releyó el código, reconoció los cinco problemas y encontró otros cuatro, entre ellos una intersección ineficiente y un ciclo inútil. Mismo voto de Unsloth, con más defectos identificados.

**Planificación multilingüe, 4/5 a 50,78 t/s.** Cinco días en Japón para un cliente francés, con una sección en italiano. Itinerario detallado y francés correcto, con deslizamientos como "mercado externo" y "spectacular". La parte italiana está más cuidada que la de Unsloth.

**Contexto largo, 5/5 a 49,53 t/s.** Un PDF de 240 páginas y una pregunta sobre generación de video. Indicó las páginas 126 y 127, la sección 2.3, las figuras 2.3.11 y 2.3.12 y los porcentajes, con más detalles que la competidora a voto igualado.

**Razonamiento espacial, 4/5 a 52,22 t/s.** Una habitación desordenada para describir y ordenar. Más detallada (dosel, edredón, puerta abierta), con una estrategia motivada y sin errores lingüísticos, a diferencia de Unsloth.
![test.jpg](test.jpg)


**Agente multi-paso, 5/5 a 49,69 t/s.** Planificar una web app para los gastos familiares. Ocho sprints contra siete, puntos críticos específicos para Italia, identificador familiar para multiusuario, datos de prueba para los bancos italianos.

**Conversación larga, 4,75/5 a unos 49,5 t/s.** Cuatro turnos sobre stack, WebSocket frente a polling, esquema de base de datos y escalabilidad. Memoria perfecta y una excelente sección sobre lo que no hace falta (microservicios, Kubernetes, Kafka), pero errores de codificación en el primer turno y una elección menos nítida en el segundo. Aquí pierde algo frente a Unsloth, que sacó un 5.

**Planificador estratégico, 5/5 a 50,28 t/s.** Un CEO con 10 millones de dólares contra un competidor agresivo. Presupuestos específicos, sección "qué no hacer" y seis semestres, pero más erratas, deslizamientos en inglés y un error de codificación.

**Analista de datos abstracto, 5/5 a 52,79 t/s.** Tres afirmaciones contradictorias sobre Blorpi, Zippy y Quark. Formalizó con conjuntos, identificó la paradoja y construyó un modelo concreto. Dos palabras inglesas fuera de lugar.

**Llamada de herramientas teórica, 5/5 a 50,61 t/s.** Actualizar un archivo de dependencias, verificarlo y lanzar la instalación diagnosticando los errores. Más rica que la de Unsloth, con diagrama de dependencias, tabla de errores y verificación final.

**Llamada de herramientas práctica, 5/5 a unos 50 t/s.** Con el agente Pi y llama.cpp, la misma petición en serio. Leyó, modificó y verificó el archivo, y cuando la instalación falló por una versión antigua de pandas incompatible con Python 3.14 diagnosticó el problema, restauró el entorno y propuso dos soluciones. Más comandos de diagnóstico que su rival.

**Programación avanzada, 5/5 a 52,15 t/s.** Reconoció la ausencia de bugs lógicos, señaló el estilo no idiomático, reescribió con una comprensión de lista y escribió seis pruebas sensatas con tabla de verificación.

Las dos series de votos son prácticamente indistinguibles: GSQ-RCO cierra en 4,73, y sobre la misma escala de votos la de Unsloth no se queda por debajo. Donde GSQ-RCO es mejor lo es por riqueza de detalles, no por voto.

*Prueba extra, bilingüe, 48,84 t/s.* El mismo itinerario japonés en inglés y en italiano produjo 4 errores en la versión inglesa y 8 en la italiana. Los deslizamientos, por tanto, no afectan solo al italiano. La de Unsloth tenía menos, lo que hace pensar en un efecto de la cuantización más agresiva, pero la hipótesis sigue siendo tal.
![tabella1.jpg](tabella1.jpg)

Media 4,73 sobre 5. Velocidad media en LM Studio unos 50,5 t/s. En llama.cpp con Pi, traduciendo un artículo largo con contexto de 200.000 tokens, unos 31,5 t/s. También en LM Studio unos 56 t/s con la caché de valores en formato q8 (una prueba aparte, no la condición de las catorce del test) y picos de 70 t/s en pruebas individuales.

## Velocidad: ¿mérito de quién?

El factor tres es real, pero atribuirlo todo a la cuantización sería un error. En mi sistema GSQ-RCO usa 14,03 GB de VRAM y cabe casi entera en la tarjeta. La Q4_K_S de Unsloth tiene un archivo total de casi 35 GB, pero una parte es la tabla n-gram, que permanece en disco. Los pesos que realmente terminan en la tarjeta son, según mi estimación y no medición, alrededor de 20 GB, demasiados para los 16 disponibles. Durante la generación, Windows mostraba los 16 GB de memoria dedicada llenos y 10 GB de memoria compartida, es decir RAM del sistema alcanzada a través del bus PCIe, mucho más lenta que la VRAM. Con un modelo que lee pesos en cada token, esto basta para explicar gran parte de la diferencia. La lección útil, para quien tiene 16 GB, es que lo que marca la diferencia es entrar o no en la tarjeta.

Está también la tesis del "límite de software", que los autores sugieren y que en parte se sostiene. En tarjetas NVIDIA, [Strata](https://github.com/Niko1221/Strata) alcanza [104 t/s en una RTX 4070 frente a los 46,5 de llama.cpp](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d), y en un [experimento en una RTX 3090](https://01.me/en/2026/12/qwen4-rtx3090-300-tokens/) con MTP se llega a unos 300 t/s frente a los 110-134 de llama.cpp. Son cifras obtenidas con otro hardware y otros archivos, por lo que no son comparables con las mías. Strata, además, para la tarjeta oficial funciona en una sola GPU NVIDIA, y la mía es AMD. No puedo por tanto prometer que el mismo camino esté abierto a quien tiene una Radeon. También pesan el ancho de banda de memoria de la tarjeta y la madurez del backend, dos factores que ninguna cuantización resuelve. Italo Calvino dedicó a la rapidez una de sus *Lecciones americanas* y la acompañó con el lema *festina lente*: apresurarse con lentitud. Vale también aquí, porque la velocidad sirve de poco si se paga con la precisión, y MTP sigue siendo una promesa para más adelante.
![tabella-confronto.jpg](tabella-confronto.jpg)

## A quién sirve de verdad

Quien tiene 16 GB de VRAM y quiere un asistente rápido para programar, planificar, analizar documentos o imágenes encontrará en esta versión la elección más sensata hoy. Convence en las tareas con herramientas, que son su terreno natural, y en la riqueza de las respuestas. Quien trabaja mucho en italiano, o quien depende de código teórico sin defectos, deberá releer con atención: los deslizamientos en inglés, las erratas y los errores de codificación son más frecuentes, y la verbosidad puede volverse agotadora. Para quien tiene menos de 16 GB se puede probar el traslado de los expertos a la RAM, aceptando una ralentización del rendimiento.

Conviene relativizar algunas afirmaciones. "Funciona en el portátil" es verdad solo en teoría: hacen falta una tarjeta de 16 GB y unos 37 GB de espacio para los archivos del modelo, más la tabla n-gram en un disco rápido. "Rendimiento igual al modelo original" es verdad dentro de la incertidumbre de las medidas, no más. Y la receta de Unsloth sigue siendo la mejor elección si la precisión lingüística importa más que la velocidad.

El punto más interesante, sin embargo, concierne al futuro: la cuantización guiada por datos, que reparte los bits donde hacen falta, parece un método más sólido que la compresión uniforme. Resta por entender si la velocidad es mérito suyo o de una tarjeta que finalmente no tiene que pedir ayuda a la RAM.
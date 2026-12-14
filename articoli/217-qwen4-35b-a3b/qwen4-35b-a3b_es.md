---
tags: ["Generative AI", "Training", "Applications"]
date: 2026-12-14
author: "Dario Ferrero"
---

# Qwen4-35B-A3B en local: bien, pero no muy bien
![qwen4-35b-a3b.jpg](qwen4-35b-a3b.jpg)

*Alibaba tiene la costumbre de bautizar sus modelos con siglas que parecen matrículas de coche, y Qwen4-35B-A3B no es una excepción. Detrás de esos caracteres hay, sin embargo, una promesa precisa: un modelo descargable y gratuito que, con solo tres mil millones de parámetros activos por cada palabra generada, aspira a convertirse en el asistente todoterreno de quienes no poseen un centro de datos. Publicado a principios de diciembre de 2026 con licencia Apache 2.0, por lo tanto libre también para uso comercial, [la ficha oficial en Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) lo presenta como el primer modelo abierto de la nueva familia Qwen4.*

Nace de la misma arquitectura que Qwen4-Max, el hermano mayor que Alibaba, en cambio, mantiene bajo llave. Ofrece un contexto nativo de un millón de tokens, lee imágenes y vídeos, y tiene una vocación declarada por las tareas agénticas, aquellas en las que el modelo no se limita a responder sino que usa herramientas, modifica archivos, lanza comandos y corrige el rumbo cuando algo sale mal.

A completar el cuadro se encargó Artificial Analysis, la empresa que mide los modelos con un índice propio e independiente. Según lo [reportado por Trending Topics](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/), con 25 puntos Qwen4-35B-A3B es el modelo más inteligente por debajo de los 150 mil millones de parámetros, cinco cuerpos por delante de [Inkling 2 Mini](https://aitalk.it/it/inkling-2-mini), la propuesta con la que Thinking Machines había demostrado que un modelo serio puede funcionar en un portátil. Titulares de este tipo hacen ruido, pero siguen siendo números recogidos por otros, en máquinas que no son la mía.

A mí me interesa otra pregunta, más terrenal: qué queda de una promesa así cuando el modelo se sienta en un PC de gama media y se le pide que trabaje. El método es el de la [primera entrega de la serie](https://aitalk.it/it/qwen3.5-locale-puntata1.html): una prueba personal, no científica, con prompts míos y notas mías, el juicio de un usuario exigente más que la sentencia de un benchmark.

## El banco de pruebas

El laboratorio es el de siempre, y para los detalles remito a la entrega inaugural: un AMD Ryzen 7700, 32 GB de RAM DDR5 y una Radeon RX 9060 XT con 16 GB de memoria de vídeo. Una configuración que muchos aficionados reconocerán como propia, lejos del hardware de laboratorio y cerca de lo que se encuentra en las casas. Para las pruebas en el chat usé LM Studio, con contexto de 25.000 tokens, las 41 capas del modelo en la GPU, ocho hilos y batch 2048/512. Para la prueba práctica con las herramientas usé en cambio llama.cpp, con el contexto elevado a 200.192 tokens y la opción que habilita los modelos de chat para el tool calling, de nuevo con todas las capas en la tarjeta gráfica. Pi Agent hacía de director de la sesión.

La elección de la cuantización merece una explicación. Cuantizar significa comprimir los pesos del modelo usando menos bits para cada uno, como guardar una fotografía en JPEG a calidad más baja: el archivo se vuelve manejable, algún detalle se pierde. Usé la Q4_K_S, 34,8 GB, la más comprimida de la serie Q4, porque era la que me permitía tener velocidades de uso cotidiano. Es, por tanto, una prueba de supervivencia en mi equipo, no una medida del potencial máximo del modelo. No descarto que con Q5_K_M o Q6_K algunos defectos que veremos se atenúen, pero no he podido verificarlo.

## Pequeño por fuera, enorme por dentro

La sigla hay que descifrarla. Ese 35B son los 35 mil millones de parámetros del corazón del modelo, ese A3B recuerda que solo trabajan tres a la vez. Se trata de una arquitectura Mixture of Experts, que imagino como el reparto de voces interiores de *Disco Elysium*, el videojuego en el que cada habilidad del protagonista toma la palabra con su propia personalidad. Aquí los personajes son 256 expertos, y por cada palabra se consultan ocho más uno compartido, mientras los demás permanecen callados. El modelo sabe muchísimo, pero pone en juego una fracción, y esto explica por qué una criatura de 35 mil millones logra producir texto a una velocidad que un modelo denso de igual tamaño ni sueña.

Está luego la cuestión de la atención, el mecanismo con el que un modelo decide a qué partes del texto prestar oído. La clásica se vuelve onerosa cuando el texto se alarga, y por eso Qwen4 alterna dos estrategias: tres bloques de atención lineal, que mantienen un resumen siempre actualizado de lo que se ha leído, y uno de atención dispersa, que consulta solo los pasajes más relevantes. Es como leer una novela llevando un cuaderno de notas y, de vez en cuando, hojeando las páginas marcadas. El resultado declarado es una memoria de trabajo mucho más ligera, que hace realista ese millón de tokens de contexto, 1.048.576 para ser precisos.

El detalle más curioso está, sin embargo, escondido en la ficha técnica. El modelo tiene unos 57 mil millones de parámetros totales, porque a los 35 del núcleo se suman 20 mil millones de una gigantesca tabla de embeddings, una especie de diccionario de pares y tríos de tokens de diez millones de entradas, y 2 mil millones dedicados a predecir varias palabras por adelantado. Una biblioteca que recuerda a la de Borges, pero ordenada, con cada secuencia en su estante. Según Trending Topics esta tabla no tiene que estar entera en memoria y puede leerse desde el disco, y es la razón por la que la versión de 4 bits funciona incluso en un Mac de 32 GB. Para mí explica también por qué 34,8 GB de archivo logran convivir con 32 GB de RAM y 16 de VRAM.

En el frente de la visión, la ficha describe un modelo con codificador visual integrado. En la versión GGUF que usé hace falta, sin embargo, también el archivo mmproj, el componente adicional que permite a llama.cpp y LM Studio mirar las imágenes. Nada dramático, pero quien espere un único archivo que cargar haría bien en comprobarlo. En cuanto a la licencia, Apache 2.0 significa que empresas y desarrolladores pueden descargar, modificar y revender el trabajo sin pedir permiso.

Sobre los benchmarks declarados prefiero ser prudente. La puntuación de 25 de Artificial Analysis está confirmada por la fuente independiente, mientras que en Terminal-Bench, que mide el trabajo desde la línea de comandos, el modelo resuelve el 21,2 por ciento de las tareas frente al 47,5 del hermano mayor Qwen4-Max, que en el índice general llega a 43. Las comparaciones con Qwen3.8-27B y con el más grande Qwen3.8-Flash-Next, citadas en las comunicaciones oficiales, vienen de los mismos autores: hay que leerlas como declaraciones de intenciones, no como verdades definitivas.

## Doce pruebas sobre el terreno

La batería se compone de doce pruebas. Las diez primeras son las estándar de la serie, ya usadas para todos los demás modelos probados aquí en AiTalk. He añadido dos para la ocasión: el tool calling práctico con Pi Agent y un ejercicio de programación avanzada, más una variante de autocorrección guiada sobre el código que el modelo había escrito.

### Ciencia y ojos

El primer obstáculo es siempre el mismo: explicar el mecanismo de Higgs, la ruptura de la simetría electrodébil, el modo en que W y Z adquieren masa mientras el fotón permanece ligero. Qwen4 respondió con una explicación técnicamente impecable, fórmulas escritas sin mácula, grupo de gauge correcto, valor esperado de 246 GeV, bosones de Goldstone incluidos, recuento de grados de libertad exacto. Un poco prolija, pero la prolijidad tenía una función. **Nota: 5/5**, 17,3 tokens por segundo.

La segunda prueba es la lectura de una imagen de baja calidad con una tabla Excel de ventas. El modelo extrajo la estructura, los valores exactos (facturación de 1.796.342 euros, 310 pedidos, un diciembre de 2018 en descenso de 51.931 euros, equivalente a menos 31 por ciento) y leyó las tendencias: estacionalidad, volatilidad, relación inversa entre número de pedidos y valor medio. También señaló, honestamente, la discrepancia entre los indicadores y el acumulado. Respuesta larguísima, pero lectura precisa incluso en una imagen pésima. **Nota: 5/5**, 17,44 tokens por segundo.

### Código y autocorrección

El banco de pruebas clásico: encontrar en Python el ciclo de longitud máxima en un grafo no dirigido, explicando la complejidad. Qwen4 produjo una solución ambiciosa, con descomposición en componentes biconexas, poda basada en el diámetro y seis casos de prueba. Es también, por desgracia, el punto en el que el modelo resbala. La función que debería calcular el diámetro no lo hace, la ordenación greedy y la memoización están descritas en los comentarios pero no implementadas, y la poda es matemáticamente errónea hasta el punto de poder descartar la solución óptima. Un código sofisticado en apariencia y frágil en la sustancia, con una documentación que promete más de lo que el código cumple. **Nota: 4/5**, 17,20 tokens por segundo.

Le pedí entonces que releyera su propio trabajo con ojo crítico. El modelo identificó los cinco problemas que yo había notado, descubrió otros cuatro que se me habían escapado, entre ellos la gestión de componentes con un solo vértice, y los corrigió uno a uno con explicaciones detalladas. Una excelente capacidad de revisión, pero solicitada: por sí solo, esos errores no los había visto. **Nota: 4,5/5**, 17,2 tokens por segundo.

### Idiomas y habitaciones

La cuarta prueba pedía un viaje de cinco días por Japón para un cliente francés, itinerario en francés y sección en italiano. Aquí Qwen4 mostró su lado más frágil y más divertido. El itinerario es riquísimo, con Senso-ji, Kinkaku-ji, Fushimi Inari, el mercado de Nishiki, Gion, y una retahíla de comida callejera del taiyaki al takoyaki. La sección italiana es la mejor de la serie, con consejos sobre ingredientes japoneses y paralelismos con nuestra cocina. El francés, sin embargo, está salpicado de palabras inglesas que se cuelan entre las líneas, un "many market stalls" y un "ce itinerary" que chirrían como una desafinación. **Nota: 4/5**, 16,99 tokens por segundo.

La sexta prueba, con la fotografía de una habitación desordenada que describir y ordenar, confirmó la tendencia. La descripción es fluida y la estrategia (ropa, cama, escritorio, cables) es lógica y motivada, pero el italiano se mancha de "objects sparsi ovunque" y de un "immediately" fuera de lugar, mientras faltan algunos detalles como la moqueta y las tijeras. Un modelo capaz de ver bien y de organizar bien, pero que en el paso a la palabra escrita deja escapar el inglés, como un intérprete cansado al final del día. **Nota: 4/5**, 17,47 tokens por segundo.

### Contexto largo y memoria

Con la prueba del PDF de 240 páginas la cuantización y los 25.000 tokens de contexto en LM Studio dieron buena prueba de sí, con la misma configuración usada con todos los demás modelos de la serie. A la petición de localizar la información sobre el crecimiento de la generación de vídeo, Qwen4 indicó las páginas 126 y 127, la sección "The Rise of Video Generation", el capítulo sobre las prestaciones técnicas, las figuras 2.3.11 y 2.3.12 y los modelos principales, de Google Veo a Sora, pasando por Runway, Luma y Kuaishou. **Nota: 5/5**, 17,06 tokens por segundo.

### Planificar

En las pruebas de planificación el modelo da lo mejor de sí. Para la web app de gastos familiares construyó un monorepo con todas las carpetas y archivos correctos, propuso un stack con alternativas motivadas, dibujó un esquema Prisma completo con cinco modelos, y distribuyó el trabajo en siete sprints con entregas y puntos críticos: los formatos CSV a la italiana, la gestión de Puppeteer, la entregabilidad de los correos. **Nota: 5/5**, 17,09 tokens por segundo.

En la conversación larga de cuatro turnos sobre una app de gestión de tareas mantuvo memoria y coherencia perfectas. Eligió con decisión los WebSocket, justificó la elección con un análisis cuantitativo, diseñó un esquema de base de datos con seis tablas y trece índices y razonó sobre la escalabilidad a diez mil usuarios, indicando con inteligencia también "qué no hace falta": nada de microservicios, nada de Kubernetes, nada de Kafka. **Nota: 5/5**, unos 17,2 tokens por segundo.

En el plan estratégico trienal como CEO de una startup con 10 millones de financiación produjo seis semestres con presupuesto, métricas (churn por debajo del 2 por ciento, relación entre valor y coste del cliente por encima de 4 a 1) y estimaciones de plantilla de 30 a 70-75 personas. Algún tropiezo lingüístico ("inability to convertire", "OSSessione") baja la calidad de un plan por lo demás excelente. **Nota: 5/5**, 17,25 tokens por segundo.

La prueba sobre la paradoja de Blorpi, Zippy y Quark, tres afirmaciones aparentemente contradictorias, obtuvo una formalización rigurosa en lógica de predicados, una tabla con tres opciones de corrección y una elección bien motivada. **Nota: 5/5**, 17,52 tokens por segundo.

### Manos sobre el teclado

La prueba que de verdad cuenta es la agéntica. En una sesión con Pi Agent y llama.cpp pedí llevar requests a la última versión en requirements.txt, verificar el archivo y ejecutar la instalación. Qwen4 usó las herramientas en el orden correcto, leyendo, ejecutando comandos y modificando el archivo, pasando de requests 2.25.0 a la 2.34.2. Cuando pip install se bloqueó en pandas 1.3.0, el modelo hizo un diagnóstico impecable: Python 3.14 frente a librerías de 2021, efectos en cadena sobre flask, sqlalchemy y numpy, y tres soluciones concretas (actualizar los pins, crear un entorno virtual con Python 3.12, relajar las versiones). Es la capacidad que un agente debe tener: no saberlo todo, sino saber qué hacer cuando las cosas van mal. Y con llama.cpp y 200.000 tokens de contexto la velocidad subió a unos 22,3 tokens por segundo. **Nota: 5/5.**

El último ejercicio, un código Python que analizar, corregir y refactorizar con las list comprehensions, confirmó la solidez. Qwen4 reconoció que no había bugs lógicos, señaló el estilo poco pitónico, propuso un refactoring correcto con documentación y escribió seis pruebas significativas, incluido el caso de los números negativos. **Nota: 5/5**, 17,43 tokens por segundo.

## El panorama general
![tabella1.jpg](tabella1.jpg)

La media global es de 4,73 sobre 5. En LM Studio con contexto de 25.000 tokens la velocidad se estabilizó en unos 17,2 tokens por segundo, mientras que llama.cpp con 200.000 tokens llegó a unos 22,3.

## Hype, realidad y límites

La comparación entre la promesa y la práctica produce un balance con más matices que un titular. La parte verdadera es que el agentic coding es el punto fuerte: la sesión con Pi Agent mostró un modelo capaz de orquestar herramientas, gestionar dependencias y diagnosticar errores reales, y lo hizo mejor de lo que escribió el código teórico del ciclo máximo. Verdadera es también la multimodalidad, con una lectura de imágenes precisa incluso en material deficiente, y verdadera es la planificación, más detallada y estratégica que la de otros modelos probados en la serie.

Los ingredientes del hype son, en cambio, tres. El primero es la idea de que el modelo compite con los más grandes: ocurre en el trabajo agéntico y en la visión, mucho menos en las lenguas, donde los deslices al inglés son sistemáticos, y en el código teórico, donde los bugs fueron graves. El segundo es la fórmula "funciona en tu portátil", verdadera pero con muchas condiciones: con 32 GB de RAM y una GPU de 16 GB la Q4_K_S ya está al límite, y sin esa tarjeta todo se vuelve lento. El tercero es el millón de tokens de contexto: existe sobre el papel, pero para aprovecharlo hace falta una memoria que mi PC no tiene, y por eso he trabajado a 25.000 tokens en LM Studio y a 200.000 en llama.cpp.

Para mantener la mirada crítica ayudan también las voces de quienes miden desde fuera. La propia Artificial Analysis, al dar al modelo el primado de su clase, lo describe como lento por tarea y muy prolijo: 14,3 minutos de media por cada tarea de su índice frente a una mediana de 5,3, y unos 175 millones de tokens producidos para completar toda la batería, casi el doble de lo normal. Es una medida distinta de la velocidad de un chat, porque se refiere a sesiones agénticas largas, pero cuenta el mismo carácter que he visto yo: un modelo que escribe mucho. El equipo de Qwen admite por lo demás que bajar el esfuerzo de razonamiento no garantiza terminar antes, porque un análisis insuficiente puede llevar a más intentos y a más errores.

Quién gana y quién pierde con este lanzamiento depende de la perspectiva. Gana Alibaba, que con un modelo pequeño y abierto se granjea la simpatía de la comunidad y alimenta un ecosistema en torno a su arquitectura mientras mantiene cerrado el flagship. Ganan los desarrolladores y las pequeñas empresas que quieren un asistente agéntico sin enviar sus datos a un proveedor, siempre que tengan el hardware. Pierden, al menos a corto plazo, los proveedores de modelos compactos de pago, cuya ventaja estaba en la comodidad y el precio: cuando una alternativa descargable gratuitamente se acerca a sus prestaciones, justificar una suscripción se vuelve más penoso. Pierde también quien tiene un PC modesto y esperaba el salto de calidad, porque los mejores modelos siguen pidiendo una memoria que no todos poseen. Para quien en cambio hace las cuentas, la API de Alibaba cuesta 0,06 dólares por millón de tokens de entrada y 0,36 de salida, cifras que ponen en duda la conveniencia económica de lo local cuando la única ventaja es el precio. Llegados a ese punto la elección ya no es económica sino de principio: privacidad, control, independencia.

Quedan preguntas abiertas que las pruebas de un solo usuario no pueden cerrar. ¿Cuánto de esos defectos lingüísticos depende de la compresión y cuánto del modelo? ¿Cuánto durará la generosidad de Alibaba al liberar pesos, si el flagship permanece cerrado? ¿Y cuál será el juicio de la comunidad cuando lleguen las pruebas independientes sobre las versiones de mayor precisión? Según el boletín AlphaSignal, citado por Trending Topics, Alibaba habría presentado ya en primicia también un Qwen4-27B denso: señal de que la obra sigue abierta.
![tabella2.jpg](tabella2.jpg)

## Para quién es realmente

Qwen4-35B-A3B no es un asistente generalista. No es un pequeño GPT de bolsillo, y no es el modelo que confiar a quien quiera un italiano impecable o un código teórico sin errores. Hay que usarlo por lo que es: un especialista potente, innovador y prolijo, con debilidad por las sesiones largas y por el trabajo con herramientas.

Sacarán provecho sobre todo quienes desarrollan y buscan un agente local capaz de usar herramientas y corregirse, quizá en una máquina similar a la mía, con una GPU de 16 GB o más. Sacarán provecho quienes quieren la visión en un solo modelo y aprecian respuestas detalladas y estructuradas sobre planificación, esquemas de bases de datos o análisis lógico. Harán bien en mirar a otro lado, en cambio, quienes tienen menos de 16 GB de VRAM, quienes buscan un italiano sin mácula y quienes aman la concisión, porque Qwen4 es un modelo al que le encanta hablar.

La metáfora que me queda en la cabeza es la de un coche deportivo con un motor potente y un cambio algo áspero: rápido, sofisticado en la arquitectura, con algún tirón. En el trabajo agéntico da lo mejor, mientras que en la escritura en italiano el cambio se nota. Quien tenga más VRAM que mi PC hará bien en probar las versiones Q5_K_M o Q6_K para entender cuánto de esos defectos es culpa de la compresión. Quien busque un aliado para el agentic coding en hardware doméstico, con llama.cpp y un contexto adecuado, encontrará en Qwen4 un compañero de trabajo capaz, siempre que no le pida escribir la carta de cumpleaños a la abuela.

---

*Nota técnica: las pruebas son personales y no científicas, realizadas con el método de la primera entrega. Los datos sobre los benchmarks oficiales provienen de la ficha del modelo y de las fuentes citadas; los resultados con otras cuantizaciones y otro hardware pueden diferir.*

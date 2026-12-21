---
tags: ["Business", "Generative AI", "Applications"]
date: 2026-12-21
author: "Dario Ferrero"
---

# Orquestación de IA: Bending Spoons hace las cuentas
![bending-spoons-costo-pull-request.jpg](bending-spoons-costo-pull-request.jpg)

*El comunicado del tercer trimestre contiene dos cifras para ingenieros que dicen más que muchos discursos sobre la IA: la ventaja no está en el modelo elegido, sino en el sistema que lo gobierna. Pero hay que leerlas con atención, porque muestran una dirección y no todo el panorama.*

Casi todo el crecimiento de Bending Spoons se ha comprado, y el [comunicado sobre el tercer trimestre de 2026](https://www.businesswire.com/news/home/20261119644909/en/Bending-Spoons-Announces-Q3-2026-Results) lo admite sin rodeos. Los ingresos suben a 780 millones de dólares, un 125% más que el año anterior, pero el crecimiento orgánico se detiene en el 3%. El resto lo aportaron las empresas adquiridas en los últimos doce meses: Airtable, AOL, Eventbrite, Harvest, MileIQ, Tractive y Vimeo. Más que una historia de crecimiento clásica, es una máquina que compra negocios maduros y los pone a punto.

En el mismo documento, sin embargo, aparecen dos líneas que tienen poco que ver con las finanzas y muchísimo con la ingeniería: las pull requests por ingeniero y el coste de inferencia por cada una. Son las líneas que me interesan, porque dan cifras reales a una tesis que había esbozado en los últimos meses. La pregunta que sostiene estas páginas es sencilla: si el crecimiento se compra, ¿de dónde viene la ventaja? La empresa responde que viene de la forma en que usa la IA para transformar lo que compra, y esa forma, al menos en parte, puede leerse en las cifras.

## La cifra que no estaba

Una pull request es la propuesta formal de añadir, modificar o eliminar código en un repositorio compartido, la unidad de trabajo diaria de cualquier equipo de desarrollo. Según el comunicado, desde principios de 2026 las pull requests por ingeniero de software se han más que cuadruplicado, mientras que el coste de inferencia por pull request se ha reducido aproximadamente a la mitad, después de caer más del 90% desde un pico de mitad de año.

El dato sorprende porque las sociedades cotizadas hablan de productividad en abstracto, de eficiencia y de apalancamiento operativo, y casi nunca descienden a una unidad tan minúscula como el coste de una sola modificación del código. Una cifra así habla a los ingenieros y a los inversores al mismo tiempo, y por eso puede desmontarse desde ambos lados.

El mecanismo declarado es una infraestructura interna, construida sobre componentes de código abierto e independiente de cualquier proveedor, que la empresa llama harness. Elige automáticamente el modelo adecuado para cada tarea, equilibrando eficacia y coste. Para la mayor parte del trabajo usa modelos de pesos abiertos (open-weight) alojados en casa; los modelos cerrados, más caros, intervienen para las tareas más difíciles o arriesgadas y para supervisar el trabajo de los modelos menos potentes. La lección, si existe, no se refiere a qué modelo elegir sino a todo lo que lo rodea.
![grafico1.jpg](grafico1.jpg)
[Imagen tomada del PDF oficial](https://storage.googleapis.com/bsp-talent-websites-bendingspoons-website-docs-public/financials/2026/bsp_ex99-1-20261119-200358.pdf)

## Del modelo al router

El comunicado se cruza con un recorrido que he hecho en tres etapas. En la primera, [sostenía](https://aitalk.it/it/switching-task.html) que la pregunta correcta no es cuál es el mejor modelo sino qué nivel de capacidad necesita la tarea que tengo delante: un modelo gratuito o local para el trabajo repetitivo, uno de frontera solo donde su ventaja se mide. La elección era humana, hecha a mano, en función del coste, la dificultad y la sensibilidad de los datos. En la segunda, sobre el [adelantamiento de Opus 5 a Fable 5](https://aitalk.it/it/fable5-opus5-switching-task), la intuición encontraba confirmación en el comportamiento de las empresas, que ante un modelo de referencia más caro y limitado desplazaban el gasto hacia alternativas económicas. En la tercera, el 4 de noviembre en [Codemotion](https://www.codemotion.com/magazine/it/intelligenza-artificiale/dallo-switching-allorchestrazione-lai-del-futuro-non-sara-un-solo-modello/), el discurso pasaba del switching a la orquestación: no basta con elegir bien, hace falta un sistema que enrute, delegue, verifique y mida el coste de un extremo a otro del proceso.

Una analogía de redacción ayuda. El modelo único es el reportero todoterreno, la orquestación es el jefe de redacción que sabe a quién confiar la noticia, a quién la investigación y quién debe releer el artículo antes de que salga. El router es el jefe de redacción. Su trabajo se descompone en tres gestos: asignar cada tarea al modelo más adecuado, dejar el grueso a los modelos pequeños y llamar a los grandes solo cuando hace falta, hacer que un modelo más potente controle el trabajo de los pequeños. Es una síntesis mía, no una clasificación oficial: en el artículo para Codemotion el panorama era más articulado, con selección, routing, cascada, delegación y orquestación multiagente, y la verificación aparecía como problema abierto más que como nivel resuelto.

## Cuando la tesis se encuentra con los datos

Aquí la teoría se encuentra con una sociedad cotizada en el Nasdaq que para 2026 prevé entre 3,07 y 3,09 mil millones de dólares de ingresos. Cuando un grupo de esta escala pone el coste por pull request junto a sus propias cuentas, el tema deja de ser una curiosidad para especialistas. Las corroboraciones son tres: un sistema interno que decide para cada tarea, una métrica de coste unitario elegida como escaparate, modelos caros usados como supervisores. Una cascada propiamente dicha, aquella en la que se prueba con el modelo económico y se sube solo si el resultado no basta, no se declara en el comunicado: se habla de elección por tarea y de supervisión, y el detalle de cómo funciona no está.

No es un caso aislado. El boletín [Pragmatic Engineer](https://blog.pragmaticengineer.com/the-pulse-tech-companies-move-to-open-ai-models/) recoge testimonios similares: Uber habría reducido un 34% el coste por solicitud y un 52% el coste por sesión, Pinterest habla de costes por debajo del 8% respecto a los modelos cerrados en ciertos usos, AT&T habría recortado un 56% el gasto con una caída de calidad en torno al 2%. Las guías de [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) y de [OpenAI](https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality) van en la misma dirección prudente: medir primero una base de partida, enrutar los pasos sencillos hacia modelos pequeños, añadir complejidad solo cuando la ganancia se ve, porque demasiado enrutamiento solo produce sobrecarga.

La conclusión honesta es que Bending Spoons confirma la dirección, no la conveniencia universal. Muestra que el routing puede abatir el coste unitario; no demuestra que el ahorro siga siendo neto una vez contados calidad, supervisión y complejidad. Respecto a las anécdotas de proyecto como [Astra Flash Orchestrator](https://github.com/ethanplusai/astra-flash-orchestrator), donde se habla de reducciones entre el 94 y el 98,9% en pruebas locales, al menos aquí habla un grupo sujeto a obligaciones de información al mercado.

## La matemática del pico

El pasaje más instructivo es un ejercicio de aritmética que el comunicado deja al lector. Si en enero una pull request costaba 100, hoy, con el coste reducido a la mitad, cuesta unos 50. Decir que desde el pico de mitad de año el coste ha caído más del 90% significa que esos 50 son menos del 10% del pico, por lo tanto el pico superaba 500: más de cinco veces el nivel de enero y más de diez veces el de hoy. Con los redondeos de ese «cerca de la mitad» se queda entre cuatro veces y media y cinco veces y media del nivel de enero, y la cautela debe declararse. En cualquier caso, a mitad de año cada modificación del código costaba mucho más que antes, y luego la empresa devolvió el coste por debajo del nivel de partida.

Un segundo cálculo es especular. Si las pull requests por ingeniero son cuatro veces más y cada una cuesta la mitad, el gasto de inferencia por ingeniero es al menos el doble que en enero. El coste unitario baja, el total sube: ocurre cuando una actividad se difunde porque cuesta menos, y es una buena noticia solo si el valor producido crece tanto como el gasto.

El comunicado no explica por qué subió el coste. No faltan hipótesis técnicas: demasiadas tareas enviadas a los modelos cerrados antes de que el enrutamiento aprendiera a distinguirlas, ciclos de agentes más largos que releen el mismo contexto y multiplican los tokens, capacidad de cálculo interna comprada antes de usarse a pleno rendimiento, un cambio en el tipo de modificaciones solicitadas. Que las oscilaciones dependan del ajuste del router es la hipótesis más elegante y más coherente con la tesis, pero sigue siendo una hipótesis.

Un coste que se desploma un 90% desde el pico no cuenta solo un ahorro, cuenta un aprendizaje, y la pregunta interesante pasa a ser cuánto costó aprenderlo: cuántas facturas altas, cuántos ciclos desperdiciados, cuánto trabajo de ajuste antes de llegar a esa curva.
![slide1.jpg](slide1.jpg)

## Lo que falta

Bending Spoons publica el coste por pull request, pero no la tasa de éxito de las pull requests, el coste de los intentos repetidos, la calidad del código producido, el tiempo humano de revisión o la cuota de errores que escapan a los controles. Son las medidas que de verdad sirven para juzgar un flujo de trabajo orquestado, y un coste unitario sin ellas es como el cuentakilómetros de un coche del que no se sabe si llega a destino. Tampoco declara si el dato está corregido por tamaño y complejidad de las modificaciones, ni qué comprende la partida de inferencia: para los modelos cerrados es la factura del proveedor, para los alojados en casa son servidores, energía y amortizaciones, y cómo los cuenta el comunicado no lo dice.

La métrica tiene además un defecto conocido por cualquiera que haya gestionado un equipo: cuando una medida se convierte en objetivo deja de ser una buena medida. Pull requests más pequeñas y más frecuentes hacen subir el número aunque el valor siga igual, y el coste por pull request sufre el mismo mal. No hay además una directriz sobre el coste: es una prioridad operativa, no un compromiso verificable trimestre a trimestre. AT&T, al menos según el relato citado, acompaña el ahorro con una estimación de la caída de calidad; aquí la estimación falta.

El tema de la verificación merece claridad. Un sistema en el que un modelo pequeño escribe y uno grande controla promete releer cada pasaje. Queda por saber cuánto trabajo controla, con qué criterios y con qué tasa de errores. El comunicado dice que los modelos cerrados supervisan a los abiertos; no dice en qué cuota de trabajo ni con qué resultado. En otras palabras, Bending Spoons mide el coste por pull request, pero no el coste por pull request corregido por la calidad. Es el primer paso, no la meta.

## Qué mirar ahora

En los próximos trimestres conviene observar, al menos en el aspecto técnico, dos cosas, sin aventurar previsiones. La primera es el coste por pull request, que puede seguir bajando o estabilizarse, y que puede convertirse en un objetivo declarado o seguir siendo un escaparate. La segunda es la calidad: ¿veremos tasas de éxito, intentos repetidos, errores?

¿Quién gana con un escenario así? Quien sabe medir y gobernar el sistema, los proveedores de modelos de pesos abiertos y de capacidad de cálculo, y quien teme la dependencia de un solo proveedor. ¿Quién arriesga? Los vendedores de modelos cerrados buenos para todo, y las empresas sin datos ni competencias para construirse un router propio, porque el coste de entrada sigue siendo alto. A largo plazo queda abierto si una ventaja construida sobre componentes ordinarios y modelos intercambiables puede durar, visto que cualquiera puede copiar la idea. A corto plazo cabe preguntarse si otras empresas seguirán el ejemplo con cifras análogas.

Bending Spoons no demuestra que la orquestación sea siempre la elección correcta. Demuestra que se ha vuelto lo bastante madura como para ser medida, contada y discutida en un comunicado financiero, y es un cambio de fase, no un punto de llegada. Ha puesto sobre la mesa una cifra que el mercado no estaba acostumbrado a ver. Ahora la pregunta es si esa cifra cuenta toda la historia o solo la parte más cómoda.

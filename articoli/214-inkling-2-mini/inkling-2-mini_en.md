---
tags: ["Generative AI", "Research", "Training"]
date: 2026-12-07
author: "Dario Ferrero"
---

# Inkling-2-Mini: a loop transformer model that runs locally
![inkling-2-mini.jpg](inkling-2-mini.jpg)

*Repeating the same operation three times before uttering a single word looks more like a tic than an innovation, and yet it is the bet on which Thinking Machines built Inkling-2-Mini, a 26-billion-parameter model that presents itself as the best among open weights under one hundred billion. I wanted to understand what is left of that promise when the model lands on my home PC, in front of the usual battery of tests.*

The disclaimer is the same as in the previous instalments: this is not a scientific benchmark, there are no validated methodologies and no cross-checks, it is the account of what happens when an open model ends up on my PC and is put through the same tasks reserved for the other competitors of the series, from [Ornith-1.5](https://aitalk.it/it/ornith1-5.html) to [Gemma 4 26B](https://aitalk.it/it/gemma4-26b.html), from [Qwen3.8-27B](https://aitalk.it/it/qwen38-27b.html) to [LFM2.5-24B-A2B](https://aitalk.it/it/lfm2-5-24b-a2b). For the hardware and the basic LM Studio configuration I refer you as always to the [first instalment of the series](https://aitalk.it/it/qwen3.5-locale-puntata1.html); here I only pick up the numbers that really count.

## Thinking without speaking

A traditional language model works like an assembly line: every word to be produced goes through a fixed sequence of layers, once, in order. If the problem requires more logical steps than the line offers, the model has no choice: it must write the reasoning step by step, the so-called chain of thought, using text as a blackboard. Inkling-2-Mini, presented on 20 November 2026 on the [official Thinking Machines page](https://thinkingmachines.ai/news/inkling-2-mini/), changes the rules of the game: its central layers are traversed three times for every word, so that part of the reasoning happens inside, before anything appears on screen.

In the model each pass receives a message from the previous one, and the third pass works on a richer understanding than the first. A bit like Steve Reich's *Music for 18 Musicians*, where the same cycles come back and come back again, and each return sounds different because it rests on everything already heard.

The promise is written in the press release without beating around the bush: a fast and powerful model, small enough to run on a laptop, that leads the open-weight category under one hundred billion parameters on DeepSWE v1.1 (48.2%) and Vals Index v2.2 (46.5%). What stands out above all are the figures on agentic programming, with 79.2% on SWE-bench Verified, 77.9% on SWE-bench Pro v2 in the Hard version and 71.6% on Terminal Bench v2.1, and those on research and tool use, with 79.0% on BrowseComp and 82.7% on MCP Atlas. These are figures declared by the manufacturer, with evaluation configurations that change from model to model, and as always they should be read as a starting point and not as a verdict.

The question I asked myself is simple: can a cyclic model with 26 billion parameters really hold its own against larger models on programming, agents and reasoning, and where are its real limits? Before answering, it is worth understanding what happens under the hood.

## Three passes through the engine

The model has 24 layers divided into four blocks of six. The first and the last are run once, the two central ones three times, for a total of 48 passes starting from 24 stored layers. The idea, which descends from the work on [Universal Transformers](https://arxiv.org/abs/1807.03819) from 2018, is that the middle levels carry the more abstract reasoning, while those at the edges deal with translating between words and internal representations. The researchers say they tested the choice: repeating the twelve central layers gave bigger gains than repeating the last twelve in 27 evaluations out of 28.

Two devices hold the mechanism together. The first, the so-called attention residuals, means each layer reads the outputs of the previous blocks and learns by itself how to mix them, instead of summing everything into a single accumulator, and this allows a richer flow of information from one pass to the next. The second is a learned gate that at the start of training keeps the message from the previous pass closed, making the model behave like a non-cyclic one, and opens it gradually. It is the way looping was introduced without destabilising training.

The economics, according to the manufacturer, are interesting. In a comparison on a range of unpruned models, the version without cycles cost 7.5% less to train but required 140% more compute at inference time to reach the same loss on agentic traces of 512,000 tokens. In other words, you spend a little more to learn and much less to use, a trade that makes sense for a model meant to run locally and to work for a long time.

On the numbers, it is worth paying attention to the counts. Inkling-2-Mini is a mixture-of-experts model with 26.4 billion total parameters, 3.4 billion active per word and 5.4 billion weights actually traversed if the repetitions are counted, and it is this last figure that gives the real cost of a word. The model is born with 384 experts per layer, eight of which are chosen at each step. Halfway through training, two thirds were pruned, keeping the 128 most used in each layer, and it took a thousand billion tokens of distillation from a larger Inkling model to make the survivors absorb the work of the removed ones. Post-training added a supervised phase, 2,200 billion tokens of reinforcement learning in 2,000 steps and a distillation on the model's own answers for alignment.

Then there is the question of the numeric format. Almost all the weights were trained and are distributed natively in NVFP4, a four-bit format, with the last four layers in MXFP8, as a [dedicated article on the lab's blog](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/) explains. The result is a footprint of about 20 GB without any downconversion, which explains why the model can live on a Mac with 32 GB, on a DGX Spark or, with the GGUF versions from Unsloth and llama.cpp, on a PC like mine.

Looping, however, does not work miracles on memory. Adding compute depth does not add facts: knowledge depends above all on the total number of parameters, and indeed the scores on factual accuracy remain in line with those of models of the same size, with an AA-Omniscience of -8.6 and a non-hallucination rate of 63.4%. In the tests on the research variant, performance on long contexts and multi-step reasoning improves with the passes, while closed-book questions remain essentially indifferent. To compensate, the model bets on research and tools, where it declares the best results in the category on BrowseComp, DeepSearchQA and MCP Atlas, that is, on tasks where knowing where to look matters more than knowing by heart.

Then there is the part that interests programmers less and those who deal with security more, and which explains why the lab also released a research variant. Today one of the ways to understand what a model does is [to read its chain of thought](https://arxiv.org/abs/2507.11473), and it also works because, in a classic transformer, the number of computation steps before writing each word is limited: the rest of the reasoning has to end up on the page, where someone can read it. A cyclic model raises that ceiling, and reasoning that does not appear in the text cannot be intercepted by those who monitor the text.

To measure how concrete the risk is, Thinking Machines trained [TML-d24-varloop-research](https://thinkingmachines.ai/model-card/tml-d24-varloop-research/), a variant that accepts from one to five passes. The preliminary results are reassuring but not conclusive. Without writing any reasoning, the task duration (measured in seconds of human work) that the model solves with 50% reliability goes from 16 seconds with one pass to 37 with three, then stops, while on a test of chained research in tables it keeps improving up to ten passes, twice those seen in training. When instead the model writes the reasoning, with five passes it does so in less than half the tokens compared with one pass, 1,661 against 3,703 on average on a scientific test, without becoming less readable and with fewer second thoughts and false starts. The ability to bend its own chain of thought to get around a check turns out to be very low, at most 0.1% of cases in chains of medium length, and in an agentic sabotage test no clear trend emerges as the passes increase.

The authors are the first to call for caution. The reinforcement learning of the variant took place at three passes, so we do not know what a model trained at more passes would learn, and it could compress its reasoning more aggressively. A weak supervisor, moreover, lets many attack attempts through when it sees only the tool calls and the results. That is why the release of the weights is also an invitation to the community, with facilitated access through the [National Deep Inference Fabric](https://ndif.us/) and a [first interpretability work by Goodfire](https://www.goodfire.com/research/interpreting-inkling-2-mini/) that I refer to the interested reader, without pretending to summarise it here.
![immagine1.jpg](immagine1.jpg)
[Image taken from the official thinkingmachines.ai page](https://thinkingmachines.ai/news/inkling-2-mini/)

## The test bench

For this instalment I downloaded the Q4\_K\_M quantisation, which weighs 18.1 GB and is the most widespread among those who use consumer hardware. In LM Studio the configuration is this: GPU offload on 24 layers out of 24, pool of 8 CPU threads out of 8, evaluation batch at 2048 and physical batch at 512, maximum of 4 concurrent predictions and 8 active experts out of 128. I set the context at 20,224 tokens. Ryzen 7700, 32 GB of DDR5 RAM and a Radeon RX 9060 XT with 16 GB of VRAM are the same as always.

Two notes are needed to read the results well. The first concerns the context: the model's [technical sheet](https://thinkingmachines.ai/model-card/inkling-2-mini/) declares a native context of 1,048,576 tokens, one million, and the 20,224 I set is a configuration choice dictated by VRAM, not a limit of the model.

The second note concerns quantisation, and on this point I want to be honest. The original weights are natively four-bit and distributed losslessly, while Q4\_K\_M is a reconversion into another compression format. The limits that emerge in the tests are compatible with those declared by the manufacturer, factual knowledge and complex instructions, and this suggests that they belong to the model. I cannot however separate with certainty what depends on the architecture from what depends on the reconversion, and a comparison with the original version on compatible hardware would remain the right way to clarify it.

Vision, finally, requires a separate mmproj file, present and working in my setup, and I used it in tests 2 and 6. On the laptop theme, a clarification: mine is a desktop machine, and official support at launch concerns Macs with at least 32 GB of RAM via Ollama, plus the DGX Spark. The manufacturer's demos run on a 48 GB MacBook Pro, including a flight simulator built offline in airplane mode and Thinkyville, a pixel village where twenty inhabitants guided by the same model plan their day, gossip and organise cake competitions, a kind of tame *Dwarf Fortress*, with more gossip and fewer catastrophes.

## Ten tests in the field

The first eight tests are the standard ones of the series, already faced by Ornith-1.0, Qwen3.8, Muse Glimmer, etc... The ninth and tenth are the two introduced with Ornith-1.5 to put strategic planning and abstract logic under pressure. The marks are mine, and they also measure how useful and well organised the answer is, not only how correct.

### Test 1, scientific reasoning: the Higgs mechanism (5/5)

Explaining electroweak symmetry breaking, the role of the Higgs field, the mass of the W and Z bosons and the reason why the photon stays massless is a task that troubles even famous models. Inkling produced a technically impeccable explanation, with the correct gauge group, the vacuum expectation value at 246 GeV, the masses of W and Z, the mixing with the Weinberg angle, the condition under which the photon stays massless, the Goldstone bosons, the correct counting of degrees of freedom, the Higgs mass and the Yukawa couplings, all in perfect LaTeX formatting. Compared with other models of the series the answer is more formal and compact, less didactic, without a final summary or metaphors, but the scientific substance is the same. Speed: 19.1 tokens per second.

### Test 2, multimodality: a grainy Excel spreadsheet (4/5)

With the low-quality image of an Excel sheet, the model correctly read the structure, from the title «Andamento VENDITE» to the tabs and columns, and identified the main trends, seasonality, volatility and the inverse relationship between the number of orders and the average value. Instead of exact values it gave approximate ranges, warning on its own that some figures were hard to read precisely, an honesty I appreciate more than a number invented with confidence. The answer is less structured than others, without a summary table or icons, and the comparison with the declared 92.8% on OmniDocBench is a reminder that on degraded images accuracy drops. Speed: 18.05 tokens per second.

### Test 3, code generation: the longest cycle in a graph (5/5)

Finding the longest cycle in an undirected graph is an NP-hard problem, and Inkling says so immediately. The solution uses a depth-first search with backtracking, eliminates duplicate cycles by reducing them to a canonical form, prunes intelligently by expanding only towards vertices greater than the starting one, and returns both a representative cycle and the number of distinct maximum cycles. The explanation of the exponential complexity is compact and a little academic, but correct, and closes with the alternative routes: integer linear programming, constraint solvers, treewidth and heuristics. Speed: 17.18 tokens per second.

### Test 4, multilingual planning: five days in Japan (4/5)

The itinerary for a French client is functional and well structured, with correct and fluent French, precise places such as Senso-ji, Kinkaku-ji, Fushimi Inari, the Nishiki market and Gion, street food from taiyaki to yakitori, from takoyaki to okonomiyaki, and good advice on language barriers, from the offline translator to basic phrases to photos of dishes to show. The four comes from the details: the Italian section is too brief and generic, the warning that the JR Pass is not worth it for a single Tokyo-Kyoto is missing, the logistics from Narita to Asakusa remain vague and the French is correct but less natural than that of other models. Speed: 19.01 tokens per second.

### Test 5, long context: the right pages first time (5/5)

In a 20M-byte PDF document, to the question about the growth of video generation with an indication of the pages, Inkling answered by indicating pages 126 and 127, section 2.3 on image and video, citing figures 2.3.10 to 2.3.12 with the preference percentages of Veo against Meta Movie Gen, Kling v1.5, Minimax and Sora Turbo (53.8%, 49.5%, 54.5% and 58.8%), and recalling the protagonists of the sector, from Google Veo to Runway, Luma and Kuaishou, down to the inevitable example of Will Smith eating spaghetti. Detail superior to other answers, less polished structure with a bulleted list instead of titled sections. Speed: 17.02 tokens per second.

### Test 6, spatial reasoning: a messy room (4/5)

In front of the photo of a messy room, the model fluently described bed, blue bin, desk, two bookcases, mirrored door, windows, clothes, shoes, flip-flops, cables and bags, proposing a logical and motivated tidying strategy that starts with the large volumes, moves on to the floor and closes with desk and bookcases. Missing are the explicit categorisation into fixed furniture, architectural elements and scattered objects, some details such as carpet, scissors, bedside table and curtains, and the final offer of a more detailed plan. It is the fastest test of the series, at 20.35 tokens per second.

### Test 7, multi-step agent: planning a web app (5/5)

For managing family expenses with two developers, Inkling produced a more complete plan than that of other models: a monorepo with folders for interface, service, shared code, infrastructure and documentation, a stack with motivated alternatives for every choice, eight SQL tables with a complete schema, a detailed REST API, ten sprints with deliverables and critical points, a definition of done, cross-cutting risks and the distinction between the first version and later developments. The price of completeness is a long and less decisive answer, which offers alternatives instead of choosing. Speed: 18.48 tokens per second.

### Test 8, long conversation: four turns on the same app (4.5/5)

On a task management app the model proposed a complete stack with alternatives for small teams, compared polling and WebSockets qualitatively with a hybrid recommendation, without however calculating the requests per second as other models do, drew a database schema of six tables with unique identifiers, indexes and notes on time zones and asynchronous queue, and then closed with a coherent summary and a perfect memory of the choices made. Scalability to ten thousand users is concise but correct, with load balancer, Redis publish channels, read replicas, content delivery network and observability. Considering the declared 50.0% on MultiChallenge, the four turns were handled better than expected. Speed: about 18.5 tokens per second.

### Test 9, the strategic planner (5/5)

In the shoes of the CEO of a startup with 10 million dollars and an aggressive competitor, the model built a plan over six half-years with sections devoted to goal, product, marketing, team, finance and indicators, preceded by a premise with guiding principles and followed by governance, risks with their mitigations and a strategic summary. It is more formal and academic than others, less incisive, lacking memorable phrases like the one about the ten million that are not a success but fuel, but more complete on governance, risks and metrics. Speed: 18.28 tokens per second.

### Test 10, the abstract logic analyst (5/5)

Faced with the three contradictory statements about Blorpi, Zippy and Quark, Inkling translated them into predicate logic, identified the paradox and chose to correct the second as «Some Zippy are Quark», comparing the choice with the alternatives and verifying it with a concrete model, a domain with a single element. The formalisation is more rigorous than that of other models, the solution is different but valid, and only the visualisations with diagrams are missing. Speed: 19.12 tokens per second.

## The overall picture
![tabella1.jpg](tabella1.jpg)

The average of the marks is 4.65 out of 5, with six full scores out of ten, a half shortfall in detail in test 8 and three fours, all due to finishing touches and not to substantial errors. The average speed is close to 18.5 tokens per second. For context, models of similar or slightly larger size tried on the same machine, such as Ornith-1.5 and Gemma 4 26B, travelled at around 22, but the comparison has little value in the strict sense, because size, quantisation and number of active parameters change. That Inkling is a little slower is plausible, given that part of its weights is read three times for every word, a cost that the official page itself includes in the calculation of theoretical speed.

## Merits, limits, doubts

What held up, in practice, is fairly clear. The model produces structured and complete answers on technical texts, planning and logic, sustains four-turn conversations without losing the thread, runs at a comfortable speed with a footprint of 18.1 GB and vision works. It would be suggestive to attribute everything to looping, but with ten tests and a single observer it remains a reasonable hypothesis and not a demonstration.

On the promises, some nuance is due. The manufacturer's own table shows Qwen3.8-27B ahead on Terminal Bench v2.1, AA-Briefcase, GDPVal-AA and MMMU Pro, and [Artificial Analysis](https://artificialanalysis.ai/articles/inkling-2-mini) assigns Inkling 20 points on its own index, the same as Qwen3.8-27B, placing it on the frontier between intelligence and active parameters. A [secondary outlet](https://www.kv.by/news/1072659-kompaniya-thinking-machines-lab-vypustila-ii-model-inkling-2-mini) also reports that it would have generated about 38% more tokens than Qwen3.8-27B in maximum mode, a figure to be verified but one that puts tension on the promise of arriving at the answer with fewer tokens. Energy efficiency too, 0.703 on DGX Spark against 0.430 for Qwen3.6-35B-A3B, 0.159 for Gemma-4-26B-A4B and 0.036 for Qwen3.5-27B, should be read in its context: the measurement is by the Stanford researchers who devised [Intelligence per Watt](https://arxiv.org/abs/2511.07885), and was obtained with Inkling in MXFP8 and low reasoning effort, while the others ran in NVFP4 or INT4. None of these details demolishes the result, but they scale down the headlines.

The doubts remain, and they are also the most interesting part. If looping turns out to be a promising road, we could see increasingly small models increasingly capable of thinking more without writing, and this would benefit those who work locally and those who cannot afford the cloud. Those who trust the reading of the chain of thought to supervise models, on the other hand, might have to change tools, and the first reassuring data come from a single scale and a single lab. Releasing the weights, including the variable-pass variant, is a transparent choice that allows anyone to verify, and for now it is the most honest answer possible to a question that is still open.
![tabella2.jpg](tabella2.jpg)

## Who it is really for

For developers looking for a fast and light model for programming and agents on consumer hardware, for those who want to run several persistent agents on a single machine, for those who appreciate formal and well-structured answers on technical texts and for researchers interested in cyclic models, Inkling-2-Mini is a serious candidate, and the variable-pass variant was designed precisely for them. Those with more VRAM, finally, will be able to exploit the million tokens of context on very long documents, something my setup does not allow me to verify.

It is less suitable for those looking for a generalist assistant with good encyclopaedic memory, for those who need a very precise reading of low-quality images, for those who work with instructions full of constraints and for those with less than 24 GB of memory between RAM and VRAM, because the 18.1 GB Q4\_K\_M would not fit. Those who need more, perhaps, would do better to look at larger models such as Ornith-1.5 or Qwen3.8.

If I had to use an image, I would say a sporty compact car with an enormous tank: light, quick, with an unusual engine and a potentially boundless range, which in my case I kept at twenty thousand tokens so as not to exceed the maximum weight of the VRAM. It is not a small generalist model and does not claim to be, it is a specialised tool for coding, agents and technical reasoning, with declared limits and an architecture that deserves to be studied. To understand whether looping is only a good idea for small models or the next standard form of artificial intelligence, more tests, more hardware and, above all, more observers will be needed.

---

*Technical note: the values of the benchmarks cited are those declared by Thinking Machines on the launch page and in the technical sheet, consulted on 24 November 2026. The speed measurements and the marks are personal and refer to the Q4\_K\_M quantisation with a context of 20,224 tokens.*

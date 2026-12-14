---
tags: ["Generative AI", "Training", "Applications"]
date: 2026-12-14
author: "Dario Ferrero"
---

# Qwen4-35B-A3B locally: good, but not great
![qwen4-35b-a3b.jpg](qwen4-35b-a3b.jpg)

*Alibaba has a habit of naming its models with acronyms that look like license plates, and Qwen4-35B-A3B is no exception. Behind those characters, however, there is a precise promise: a downloadable, free model that, with only three billion active parameters for each word generated, aims to become the all-purpose assistant of those who do not own a datacenter. Released in early December 2026 under the Apache 2.0 license, therefore free even for commercial use, [the official card on Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) presents it as the first open model of the new Qwen4 family.*

It comes from the same architecture as Qwen4-Max, the older sibling that Alibaba instead keeps under lock and key. It offers a native context of one million tokens, reads images and videos, and has a declared vocation for agentic tasks, the ones in which the model does not limit itself to answering but uses tools, modifies files, launches commands and corrects course when something goes wrong.

To complete the picture, Artificial Analysis stepped in, the company that measures models with its own independent index. According to [what was reported by Trending Topics](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/), with 25 points Qwen4-35B-A3B is the most intelligent model under 150 billion parameters, five lengths ahead of [Inkling 2 Mini](https://aitalk.it/it/inkling-2-mini), the proposal with which Thinking Machines had shown that a serious model can run on a laptop. Headlines of this kind make noise, but they remain numbers collected by others, on machines that are not mine.

I am interested in another, more down-to-earth question: what remains of such a promise when the model sits down on a mid-range PC and is asked to work? The method is the one from the [first episode of the series](https://aitalk.it/it/qwen3.5-locale-puntata1.html): a personal, non-scientific test, with my own prompts and my own scores, the judgment of a demanding user rather than the verdict of a benchmark.

## The test bench

The lab is the same as always, and for the details I refer you to the opening episode: an AMD Ryzen 7700, 32 GB of DDR5 RAM and a Radeon RX 9060 XT with 16 GB of video memory. A configuration that many enthusiasts will recognize as their own, far from laboratory hardware and close to what is found in homes. For the chat tests I used LM Studio, with a 25,000-token context, all 41 layers of the model on the GPU, eight threads and batch 2048/512. For the practical test with tools I used llama.cpp instead, with the context raised to 200,192 tokens and the option that enables chat models for tool calling, again with all layers on the graphics card. Pi Agent acted as director of the session.

The choice of quantization deserves an explanation. Quantizing means compressing the model's weights using fewer bits for each one, like saving a photograph as a lower-quality JPEG: the file becomes manageable, some detail is lost. I used Q4_K_S, 34.8 GB, the most compressed of the Q4 series, because it was the one that allowed me to have everyday-use speeds. It is therefore a survival test on my setup, not a measurement of the model's maximum potential. I do not rule out that with Q5_K_M or Q6_K some of the flaws we will see might be mitigated, but I could not verify it.

## Small outside, huge inside

The acronym needs decoding. That 35B is the 35 billion parameters at the model's core, that A3B reminds us that only three of them work at a time. This is a Mixture of Experts architecture, which I imagine as the cast of inner voices in *Disco Elysium*, the video game in which each of the protagonist's skills speaks with its own personality. Here the characters are 256 experts, and for each single word eight plus one shared are consulted, while the others stay silent. The model knows a great deal, but brings only a fraction of it into play, and this explains why a 35-billion creature can produce text at a speed that a dense model of the same size can only dream of.

Then there is the matter of attention, the mechanism by which a model decides which parts of the text to listen to. The classic one becomes costly as the text grows longer, and for this reason Qwen4 alternates two strategies: three blocks of linear attention, which keeps an always-updated summary of what has been read, and one of sparse attention, which consults only the most relevant passages. It is like reading a novel while keeping a notebook of notes and, every now and then, going back to leaf through the marked pages. The declared result is a much lighter working memory, which makes that million-token context realistic, 1,048,576 to be precise.

The most curious detail, however, is hidden in the technical card. The model weighs about 57 billion total parameters, because 20 billion are added to the 35 of the core, coming from a gigantic embedding table, a sort of dictionary of pairs and triples of tokens with ten million entries, plus 2 billion dedicated to predicting several words ahead. A library that recalls Borges's, but orderly, with every sequence on its shelf. According to Trending Topics this table does not have to sit entirely in memory and can be read from disk, and that is why the 4-bit version even runs on a 32 GB Mac. For me it also explains why 34.8 GB of file can coexist with 32 GB of RAM and 16 of VRAM.

On the vision front, the card describes a model with an integrated visual encoder. In the GGUF version I used, however, the mmproj file is also needed, the additional component that allows llama.cpp and LM Studio to look at images. Nothing dramatic, but those expecting a single file to load would do well to check. As for the license, Apache 2.0 means that companies and developers can download, modify and resell the work without asking permission.

On the declared benchmarks I prefer to be cautious. The score of 25 from Artificial Analysis is confirmed by the independent source, while on Terminal-Bench, which measures command-line work, the model solves 21.2 percent of the tasks against 47.5 for the bigger brother Qwen4-Max, which reaches 43 on the general index. The comparisons with Qwen3.8-27B and with the larger Qwen3.8-Flash-Next, cited in official communications, come from the same authors: they should be read as statements of intent, not as definitive truths.

## Twelve tests in the field

The battery consists of twelve tests. The first ten are the standard ones of the series, already used for all the other models tested here on AiTalk. I added two for the occasion, the practical tool calling with Pi Agent and an advanced programming exercise, plus a variant of guided self-correction on the code the model had written.

### Science and eyes

The first obstacle is always the same: explaining the Higgs mechanism, the breaking of electroweak symmetry, the way W and Z acquire mass while the photon stays light. Qwen4 answered with a technically impeccable explanation, formulas written without blemishes, correct gauge group, expectation value of 246 GeV, Goldstone bosons included, exact count of degrees of freedom. A little verbose, but the verbosity had a function. **Score: 5/5**, 17.3 tokens per second.

The second test is reading a low-quality image with an Excel sales table. The model extracted the structure, the exact values (revenue of 1,796,342 euros, 310 orders, a December 2018 down by 51,931 euros, equal to minus 31 percent) and read the trends: seasonality, volatility, inverse relationship between number of orders and average value. It also honestly noted the discrepancy between the indicators and the cumulative total. A very long answer, but a precise reading even on a dreadful image. **Score: 5/5**, 17.44 tokens per second.

### Code and self-correction

The classic test bench: finding in Python the maximum-length cycle in an undirected graph, explaining the complexity. Qwen4 produced an ambitious solution, with decomposition into biconnected components, pruning based on the diameter and six test cases. It is also, unfortunately, the point where the model slips. The function that should compute the diameter does not do so, the greedy sorting and memoization are described in the comments but not implemented, and the pruning is mathematically wrong to the point of being able to discard the optimal solution. Code that is sophisticated in appearance and fragile in substance, with documentation that promises more than the code delivers. **Score: 4/5**, 17.20 tokens per second.

I then asked it to reread its own work with a critical eye. The model identified the five problems I had noticed, unearthed four more that had escaped me, including the handling of components with a single vertex, and corrected them one by one with detailed explanations. An excellent revision capability, but prompted: on its own, it had not seen those errors. **Score: 4.5/5**, 17.2 tokens per second.

### Languages and rooms

The fourth test asked for a five-day trip to Japan for a French client, itinerary in French and a section in Italian. Here Qwen4 showed its most fragile and most amusing side. The itinerary is very rich, with Senso-ji, Kinkaku-ji, Fushimi Inari, the Nishiki market, Gion, and a parade of street foods from taiyaki to takoyaki. The Italian section is the best of the series, with advice on Japanese ingredients and parallels with our own cuisine. The French, however, is dotted with English words slipping between the lines, a "many market stalls" and a "ce itinerary" that jar like a false note. **Score: 4/5**, 16.99 tokens per second.

The sixth test, with a photograph of a messy room to describe and tidy up, confirmed the tendency. The description is fluent and the strategy (clothes, bed, desk, cables) is logical and well-motivated, but the Italian is stained with "objects sparsi ovunque" and a misplaced "immediately", while some details such as the carpet and the scissors are missing. A model capable of seeing well and organizing well, but which, in the passage to the written word, lets English slip out, like a tired interpreter at the end of the day. **Score: 4/5**, 17.47 tokens per second.

### Long context and memory

With the 240-page PDF test, quantization and the 25,000-token context in LM Studio held up well, with the same setup used with all the other models of the series. When asked to locate the information on the growth of video generation, Qwen4 pointed to pages 126 and 127, the section "The Rise of Video Generation", the chapter on technical performance, figures 2.3.11 and 2.3.12 and the main models, from Google Veo to Sora, by way of Runway, Luma and Kuaishou. **Score: 5/5**, 17.06 tokens per second.

### Planning

In the planning tests the model is at its best. For the family-expenses web app it built a monorepo with all the right folders and files, proposed a stack with justified alternatives, drew up a complete Prisma schema with five models, and spread the work over seven sprints with deliveries and critical issues: Italian-style CSV formats, Puppeteer handling, email deliverability. **Score: 5/5**, 17.09 tokens per second.

In the long four-turn conversation about a task-management app it maintained perfect memory and coherence. It decisively chose WebSockets, justified the choice with a quantitative analysis, designed a database schema with six tables and thirteen indexes and reasoned about scalability to ten thousand users, intelligently indicating also "what is not needed": no microservices, no Kubernetes, no Kafka. **Score: 5/5**, about 17.2 tokens per second.

In the three-year strategic plan as CEO of a startup with 10 million in funding it produced six half-year periods with budgets, metrics (churn below 2 percent, customer value-to-cost ratio above 4 to 1) and headcount estimates from 30 to 70-75 people. A few linguistic slips ("inability to convertire", "OSSessione") lower the quality of an otherwise excellent plan. **Score: 5/5**, 17.25 tokens per second.

The test on the Blorpi, Zippy and Quark paradox, three apparently contradictory statements, obtained a rigorous formalization in predicate logic, a table with three correction options and a well-motivated choice. **Score: 5/5**, 17.52 tokens per second.

### Hands on the keyboard

The test that really counts is the agentic one. In a session with Pi Agent and llama.cpp I asked it to bring requests to the latest version in requirements.txt, verify the file and run the installation. Qwen4 used the tools in the right order, reading, executing commands and modifying the file, going from requests 2.25.0 to 2.34.2. When pip install got stuck on pandas 1.3.0, the model made an impeccable diagnosis: Python 3.14 against 2021 libraries, knock-on effects on flask, sqlalchemy and numpy, and three concrete solutions (update the pins, create a virtual environment with Python 3.12, loosen the versions). It is the capability an agent must have: not to know everything, but to know what to do when things go wrong. And with llama.cpp and 200,000 tokens of context the speed rose to about 22.3 tokens per second. **Score: 5/5.**

The last exercise, a piece of Python code to analyze, correct and refactor with list comprehensions, confirmed the solidity. Qwen4 recognized that there were no logic bugs, flagged the un-Pythonic style, proposed a correct refactoring with documentation and wrote six meaningful tests, including the case of negative numbers. **Score: 5/5**, 17.43 tokens per second.

## The overall picture
![tabella1.jpg](tabella1.jpg)

The overall average is 4.73 out of 5. In LM Studio with a 25,000-token context the speed settled at about 17.2 tokens per second, while llama.cpp with 200,000 tokens reached about 22.3.

## Hype, reality and limits

The comparison between promise and practice produces a balance sheet with more nuances than a headline. The true part is that agentic coding is the strong point: the session with Pi Agent showed a model capable of orchestrating tools, managing dependencies and diagnosing real errors, and it did so better than it wrote the theoretical code of the maximum cycle. True is also multimodality, with a precise reading of images even on poor material, and true is planning, more detailed and strategic than that of other models tried in the series.

The ingredients of the hype, on the other hand, are three. The first is the idea that the model competes with the biggest ones: it happens in agentic work and in vision, much less in languages, where the slips into English are systematic, and in theoretical code, where the bugs were serious. The second is the formula "runs on your laptop", true but with many conditions: with 32 GB of RAM and a 16 GB GPU the Q4_K_S is already at the limit, and without that card things get slow. The third is the million-token context: it exists on paper, but to exploit it you need memory my PC does not have, and that is why I worked at 25,000 tokens in LM Studio and at 200,000 in llama.cpp.

The voices of those who measure from the outside also help keep a critical eye. Artificial Analysis itself, while giving the model the primacy of its class, describes it as slow per task and very verbose: 14.3 minutes on average for each task of its index against a median of 5.3, and about 175 million tokens produced to complete the entire battery, almost double the norm. It is a different measure from the speed of a chat, because it concerns long agentic sessions, but it tells the same character I saw: a model that writes a lot. The Qwen team admits, moreover, that lowering the reasoning effort does not guarantee finishing sooner, because an insufficient analysis can lead to more attempts and more errors.

Who wins and who loses from this release depends on the perspective. Alibaba wins: with a small, open model it earns the community's sympathy and feeds an ecosystem around its architecture while keeping the flagship closed. The winners are the developers and small companies that want an agentic assistant without sending their data to a provider, provided they have the hardware. In the short term at least, the losers are the vendors of paid compact models, whose advantage lay in convenience and price: when a freely downloadable alternative approaches their performance, justifying a subscription becomes harder. Also losing are those with a modest PC who hoped for a leap in quality, because the best models continue to demand memory that not everyone has. For those who do the math, on the other hand, Alibaba's API costs 0.06 dollars per million input tokens and 0.36 for output, figures that call into question the economic convenience of the local option when the only advantage is price. At that point the choice is no longer economic but one of principle: privacy, control, independence.

Open questions remain that a single user's tests cannot close. How much of those linguistic flaws depends on compression and how much on the model? How long will Alibaba's generosity in releasing weights last, if the flagship remains closed? And what will the community's judgment be when independent tests on the higher-precision versions arrive? According to the AlphaSignal newsletter, cited by Trending Topics, Alibaba has reportedly already previewed a dense Qwen4-27B as well: a sign that the work is still in progress.
![tabella2.jpg](tabella2.jpg)

## Who it is really for

Qwen4-35B-A3B is not a generalist assistant. It is not a pocket-sized little GPT, and it is not the model to entrust to those who want impeccable Italian or theoretical code free of errors. It should be used for what it is: a powerful, innovative and verbose specialist, with a weakness for long sessions and for work with tools.

Those who develop and seek a local agent capable of using tools and correcting itself, perhaps on a machine similar to mine, with a 16 GB or larger GPU, will benefit most. Those who want vision in a single model and appreciate detailed and structured answers on planning, database schemas or logical analysis will benefit. Those with less than 16 GB of VRAM, those seeking flawless Italian and those who love concision, on the other hand, would do well to look elsewhere, because Qwen4 is a model that loves to talk.

The metaphor that stays with me is that of a sports car with a powerful engine and a somewhat rough gearbox: fast, sophisticated in its architecture, with a few hiccups. In agentic work it gives its best, while in Italian writing the gearbox shows. Those with more VRAM than my PC would do well to try the Q5_K_M or Q6_K versions to understand how much of those flaws is due to compression. Those seeking an ally for agentic coding on home hardware, with llama.cpp and an adequate context, will find in Qwen4 a capable work companion, provided they do not ask it to write the birthday letter to grandma.

---

*Technical note: the tests are personal and non-scientific, conducted with the method of the first episode. The data on the official benchmarks come from the model card and the cited sources; results with other quantizations and other hardware may differ.*

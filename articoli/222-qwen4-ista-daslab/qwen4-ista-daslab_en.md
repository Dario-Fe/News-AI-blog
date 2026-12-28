---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-28
author: "Dario Ferrero"
---

# Qwen4-35B-A3B GSQ-RCO: full speed locally
![qwen4-ista-daslab.jpg](qwen4-ista-daslab.jpg)

*Running a 35-billion-parameter model on a 16 GB card at nearly triple the speed of the last test is the kind of promise that deserves a second look before turning into enthusiasm. In the [previous article](https://aitalk.it/it/qwen4-35b-a3b) we tested Qwen4-35B-A3B in Unsloth's Q4_K_S version, getting an average rating around 4.7 out of 5 and about 17 tokens per second in LM Studio. Great scores, but a somewhat slow user experience, the kind where you have time to make coffee while the model finishes the paragraph.*

Now another route arrives. [ISTA-DASLab](https://github.com/ist-daslab), the lab at the Institute of Science and Technology Austria known for its work on model compression, has published a [series of GSQ-RCO quantizations of Qwen4](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) that promises results close to the original model with a much smaller footprint. Alibaba's model came out only days ago and llama.cpp support is still fresh, so everything you read here should be taken as a snapshot of December 2026, not as a verdict.

The question is simple: if quality stays the same and speed triples, does anything really change? I chose the IQ3_XXS cut, the most balanced among the four available, and redid the same battery of tests as Unsloth's, with the same prompts and the same settings, for a direct comparison. One clarification needed right away: GSQ-RCO only exists up to 3.50 bits per weight (IQ3_S). There are no Q4, Q5 or Q6 cuts, and anyone looking for more precision must turn to other quantizations, which do not have the per-tensor optimization we will discuss.

## The test bench

The lab is the usual one: Ryzen 7 7700, 32 GB of DDR5 RAM and a Radeon RX 9060 XT with 16 GB of VRAM. The details are in the [first installment of the series](https://aitalk.it/it/qwen3.5-locale-puntata1). For the chat tests I used LM Studio, while for the practical test with the Pi agent I used llama.cpp.

In LM Studio the context is 30,945 tokens, with all 41 layers on the GPU, 8 threads, a batch of 2048 and 512, and 8 active experts out of 256. The value cache and reasoning level were left at their default values, identical for Unsloth and GSQ-RCO, because an honest comparison changes one thing at a time only. In llama.cpp the context rises to 200,192 tokens, with the `--jinja` option for tool calling. I left multi-token prediction (MTP) off, which makes the model guess more words at once and then verify them. On my system, the cost of reading the prompt cancelled out the advantage. The file was downloaded on December 12, so it already contains the MTP layer updated by the authors on the 7th.

*Technical note: the model consists of two files. The second is a table with 20 billion parameters, the "n-gram", which the system consults one row at a time from disk without occupying VRAM. It must be downloaded separately and renamed as the model's second file (Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002). I used the Q8_0 version at 21.76 GB. The official card recommends the BF16 one at 40.96 GB, with which all their results are measured, and states that it has not tried the first.*

## Bits where they are needed

Quantizing means reducing the precision with which the numbers making up a model are written, so that it fits in less memory. The classic method is uniform: the same number of bits for everyone, like compressing all the photos of an album at the same quality. ISTA-DASLab reasoned differently, and the result comes from two distinct research works.

The first, [GSQ](https://arxiv.org/abs/2604.18556), teaches each group of weights which grid of values to use in order to lose as little as possible. The second, [RCO](https://arxiv.org/abs/2605.00649), is a kind of site foreman with a fixed budget of bits to distribute: it decides which type of quantization to assign to each tensor, measuring the effect on the final task. Where a structure carries the weight of the model it receives more bits; where it is redundant it receives fewer. In the IQ3_XXS cut, the 3.25 bits are an average. The dense parts, such as attention, use formats from 4 to 6 bits, while the 256 experts per layer drop much lower, with a clear prevalence of IQ3_S in the output projections. The name of the cut is therefore a profile label, not a description.

Qwen4-35B-A3B is a blend of experts: 35 billion total parameters, but only 3 billion active for each token, because every layer calls on 8 experts out of 256 plus one shared. Attention is hybrid, with 30 linear layers and 10 sparse attention ones, and the native context reaches one million tokens. To these 35 billion add the table with 20 billion mentioned above. The model reads text and images (it needs a separate file of 0.90 GB, the visual projector) and supports tool calling with a dedicated chat model.

The numbers declared by the authors are remarkable, provided they are read with prudence. IQ3_XXS scores 95.00 on AIME25 against the original model's 95.33, 87.54 against 88.72 on GPQA-Diamond, 71.24 against 70.86 on LiveCodeBench, 62.9 against 61.8 on Terminal-Bench and 63.7 against 62.8 on DeepSWE. The average of the five tasks is 76.08 against 75.91, that is 100.2%. But two results out of five are slightly below, and the same authors admit that the differences lie within statistical noise: the standard error is about two points on AIME and GPQA, and two tests were run with a single seed. All scores are also measured at the maximum reasoning level. Saying it "beats the original" would be incorrect, while "it matches it within the margin of error" is correct and surprising enough.
![tabella2.jpg](tabella2.jpg)
[Image taken from the official card on huggingface](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

## Fourteen tests, one comparison

For the tests I followed the format of the other installments, repeating the same battery on both models. There are twelve tests, plus a guided check (3b) and a practical version of the tool (11b). Unsloth's speed is always around 17 tokens per second, so every time GSQ-RCO turns out to be almost three times faster; I will not repeat it in every paragraph.

**Scientific reasoning, 5/5 at 50.1 t/s.** I asked it to explain the breaking of electroweak symmetry, the role of the Higgs field and why the photon remains massless. The answer is technically impeccable: correct gauge group, expectation value of 246 GeV, W and Z masses, Weinberg angle, Goldstone bosons, counting of degrees of freedom. Quality identical to Unsloth's.

**Multimodality, 5/5 at 51.76 t/s.** An Excel table photographed badly. It read the title, sheets and columns, reported exact values (revenue of 1,796,342 euros, 310 orders; in December 2018 it was −51,931 euros) and identified seasonality and the inverse relationship between orders and average value. Equal to Unsloth's.

**Code, maximum cycle in a graph, 4/5 at 49.78 t/s.** Ambitious solution but with bugs: wrong pruning and incomplete functions, exactly like its rival.

**Guided self-correction, 4.5/5 at 49.14 t/s.** Rereading the code, it recognized the five problems and found four more, among them an inefficient intersection and a useless cycle. Same rating as Unsloth's, with more defects identified.

**Multilingual planning, 4/5 at 50.78 t/s.** Five days in Japan for a French client, with a section in Italian. Detailed itinerary and correct French, with slips like "mercado externo" and "spectacular". The Italian part is more polished than Unsloth's.

**Long context, 5/5 at 49.53 t/s.** A 240-page PDF and a question about video generation. It indicated pages 126 and 127, section 2.3, figures 2.3.11 and 2.3.12 and the percentages, with more details than its rival at an equal rating.

**Spatial reasoning, 4/5 at 52.22 t/s.** A messy room to describe and tidy up. More detailed (canopy bed, duvet, open door), with a motivated strategy and no language errors, unlike Unsloth's.
![test.jpg](test.jpg)


**Multi-step agent, 5/5 at 49.69 t/s.** Planning a web app for household expenses. Eight sprints against seven, specific issues for Italy, family identifier for multi-user, test data for Italian banks.

**Long conversation, 4.75/5 at about 49.5 t/s.** Four turns on stack, WebSocket versus polling, database schema and scalability. Perfect memory and an excellent section on what is not needed (microservices, Kubernetes, Kafka), but coding errors in the first turn and a less clear-cut choice in the second. Here it loses something against Unsloth's, which scored 5.

**Strategic planner, 5/5 at 50.28 t/s.** A CEO with 10 million dollars against an aggressive competitor. Specific budgets, a "what not to do" section and six semesters, but more typos, slips in English and one coding error.

**Abstract data analyst, 5/5 at 52.79 t/s.** Three contradictory statements about Blorpi, Zippy and Quark. It formalized with sets, identified the paradox and built a concrete model. Two out-of-place English words.

**Theoretical tool calling, 5/5 at 50.61 t/s.** Updating a dependencies file, verifying it and launching the installation while diagnosing errors. Richer than Unsloth's, with dependency diagram, error table and final verification.

**Practical tool calling, 5/5 at about 50 t/s.** With the Pi agent and llama.cpp, the same request for real. It read, modified and verified the file, and when the installation failed on an old version of pandas incompatible with Python 3.14 it diagnosed the problem, restored the environment and proposed two solutions. More diagnostic commands than its rival.

**Advanced programming, 5/5 at 52.15 t/s.** It recognized the absence of logic bugs, flagged the non-idiomatic style, rewrote with a list comprehension and wrote six sensible tests with a verification table.

The two series of ratings are practically indistinguishable: GSQ-RCO closes at 4.73, and on the same ratings Unsloth's is not below it. Where GSQ-RCO is better it is for richness of details, not for rating.

*Extra test, bilingual, 48.84 t/s.* The same Japanese itinerary in English and in Italian produced 4 errors in the English version and 8 in the Italian one. The slips, therefore, do not concern only Italian. Unsloth's had fewer, which suggests an effect of the more aggressive quantization, but this remains only a hypothesis.
![tabella1.jpg](tabella1.jpg)

Average 4.73 out of 5. Average speed in LM Studio about 50.5 t/s. In llama.cpp with Pi, translating a long article with a 200,000-token context, about 31.5 t/s. Also in LM Studio about 56 t/s with the value cache in q8 format (a separate test, not the condition of the fourteen tests) and peaks of 70 t/s in single tests.

## Speed: whose credit is it?

The factor of three is real, but attributing all of it to quantization would be a mistake. On my system GSQ-RCO uses 14.03 GB of VRAM and fits almost entirely on the card. Unsloth's Q4_K_S has an overall file of nearly 35 GB, but part of it is the n-gram table, which stays on disk. The weights that actually end up on the card are, by my estimate rather than a measurement, around 20 GB, too many for the 16 available. During generation, Windows showed all 16 GB of dedicated memory full and 10 GB of shared memory, that is system RAM reached through the PCIe bus, much slower than VRAM. With a model that reads weights at every token, this is enough to explain most of the difference. The useful lesson, for those with 16 GB, is that what makes the difference is whether or not it fits on the card.

There is also the "software limit" thesis, which the authors suggest and which partly holds. On NVIDIA cards, [Strata](https://github.com/Niko1221/Strata) reaches [104 t/s on an RTX 4070 against llama.cpp's 46.5](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d), and in an [experiment on an RTX 3090](https://01.me/en/2026/12/qwen4-rtx3090-300-tokens/) with MTP it reaches about 300 t/s against llama.cpp's 110-134. These are figures obtained with other hardware and other files, so they cannot be overlaid onto mine. Strata, moreover, for the official card runs on a single NVIDIA GPU, and mine is AMD. I therefore cannot promise that the same route is open to those with a Radeon. The card's memory bandwidth and the maturity of the backend also weigh in, two factors that no quantization solves. Italo Calvino devoted a chapter of *Six Memos for the Next Millennium* to rapidity and accompanied it with the motto *festina lente*: make haste slowly. It holds here too, because speed is worth little if paid for with precision, and MTP remains an unfulfilled promise.
![tabella-confronto.jpg](tabella-confronto.jpg)

## Who really needs it

Those with 16 GB of VRAM who want a fast assistant for programming, planning, analyzing documents or images will find in this version the most sensible choice today. It convinces on tasks with tools, which are its natural terrain, and in the richness of the answers. Those who work heavily in Italian, or who depend on flawless theoretical code, must instead reread carefully: slips in English, typos and coding errors are more frequent, and verbosity can become tiring. For those with less than 16 GB one can try moving experts to RAM, accepting a slowdown.

Some claims need to be scaled down. "Runs on a laptop" is true only in theory: it takes a 16 GB card and about 37 GB of space for the model files, plus the n-gram table on a fast disk. "Performance equal to the original model" is true within the uncertainty of the measurements, no more. And Unsloth's version remains the best choice if linguistic precision matters more than speed.

The most interesting point, however, concerns the future: data-guided quantization, which distributes bits where they are needed, seems a more solid method than uniform compression. It remains to be understood whether the speed is its credit or that of a card that finally does not have to ask RAM for help.
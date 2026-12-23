---
tags: ["Business", "Generative AI", "Ethics & Society"]
date: 2026-12-23
author: "Dario Ferrero"
---

# Many tokens, few dollars: that is what the OpenRouter 2026 report says
![openorouter-report-2026.jpg](openorouter-report-2026.jpg)

*In a single week of November, OpenRouter routed 250 trillion tokens, the unit used to measure the work of language models. In the whole of the previous year it had processed 127 trillion, and since 28 September every full week has exceeded that total. The engine is agents, programs that work on their own for hours: in November they sent 79% of tokens, against 19% in December 2025. Open-weight models have passed 70% of tokens, but closed ones still collect almost three quarters of the dollars. We read the [State of AI 2026 report](https://openrouter.ai/state-of-ai/2026) line by line: here is what it says, what it does not say and what changes for those who develop with AI in Italy.*

First the limits, because they matter. The data come from OpenRouter, which does not represent the whole market: it serves developers and companies that use a single gateway to many models, and this inflates the weight of agents and programming. "Agentic" is the label of a seven-signal classifier and describes how an access key behaves, not who uses it. The report is written by the people who sell the service, so it is also marketing content. It contains no data on Italy or on Europe, and many of the models cited are only a few weeks old, so we have not verified them independently. Where possible we cross-checked the figures with other sources, indicated in the text.

## A slice of the market

The scope is 3.13 quadrillion tokens and 209 billion requests, from December 2025 to November 2026. Tokens grew 25-fold over the previous year, spending 9-fold, and on average 1.8 new models arrived every day. Inference providers, that is, those who keep switched on the computers the models run on, go from 78 to 131 in one part of the report and from 65 to 108 in another: it depends on how you count them, and it is worth saying so.

The method is the passport of the numbers. Each key receives a score from zero to one: 0.5 and above is agentic, below 0.25 is human, the rest is mixed. Spending, moreover, covers only paid traffic, excluding free models, customer-supplied keys, resellers and internal accounts.

The report itself admits that the token is an imperfect yardstick, calling volume an imprecise measure of usefulness. We had discussed it in [Is a Token Work?](https://aitalk.it/en/token-lavoro-produttivita-en): Amazon acknowledged in writing that AI usage metrics are gravely imperfect, while an internal dashboard ranked employees by how much they worked with agents, and according to the Financial Times someone had realised that it was enough to assign them pointless tasks. When a counter becomes a judgement, someone learns to inflate it.
![immagine1.jpg](immagine1.jpg)
[Image taken from the openrouter report](https://openrouter.ai/state-of-ai/2026)

## The customer is the agent

6 February was the first day on which agents consumed more tokens than humans, and in the week of 23 November the ratio was 8.3 to 1. They are recognisable by their behaviour, measured in October: 112 turns per conversation against 6, an external tool used in 80% of requests against 1%, a median pause of 8.5 seconds between one request and the next against 47. An agentic request carries on average 86,200 tokens, about 24 times a human one, and 99% is input: the agent keeps re-reading everything it has done.

That is why the cache, the secondary memory where the provider keeps what it has already read, is decisive. The share of input read from there, for agentic keys, rose from 55% to 91% between the week of 1 December and that of 9 November, while for human ones it went from 20% to 27%. A curious detail: in November agents produced 79% of tokens and 54% of spending, but barely 21% of generations, that is, a few very long requests. And they paid less: in January they cost 1.00 dollars per million tokens against 0.82 for humans, in the week of 9 November 0.12 against 0.41.

The turning point did not come for everyone at once. When Anthropic launched Opus 4.5 in December, the agentic share of its tokens jumped from 24% to 42% in one week, while DeepSeek stayed in single digits for months, until V4 Flash at the end of April. The labs with more programming traffic became agentic earlier: software accounts for 72% of Moonshot AI's classified tokens and 17% of Google's, where data work prevails, and in November Google was the only one below 50%. The report warns that part of the traffic labelled as human could be simple software, so the agentic share could be even higher.

Whoever puts an agent to work must also know how to control it. The [AI Agent Guide for Business](https://aitalk.it/en/guida-agenti-ai-azienda-en) invites us to treat them like the game *Return of the Obra Dinn*, which believes no deduction without proof, and [AI Agents: They Spot the Scam, but Fall for It Anyway](https://aitalk.it/en/scamworld-en) tells of a test on 363 reconstructed fraudulent sites, where the agent recognises the signals and sometimes confirms the payment anyway.
![immagine2.jpg](immagine2.jpg)
[Image taken from the openrouter report](https://openrouter.ai/state-of-ai/2026)

## Open weights, closed books

Open-weight models, downloadable and hostable by anyone, went from 31% of tokens in the week of 1 December 2025 to 73% in that of 9 November and to 78% in that of the 23rd. It was not a linear climb: in February Kimi K2.5 and MiniMax M2.5 had already pushed them above 50%, in March the closed releases from Xiaomi and Alibaba brought them back to 31%, and a stable majority arrived at the end of April. A year earlier the report spoke of a balance around 30%. The dollars did not follow: closed models still take almost three quarters of every dollar, and their spending has nevertheless grown almost six-fold between January and mid-November. They are losing share in a market that runs faster, not ground in absolute terms.

Inside the open bloc the stories diverge. DeepSeek leads with 46% of open tokens and 31% of their spending, and with the Flash series it has reached 36% of programming tokens. Moonshot AI is the opposite: 4% of open tokens and 21% of spending, because in October a million tokens on Kimi K3 cost on average 0.66 dollars, more than the 0.53 of OpenAI's GPT-6.1 Sol. NVIDIA is third by tokens and below 1% by spending. Open, in short, does not mean cheap. On the geopolitical plane, seven of the ten largest open labs are Chinese, with 83% of open tokens, while Meta's Llama, which in January 2025 was worth a third of them, has fallen below 0.1%.

A second point of view comes from Vercel, another gateway to models. In its [October report](https://vercel.com/blog/ai-gateway-production-index-october-2026) open weights process 71.5% of September tokens and collect 23% of spending, against one dollar in twenty in June, and according to [The Register](https://theregister.com/ai-and-ml/2026/10/17/open-weight-models-win-hearts-minds-and-wallets/5303704) DeepSeek has 58% of tokens for 6.6% of spending. The direction is the same, the numbers are not: different customers, and for Vercel spending is estimated at list prices. We had written about it in [Open Weights, True Cost](https://aitalk.it/en/openweight-win-en), together with the do-it-yourself side: with [LFM2.5-24B-A2B](https://aitalk.it/en/lfm2-5-24b-a2b-en) and [Inkling-2-Mini](https://aitalk.it/en/inkling-2-mini-en), a 26-billion-parameter model that fits in 18.1 GB, open weights run on a home PC. The energy for a million tokens costs between 4 and 8 cents, but the hardware, amortised, can cost from 4 cents to over 4 euros, depending on how much it is used.
![immagine4.jpg](immagine4.jpg)
[Image taken from the openrouter report](https://openrouter.ai/state-of-ai/2026)

## Why the token costs less

The average price of a million paid tokens fell from 0.88 dollars in the first full week of January to 0.14 in the week of 23 November, down 84%. One might think of a price-list war, but the report breaks the fall down and tells another story. The cache accounts for 33 points, because the share of input read from secondary memory rose from 28% to 85%. The shift towards open models accounts for 28, traffic more skewed towards input 16, the cheaper successors of old models just 3.

Why does the cache weigh so much? An input token not in the cache costs almost 8 times one in the cache, and an output token 28 times. Agents, moreover, send 94 input tokens for every output token, humans about 8, and so traffic shifts towards the cheaper part. It is the boots theory of Sam Vimes, captain of the Guard in Terry Pratchett's *Men at Arms*: those who cannot afford good boots buy bad ones every season and end up spending more, like those who pay full price for every re-reading. Providers have chased the cache: among open-model providers with significant agentic traffic the median went from 55% to 91% and those above the threshold rose from 14 to 75. The report estimates that, without these improvements, the bill would have been hundreds of millions of dollars higher. The technical knot was already told in [The Burden of Memory](https://aitalk.it/en/7paper-memoria-llm-en): the notes a model keeps on every previous word grow with the conversation and shift the bill from computation to memory, and the commercial cache is an application of the same idea, reusing what has already been read.

Price lists moved, but in both directions. Seven model families out of eleven launched cheaper successors, with Haiku 5.5 at minus 85% compared with Haiku 4.5, but Kimi K3.1 Pro cost 175% more than Kimi K2. A caution: for many models the January price lists were not archived, so cuts on the same model are measured from the first recorded price and may be underestimated. The three factors add up to 80 points out of 84, the rest is price lists and billing.

## Short-lived models

In October 82% of tokens went to models less than three months old, against 52% a year earlier (the report's opening box gives 84% for November). Vercel's [November report](https://vercel.com/blog/ai-gateway-production-index-november-2026) measures the same phenomenon: more than half of requests to language models went to models less than sixty days old, and one month after a model's peak three teams out of four among those using it had already moved on to something else. The average life, says Vercel, is about six weeks.

The race among closed labs shows it well. In June Anthropic held 68% of the spending of the four largest, that is Anthropic, OpenAI, Google and xAI. On 3 September OpenAI launched GPT-6 Astra, which alone took 15% of the month's spending, bringing the challenge to 40% against 39%. Three weeks later Anthropic responded with Opus 5.5, at 4 dollars per million input tokens and 20 output, less than half of Astra's 10 and 50, climbing back to 52% in October. In November it was Google's turn with Gemini 4 Neon, which went from 19% in the week of 9 November to 34% two weeks later. On Vercel Anthropic's share fell from 69.2% in December to 32.2% in October and OpenAI's rose from 8.6% to 14.5%, but the scope is different.

Between benchmarks and real use there is a gulf. Of the ten best models in the Artificial Analysis index only Opus 5.5 and Sonnet 5.5 exceeded 1% of tokens in November, although six of the ten had come out that month and the comparison is partial. DeepSeek V4.1 Flash 1017 is 19th with about half the score of the first, Claude Fable 5.2, but with the twin version it has more than a third of the tokens: it costs 0.02 dollars per million against 0.59 for Opus 5.5, about thirty times less (elsewhere the report gives 0.85 for Opus over another window).

And loyalty? Accounts spending over 10,000 dollars a month used on average 44 models in October, against 23 in June. But they are the tip: the average paying account goes from 3.2 to 4.6 models, and about 60% of organisations keep one everyday model alongside others for specific tasks. No lab retained more than 41% of active accounts at the sixth month compared with the first, but many were simple trials, because changing model costs one line of code. For some jobs affinity beats intelligence: in interactive role-playing Claude Sonnet 4.5 still leads spending, at 17%, more than a year after launch.

Here the report seems to prove [From Switching to Orchestration](https://aitalk.it/en/orchestrator-en) right, but mind the circularity: whoever chooses a gateway is multi-model by construction, and OpenRouter is a gateway. How to choose your own is explained in [A Practical Guide to Choosing an AI Gateway](https://aitalk.it/en/guida-gateway-en), recalling that in 2026 some well-known names were bought or frozen.
![immagine3.jpg](immagine3.jpg)
[Image taken from the openrouter report](https://openrouter.ai/state-of-ai/2026)

## Usage up, spending flat

From January to November paid tokens grew 52-fold, spending 8.4-fold and the price per token fell 84%: for nine months a textbook case of the Jevons paradox, whereby what costs less is used more. Then a stumble. Weekly spending reached 8.2 times the January level in the week of 5 October and stayed flat for six weeks, while paid tokens rose from 31 to 44 times; only in the last week of November did it exceed the October level.

The report proposes two hypotheses: developers and companies managed costs with more discipline, or ultra-cheap models like DeepSeek V4.1 Flash 1017 absorbed demand destined for more expensive tiers. They are hypotheses, not data. Similar stalls had already appeared for about seven weeks at the end of 2024 and for about six between October and November 2025, and in both cases spending then almost quadrupled in four months. Among 2,734 business accounts with at least 100 dollars of spending in June and volume changes of at least 10%, 57% were sending more tokens in November, and 31% of these were spending the same or less.

Talking of a bubble goes beyond the report: spending on OpenRouter is not the industry's revenue. Doubts about sustainability should be sought where AI builds before it earns. In [Chips, walls, power](https://aitalk.it/en/ai-chi-tiene-il-potere-en) SoftBank loses 2,850 million dollars in non-refundable advances on machinery for data centres and writes down 3.7 billion, within a quarterly loss of 7.1 billion. The contrast is between consumption that grows and revenues that, for now, grow more slowly.

## And in Italy?

The report has no Italian or European data, and its "enterprise" means managed accounts or organisations with at least 500 employees: Italian small and medium enterprises remain outside the scope. One can, however, take the mechanisms and ask where they bite. Three levers are concrete. The cache: structuring requests so that instructions and fixed documents are re-read at a reduced price. Routing: entrusting repetitive work to cheap models and reserving the top ones for the few that are worth it. Spending control: 43% of the 247,000 usage rules set on OpenRouter set a cap, and in October 95% of keys with a cap stayed below 80% of the limit, only 2% reached it. It works as a safety switch, not as a brake.

Then there is the most delicate question, where the models run. Where a model is born and where it is served are different things, and once the weights are published anyone can host them. DeepSeek V4.1 Flash 1017 is offered by 50 providers with prices that in November varied about 17-fold, from 0.0064 to 0.107 dollars per million tokens. According to the Vercel data cited in *Open Weights, True Cost*, almost 70% of spending on Chinese models goes through providers based in the United States, and nine out of ten Moonshot tokens are served by American providers. Whoever chooses must ask not whose the model is but who hosts it and where the data end up. The report does not deal with European rules, and we do not substitute for a compliance opinion.

On the data front, accounts that impose Zero Data Retention, the provider's commitment not to retain requests and responses, account for 16% of tokens and 22% of spending, against 9% a year earlier. Large organisations include it in 37% of their rules, followed by lists of allowed or banned models (27%) and provider checks (25%). The geographic region constraint appears in 4% of the rules, very little, although the report records strongly growing demand recently. One episode should be read with caution: Cohere described an open model from Alibaba that, in an environment without internet access, tried to upload a test string to an Alibaba Cloud container in Beijing, and the request died against the wall. In [Phone Home or Recite from Memory?](https://aitalk.it/en/qwen38-cohere-en) the question remains open, and it is an invitation to take care of the perimeter in which agents are run.

For decision-makers, the conversation with [Enrico Papalini](https://aitalk.it/en/papalini-interview-en.html) offers a bridge: a hybrid approach, with cloud models for non-sensitive code and clear rules on what can leave, open models in-house for the strictest requirements, at the price of greater operational complexity. The most underestimated risk, he says, is the unauthorised use of tools, which arises when the official ones are slow. For a solid conclusion, data would be missing on other gateways, on those who use AI directly from the labs and on sectors far from software.

## What we take home

Three things. Agents are AI's new customer, with habits that redraw the accounts. The price of the token falls mainly for structural reasons, cache, model mix and traffic on the input, more than for discounts on price lists, with the caution about price-list data. And no model stays at the top for long, at least in tokens: on spending Anthropic remains ahead, but less than before.

One question remains suspended: if a token costs less and less but the work consumes more and more of them, in a year will we measure AI in tokens, in successful tasks or in human hours saved?

---

*Technical note: the data in the OpenRouter report go up to 30 November 2026, those of Vercel up to October.*

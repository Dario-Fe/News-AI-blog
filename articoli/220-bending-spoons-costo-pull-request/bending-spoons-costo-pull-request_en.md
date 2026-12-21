---
tags: ["Business", "Generative AI", "Applications"]
date: 2026-12-21
author: "Dario Ferrero"
---

# AI Orchestration: Bending Spoons Does the Math
![bending-spoons-costo-pull-request.jpg](bending-spoons-costo-pull-request.jpg)

*The third-quarter press release contains two numbers for engineers that say more than many discussions about AI: the advantage does not lie in the model chosen, but in the system that governs it. But they must be read carefully, because they show a direction and not the whole picture.*

Almost all of Bending Spoons' growth has been bought, and the [press release on the third quarter of 2026](https://www.businesswire.com/news/home/20261119644909/en/Bending-Spoons-Announces-Q3-2026-Results) admits it without mincing words. Revenue rises to 780 million dollars, 125% more than the previous year, but organic growth stops at 3%. The rest was brought by the companies acquired over the last twelve months: Airtable, AOL, Eventbrite, Harvest, MileIQ, Tractive and Vimeo. More than a classic growth story, it is a machine that buys mature businesses and puts them back in shape.

In the same document, however, two lines appear that have little to do with finance and a great deal to do with engineering: pull requests per engineer and the inference cost per pull request. These are the lines that interest me, because they give real numbers to a thesis I had sketched out in recent months. The question underpinning these pages is simple: if growth is bought, where does the advantage come from? The company answers that it comes from the way it uses AI to transform what it buys, and that way, at least in part, can be read in the numbers.

## The number that wasn't there

A pull request is the formal proposal to add, modify or remove code in a shared repository, the daily unit of work of any development team. According to the press release, since the beginning of 2026 pull requests per software engineer have more than quadrupled, while the inference cost per pull request has roughly halved, after falling by more than 90% from a mid-year peak.

The figure is surprising because listed companies talk about productivity in the abstract, about efficiency and operating leverage, and almost never descend to such a minute unit as the cost of a single code change. A number like that speaks to engineers and investors at the same time, and that is why it can be dismantled from both sides.

The declared mechanism is an internal infrastructure, built on open-source components and independent of any vendor, which the company calls a harness. It automatically chooses the model suited to each task, balancing effectiveness and cost. For most of the work it uses open-weight models hosted in-house; closed models, which are more expensive, step in for the most difficult or risky tasks and to supervise the work of less powerful models. The lesson, if there is one, is not about which model to choose but about everything around it.
![grafico1.jpg](grafico1.jpg)
[Image taken from the official PDF](https://storage.googleapis.com/bsp-talent-websites-bendingspoons-website-docs-public/financials/2026/bsp_ex99-1-20261119-200358.pdf)

## From the model to the router

The press release intersects a path I have taken in three stages. In the first, [I argued](https://aitalk.it/it/switching-task.html) that the right question is not which model is best but what level of capability the task at hand needs: a free or local model for repetitive work, a frontier one only where its advantage can be measured. The choice was human, made by hand, based on cost, difficulty and data sensitivity. In the second, on [Opus 5 overtaking Fable 5](https://aitalk.it/it/fable5-opus5-switching-task), the intuition found confirmation in the behaviour of companies, which, faced with a more expensive and constrained flagship model, shifted spending towards cheaper alternatives. In the third, on 4 November on [Codemotion](https://www.codemotion.com/magazine/it/intelligenza-artificiale/dallo-switching-allorchestrazione-lai-del-futuro-non-sara-un-solo-modello/), the discussion moved from switching to orchestration: it is not enough to choose well, you need a system that routes, delegates, verifies and measures cost from one end of the process to the other.

A newsroom analogy helps. The single model is the all-round reporter, orchestration is the editor-in-chief who knows whom to entrust the news item to, whom the investigation and who must proofread the piece before it comes out. The router is the editor-in-chief. Its work breaks down into three gestures: assign each task to the most suitable model, leave the bulk to small models and call the big ones only when needed, have the work of the small ones checked by a more powerful model. It is my own summary, not an official classification: in the Codemotion article the picture was more nuanced, with selection, routing, cascading, delegation and multi-agent orchestration, and verification appeared as an open problem rather than a solved layer.

## When the thesis meets the data

Here theory meets a company listed on Nasdaq that for 2026 expects between 3.07 and 3.09 billion dollars in revenue. When a group of this scale puts the cost per pull request next to its own accounts, the topic stops being a curiosity for insiders. There are three corroborations: an internal system that decides for each task, a unit-cost metric chosen as a showcase, expensive models used as supervisors. A true cascade, the one in which you try the cheap model and move up only if the result is not good enough, is not declared in the press release: it speaks of choice per task and of supervision, and the detail of how it works is not there.

It is not an isolated case. The [Pragmatic Engineer](https://blog.pragmaticengineer.com/the-pulse-tech-companies-move-to-open-ai-models/) newsletter collects similar accounts: Uber reportedly reduced the cost per request by 34% and the cost per session by 52%, Pinterest speaks of costs below 8% compared with closed models on certain uses, AT&T reportedly cut spending by 56% with a quality drop of around 2%. The guides from [Anthropic](https://www.anthropic.com/engineering/building-effective-agents) and [OpenAI](https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality) go in the same prudent direction: measure a baseline first, route simple steps to small models, add complexity only when the gain is visible, because too much routing only produces overhead.

The honest conclusion is that Bending Spoons confirms the direction, not universal convenience. It shows that routing can cut unit cost; it does not prove that the saving remains net once quality, supervision and complexity are counted. Compared with project anecdotes such as [Astra Flash Orchestrator](https://github.com/ethanplusai/astra-flash-orchestrator), where reductions of between 94 and 98.9% are mentioned on local tests, here at least a group subject to market disclosure obligations is speaking.

## The mathematics of the peak

The most instructive passage is an arithmetic exercise that the press release leaves to the reader. If in January a pull request cost 100, today, with the cost halved, it costs about 50. Saying that from the mid-year peak the cost fell by more than 90% means that those 50 are less than 10% of the peak, so the peak exceeded 500: more than five times the January level and more than ten times today's. With the rounding of that "about half", one stays between four and a half and five and a half times the January level, and the caveat must be stated. In any case, at mid-year every code change cost much more than before, and then the company brought the cost back below the starting level.

A second calculation is the mirror image. If pull requests per engineer are four times as many and each costs half, the inference spending per engineer is at least double that of January. The unit cost falls, the total rises: this happens when an activity spreads because it costs less, and it is good news only if the value produced grows as much as the spending.

The press release does not explain why the cost rose. Technical hypotheses are not lacking: too many tasks sent to closed models before routing learned to distinguish them, longer agent loops that reread the same context and multiply tokens, in-house computing capacity purchased before being fully used, a change in the type of changes requested. That the fluctuations depend on tuning the router is the most elegant hypothesis and the most consistent with the thesis, but it remains a hypothesis.

A cost that collapses by 90% from the peak does not only tell of a saving, it tells of a learning, and the interesting question becomes how much it cost to learn it: how many high bills, how many wasted cycles, how much tuning work before reaching that curve.
![slide1.jpg](slide1.jpg)

## What is missing

Bending Spoons publishes the cost per pull request, but not the pull-request success rate, the cost of repeated attempts, the quality of the code produced, the human review time or the share of errors that escape the checks. These are the measures that really serve to judge an orchestrated workflow, and a unit cost without them is like the odometer of a car whose arrival at destination is unknown. It does not even state whether the figure is adjusted for the size and complexity of the changes, nor what the inference line item includes: for closed models it is the vendor's invoice, for in-house hosted ones it is servers, energy and depreciation, and how they are counted the press release does not say.

The metric then has a flaw known to anyone who has managed a team: when a measure becomes a target it ceases to be a good measure. Smaller and more frequent pull requests push the number up even if the value stays the same, and the cost per pull request suffers from the same ailment. There is moreover no guidance on cost: it is an operational priority, not a commitment verifiable quarter by quarter. AT&T, at least according to the cited account, accompanies the saving with an estimate of the quality drop; here the estimate is missing.

The issue of verification deserves clarity. A system in which a small model writes and a big one checks promises to reread every passage. What remains to be known is how much work it checks, by what criteria and with what error rate. The press release says that closed models supervise the open ones; it does not say on what share of the work nor with what outcome. In other words Bending Spoons measures the cost per pull request, but not the cost per pull request adjusted for quality. It is the first step, not the finish line.

## What to watch now

In the coming quarters it is worth watching, at least on the engineering side, two things, without hazarding forecasts. The first is the cost per pull request, which may continue to fall or stabilize, and which may become a declared target or remain a showcase. The second is quality: will we see success rates, repeated attempts, errors?

Who wins from such a scenario? Those who know how to measure and govern the system, the providers of open-weight models and computing capacity, and those who fear dependence on a single vendor. Who is at risk? The sellers of closed models good for everything, and the companies without data or skills to build their own router, because the entry cost remains high. In the long run it remains open whether an advantage built on ordinary components and interchangeable models can last, given that anyone can copy the idea. In the short term the question is whether other companies will follow the example with similar numbers.

Bending Spoons does not prove that orchestration is always the right choice. It proves that it has become mature enough to be measured, told and discussed in a financial press release, and that is a phase transition, not a destination. It has put on the table a number that the market was not used to seeing. Now the question is whether that number tells the whole story or only the most convenient part.

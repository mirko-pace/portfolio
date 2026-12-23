# Mirko Pace

I'm a statistician turned data and revenue leader, with 15 years in EV charging and online travel (Expedia Group, Hotwire, Hotels.com). I work on pricing, experimentation and machine learning, and I still like to build things myself: mostly in R, Python and SQL, and lately with AI agents.

Here is some of what I've built and written.

## jitprompt: just-in-time instructions for AI agents

The more tasks you give an agent, the longer its instructions get: policies, business logic, product rules, "never do X unless Y". You know the drill. At some point one rule is followed perfectly and the next is forgotten.

[jitprompt](https://jitprompt.com) indexes your docs and skills as they are, and serves the agent only the sections each turn needs, over MCP. I'm the founder and builder.

I also wanted numbers, so I planted 23 business rules in a 300K-token knowledge base and ran the same agent through it three ways:

| | Full prompt | RAG | jitprompt |
|---|---|---|---|
| Rules followed | 50% | 67% | **85%** |
| Cost per conversation | $0.148 | $0.0093 | **$0.0086** |

Of course, results depend on the model: on DeepSeek V4 Flash, the full prompt followed more rules (92% vs 83% at 188K tokens), while jitprompt cost 2.6x less. Both write-ups are public, so feel free to poke holes in them:

- [Prompt stuffing vs RAG vs jitprompt: 23 business rules, 300K tokens](https://jitprompt.com/blog/prompt-stuffing-vs-rag-vs-jitprompt/)
- [Open-weight agents can read the whole manual. Here's what jitprompt still adds](https://jitprompt.com/blog/open-weight-agents-jitprompt/)

## Writing from my day job at EVCS

- **[Augmented synthetic control for field experiments in EV charging](https://mirko-pace.github.io/articles/evcs_acsm_experiments.html)**: how we test pricing changes on a handful of very different charging sites, when a classic A/B test isn't an option. With R code you can use to start your own geo-testing program.
- **[How EVCS diagnoses charging sessions using AI](https://mirko-pace.github.io/articles/introducing_ocppossum.html)**: why I built my first MCP server, and why the logic that must be right every time belongs in code and not in the prompt.

## Smaller projects

- **[House prices with XGBoost](https://github.com/mirko-pace/portfolio/blob/main/Kaggle_HousePrices_AdvRegression-noLog.ipynb)** (Python notebook): the Kaggle regression problem from start to finish, with exploratory analysis, encoding, tuning and holdout evaluation.
- **[Kraken intraday bot](https://github.com/mirko-pace/Kraken-Intraday-Bot)** (Python): a trading bot in about 200 lines. It pulls 1-minute market data, evaluates your rule or model, and places the orders on Kraken.
- **[copythatcode](https://github.com/mirko-pace/copythatcode)** (JavaScript): a small Chrome extension that copies any code block with a click.

## Get in touch

I'm on [LinkedIn](https://www.linkedin.com/in/giovannipace).

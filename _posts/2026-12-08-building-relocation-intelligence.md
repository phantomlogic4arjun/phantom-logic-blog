---
layout: post
title: "Building Relocation Intelligence: Learning Multi-Agent Systems by Building One"
nav_title: "Relocation Intelligence"
date: 2026-12-08
categories: [AI, Multi-Agent Systems]
---

I've been spending quite a bit of time on a new project called **Relocation Intelligence**. The basic idea is to build something that can research places using public data and help understand things like demographics, employment, climate and public safety.

But to be honest, the relocation part is only half the story. What I'm really interested in is figuring out how multi-agent AI systems work, and what it takes to get a bunch of agents to actually work together.

There are already freely available models that can answer relocation questions much better than what I've built so far. I'm well aware of that! I'm not trying to build a better foundation model. I just want to understand what happens behind the scenes when you split a problem across multiple agents and ask them to collaborate.

### A little about the tech

The backend is Python with FastAPI, PostgreSQL and SQLAlchemy. The frontend is React, TypeScript and Vite.

I'm using Ollama as the default so I can run models locally. I've also kept OpenRouter as an optional provider, mainly so I can try different models and see how they behave.

One thing I really want to stick to is a local-first approach. I'd much rather download public datasets, process them, store them in PostgreSQL and have the application work with that local data. I don't want every investigation to depend on a cloud AI service or a real-time API call. Ofcourse, getting fresh data periodically will still require an internet connection.

### The data side of things

Quite a bit of the effort so far has gone into getting the data in shape. Turns out, that is a project in itself!

Some of the sources I've brought in are:

- **U.S. Census and ACS:** Population, age, education, income, poverty and housing. The current ACS import has around 510,000 observations.
- **BLS:** Local Area Unemployment Statistics, currently starting with Pennsylvania and New Jersey.
- **NOAA:** Monthly county-level temperature and precipitation data covering 3,235 counties.
- **FBI Crime Data Explorer:** Monthly agency-level violent crime data for Pennsylvania, covering 2020–2024.

The tricky part is that these datasets don't all describe locations in the same way. Some are county-level, some are metropolitan-level, and others are tied to individual reporting agencies. Getting these to line up is not as straightforward as it sounds.

And I'm trying not to pretend that the data tells us everything. There are gaps in coverage, differences in reporting, and limitations in survey estimates. If the data isn't available, the system should say so instead of making something up.

### So where do the agents come in?

At the moment, there's an orchestrator that coordinates the work, with specialist agents looking after demographics, employment, climate and public safety. There's also a critic role that examines the reports.

The idea is that the orchestrator assigns work, specialists investigate their own areas, and their findings are brought together for review.

I'm also trying to figure out where AI actually makes sense and where it doesn't. For example, I don't need an LLM to calculate an average or validate a geographic identifier. Those things should be handled by ordinary deterministic code. The agents should focus on interpreting and explaining the evidence.

It's still pretty early. Some agents give incomplete responses, some return invalid output, and some research areas simply don't have enough data yet. That's part of the fun (and sometimes frustration) of building this.

### What's next?

I want to spend more time on agent permissions, guardrails, evidence requirements, geographic constraints, output validation and handling failures. I also want to get better at evaluating whether agents are actually doing what they're supposed to do.

More than adding another ten agents, I'd like to understand how to make the existing ones work reliably.

And one thing I don't want to lose sight of is human oversight. The agents can research, explain and challenge findings, but they shouldn't be making the final decision for someone.

For now, this is very much a learning experiment. I'm building the orchestration, delegation, communication and controls myself because I want to understand how all these pieces fit together, not just plug in a framework and hope for the best.

**Humans decide. Evidence informs.**

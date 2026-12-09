---
layout: post
title: "Relocation Intelligence: A Multi-Agent System"
nav_title: "Relocation Intelligence"
date: 2026-12-08
repo_url: "https://github.com/phantomlogic4arjun/RelocationIntelligence"
categories: [AI, Multi-Agent Systems]
---

Imagine someone planning to relocate within the United States. They might want to understand the job market, housing, safety, climate and other factors before deciding where to move.

This is a simple application that aims to help with this.  It brings together data on different locations to build a broader picture of how they compare across these factors.

I try to bring together openly available data on demographics, employment, climate and public safety, sourced through free APIs and stored locally on my machine. Then I use specialized agents to research and explain what the data tells us about different places.

The main goal isn't just to build a relocation tool. I want to learn how multiple agents can collaborate, share findings, question each other's conclusions and work under human guidance.

### My tech stack

The backend is Python with FastAPI, PostgreSQL and SQLAlchemy. The frontend is React, TypeScript and Vite.

Ollama is my default model provider. It allows me to run models locally. I've kept OpenRouter as an optional provider for now. Maybe in the future I will try more capable models and see how they perform.

One thing I really want to stick to is a local-first approach. I love public data - I'd rather download those free datasets, process them, store them in PostgreSQL and have the application work with that local data. 

I don't want every investigation to depend on a cloud AI service or a real-time API call. 

### The data side of things

Quite a bit of the effort so far has gone into getting the data in shape. Turns out, that is a project in itself!

Some of the sources I've brought in are:

- **U.S. Census and ACS:** Population, age, education, income, poverty and housing. The current ACS import has around 510,000 observations.
- **BLS:** Local Area Unemployment Statistics, currently starting with Pennsylvania and New Jersey.
- **NOAA:** Monthly county-level temperature and precipitation data covering 3,235 counties.
- **FBI Crime Data Explorer:** Monthly agency-level violent crime data for Pennsylvania, covering 2020–2024.

The tricky part is that these datasets don't all describe locations in the same way. Some are county-level, some are metropolitan-level, and others are tied to individual reporting agencies. Getting these to line up is not as straightforward as it sounds.

And I'm trying not to pretend that the data tells us everything. There are gaps in coverage, differences in reporting, and limitations in survey estimates. 

If the data isn't available, the system should say so instead of making something up.

### So where do the agents come in?

At the moment, there's an orchestrator that coordinates the work, with specialist agents looking after demographics, employment, climate and public safety. There's also a critic agent that examines other agents' reports.

The idea is that the orchestrator assigns the work, specialists investigate their own areas, and their findings are brought together for review by the critic.

I'm also trying to figure out where these agents actually make sense and where it doesn't. For example, I don't need an LLM to calculate an average or validate a geographic identifier. Those things should be handled by ordinary deterministic code. 

The agents should focus on interpreting and explaining the evidence.

It's still pretty early. Some agents give incomplete responses, some return invalid output, and some research areas simply don't have enough data yet. That's part of the fun (and sometimes frustration) of building this.

### What's next?

I want to spend more time on agent permissions, guardrails, evidence backed findings, geographic constraints, output validation and handling failures. 

I also want to get better at evaluating whether agents are actually doing what they're supposed to do.

More than adding another ten agents, I'd like to understand how to make the existing ones work reliably.

And one thing I don't want to lose sight of is human oversight. The agents can research, explain and challenge findings, but they shouldn't be making the final decision for someone.

For now, this is simply a learning experiment. I'm building the orchestration, delegation, communication and controls myself because I want to understand how all these pieces fit together, not just plug in a framework and hope for the best.

**Humans decide. Evidence informs.**

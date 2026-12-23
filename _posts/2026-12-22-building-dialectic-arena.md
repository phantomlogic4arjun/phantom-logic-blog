---
layout: post
title: "Dialectic Arena: Experimenting with Multi-Agent Interaction"
nav_title: Dialectic Arena
date: 2026-12-22
repo_url: https://github.com/phantomlogic4arjun/DialecticArena
categories:
  - AI
  - Multi-Agent Systems
---

I've been experimenting with an interesting question: what happens when two different AI models are allowed to have a conversation with each other rather than simply responding to a human prompt?

This is a small application where two locally running models interact, exchange ideas, challenge each other's reasoning and explore a topic together.

The goal isn't just to make two models debate. I want to see how their interactions develop, whether they can meaningfully challenge each other, reconsider their positions and take conversations in unexpected directions.

### My tech stack

The backend is C# with ASP.NET Core. The frontend is plain HTML, CSS and JavaScript.

I've kept the application relatively lightweight. For model execution, I've added support for two providers: **Ollama** for running models locally and **OpenRouter** for accessing cloud-hosted models.

At the moment, I've shortlisted two models from each provider.

**Local models (Ollama)**

- Qwen 3 8B
- Gemma 3 4B

**Cloud models (OpenRouter)**

- GPT-OSS 120B
- DeepSeek Flash

I initially started with Qwen and Gemma because they come from different model families and are small enough to experiment with locally.

**Qwen** is developed by Alibaba's Qwen team. The Qwen family includes models of different sizes, with Qwen 3 focusing on reasoning, instruction following, coding and multilingual capabilities.

The 8B version I'm using has approximately 8.2 billion parameters. It supports both thinking and non-thinking modes, although my current application configuration uses non-thinking mode for conversations.

**Gemma** comes from Google DeepMind. The Gemma family builds on research and technology related to Google's Gemini models, making capable models available in smaller, more accessible sizes.

I'm using Gemma 3 4B, which is small enough for local experimentation while still offering useful language and reasoning capabilities.

I later added OpenRouter because I wanted to experiment with larger models without having to run everything on my own machine.

The two cloud models I've selected are **GPT-OSS 120B** and **DeepSeek Flash**. 

Now there is an option to independently select a provider and model. For example, I can have Qwen running locally interact with a cloud-hosted DeepSeek model, or have two cloud models interact with each other.

I've also assigned the participants different personalities and instructions. One is configured as *The Analyst*, while the other plays *The Challenger*. These are roles I've defined in the application, not characteristics of the models themselves.

Under the hood, I've kept the provider communication separate from the interaction logic. Both Ollama and OpenRouter implement the same model-client interface, so the coordinator doesn't need to know which provider is being used.

I've deliberately avoided introducing a large agent framework. I'd rather build the interaction and coordination logic myself so I can understand what's actually happening behind the scenes.

### Two ways of interacting

I currently have two interaction modes.

The first is **Adversarial Debate**. This is a more straight forward interaction where one participant presents an argument and the other challenges it. They are expected to examine assumptions, identify weaknesses, defend their positions and acknowledge valid counter arguments.

The second is **Emergent Interaction**. This is where I wanted to experiment a little more.

I don't necessarily want every conversation to become a debate. Sometimes participants might agree, collaborate, reconsider an earlier position or take the discussion somewhere completely different.

So, in this mode, I don't explicitly instruct them to disagree, persuade each other or reach a conclusion. They are given the conversation history and some general guidance, but the direction of the discussion is left open.

At the moment, a deterministic code handles turn-taking between the participants. Eventually, I'd like to experiment with giving participants more control over how the interaction progresses.

### What I've learned so far

The initial experiments have been interesting, but they've also exposed some limitations.

One thing I noticed is that conversations can become repetitive. The participants sometimes keep circling around the same ideas, rephrasing arguments without really moving the discussion forward.

I've tried improving the system instructions to encourage them to introduce different perspectives, examine actual arguments rather than paraphrasing them, use concrete examples and reconsider their assumptions.

That helped to some extent.

But another problem became quite obvious: **the models sometimes make factual claims without having evidence to support them.**

For example, during a conversation about Kerala governance, one participant made claims about policy outcomes without identifying the actual policies or providing supporting information.

I don't think simply telling a model to be more rigorous is enough. It needs access to relevant information if we expect it to make evidence-backed arguments.

### Evaluating the conversations

I also wanted to add a way to evaluate the conversations themselves.

It's one thing to get two models talking, but how do I know if they're actually having a useful conversation? Are they building on each other's ideas, challenging arguments, introducing new perspectives, or just going around in circles?

For this, I've used **Microsoft.Extensions.AI.Evaluation (11.0.1)** as the foundation and built a custom evaluation component specifically for Dialectic Arena.

The idea is fairly simple. Once a conversation finishes, a separate AI model reviews the entire discussion and evaluates it against a set of criteria.

I'm looking at things like reasoning depth, relevance, originality, how well participants engage with each other's arguments, whether they reconsider their positions, and whether the conversation actually progresses. I also want to look at repetition and how well factual claims are supported.

Each criterion gets a score along with some feedback explaining the assessment. I've also added a structured JSON schema so the results come back in a predictable format that the application can work with.

The evaluator is kept separate from the two participants. It doesn't take part in the conversation or influence what they say. It only reviews the discussion once it's over.

For now, I'm using Qwen 3 8B through Ollama for evaluation. This is independent of the models selected for the Analyst and Challenger, so I can experiment with different model combinations without having to change the evaluator.

Of course, I don't think an AI model scoring another AI model should be treated as an objective measure of reasoning ability. The evaluator can have its own biases and limitations. But I think it's a useful starting point for comparing conversations and understanding what works and what doesn't.

I'd eventually like to use this to compare different models, interaction modes and even different ways of coordinating the participants.

### Bringing external research into the conversation

This is what I want to work on next.

I'm planning to integrate Tavily as an external search provider. Before a conversation begins, the application will retrieve relevant information and provide both participants with access to the same sources.

I still want the actual reasoning to happen locally through Ollama. The external service will initially be responsible for finding information, not generating the participants' arguments.

Later, I'd like to experiment with something more interesting: allowing participants to identify gaps in the discussion and request additional research while the conversation is happening.

I haven't implemented this yet, but I think it could make a meaningful difference to the quality of the interactions.

### What's next?

I want to focus on evidence-backed conversations, source attribution, better interaction patterns and evaluating whether the participants are actually responding to each other's reasoning.

I'd also like to experiment with more adaptive turn-taking rather than having the coordinator always alternate between participants.

I'm particularly interested in comparing structured debate with open-ended interaction and understanding when each approach produces more useful discussions.

As with my other projects, I'm building most of the orchestration and coordination logic myself. I want to understand how these systems work rather than simply plug in a framework and hide the interesting parts.

For now, this is a learning experiment. I don't have any grand conclusions about multi-agent systems yet. I just want to build something, observe what happens, identify what doesn't work and keep improving it.

**Humans Guide. Agents Execute.**


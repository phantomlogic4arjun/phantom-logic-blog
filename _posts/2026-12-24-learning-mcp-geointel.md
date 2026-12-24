---
layout: post
title: "Learning MCP by Building GeoIntel"
nav_title: "Learning MCP with GeoIntel"
date: 2026-12-24
repo_url: "https://github.com/phantomlogic4arjun/GeoIntel"
categories: [MCP, Software Development]
---

To solve real-world problems, agentic systems have to move beyond pure reasoning — they need to discover tools, connect to external services, and execute actions.

But how can these systems connect to different capabilities without requiring a custom integration for every tool or service?

That's where Model Context Protocol (MCP) comes in, and it's what inspired me to build **GeoIntel**.

The goal is to build independent MCP servers that expose specific capabilities, then develop an application that can discover and invoke those capabilities through a common gateway.

Geospatial intelligence is the domain I'm using to experiment with these concepts. But the real focus is to understand MCP from the ground up.

### Why MCP matters in agentic engineering

One thing that becomes clear when building agentic applications is that reasoning is only part of the game.

An AI model can interpret a request, break it into smaller tasks, decide what information it needs, and determine which actions might help. But the model cannot independently access every database, API, application, or external service.

It needs tools.

Developers have traditionally integrated these tools directly into individual applications or agents. That works initially, but as systems grow, integrations become difficult to maintain and reuse. Different agents may end up implementing their own connections to the same services.

This is where MCP becomes important.

It is a standardized wrapper (adapter) around a specific capability — like a database, local file system, weather API, or satellite imagery tool — that speaks a universal protocol so any AI agent can discover and use it without any custom code.

It is like a USB-C for AI agents.

In agentic systems, this creates a useful separation of responsibilities:

- **Models do the reasoning.** It interprets requests, plans tasks, and determines which capabilities are relevant.
- **The MCP client handles communication.** It connects the application to MCP servers and makes their capabilities available.
- **MCP servers expose capabilities.** They provide standardized interfaces to tools, data sources, and external services.
- **The underlying services perform the work.** They retrieve data, execute operations, and return results.

MCP does not make an AI model intelligent, nor does it replace the agent's planning logic. Its importance is that it provides a consistent way for an agentic application to interact with external capabilities.

Instead of building every integration directly into every agent, capabilities can be developed independently and reused by different applications.

That is the architectural idea I wanted to explore with GeoIntel.

### Building independent MCP servers

I started by separating the external capabilities into individual MCP servers.

GeoIntel currently has two:

- **Seismic MCP Server:** exposes earthquake-related functionality using USGS data.
- **Natural Events MCP Server:** exposes natural event information using NASA's EONET service.

Both MCP servers currently use STDIO transport, running as local subprocesses launched by the GeoIntel gateway. This is a local, session-based client-server setup rather than remotely hosted HTTP services. 

The implementation uses the MCP client lifecycle for initialization, tool discovery, and invocation, making it a practical starting point before exploring remote deployments and stateless architectures.

Each server has its own responsibility. It communicates with its underlying data source and exposes selected functionality as MCP tools.

For example, the seismic server provides tools for retrieving recent earthquakes, searching earthquake records, and getting details about a specific event.

The NASA server exposes tools for retrieving available event categories and recent natural events.

The important design decision here is separation.

The seismic server does not need to know anything about the NASA server. The NASA server does not need to know anything about the seismic server. Each can be developed, tested, and maintained independently.

This is one of the things I wanted to understand through implementation: an MCP server is not simply a collection of Python functions. It provides a standardized interface through which another application can discover and invoke those functions.

### Why a gateway?

Once multiple MCP servers are available, another question comes up: how should an application communicate with all of them?

I didn't want the main application to contain separate execution logic for every server.

Instead, GeoIntel uses a common gateway.

The gateway acts as the execution layer between the application and the MCP servers. It receives a request identifying a tool and its arguments, validates the request, connects to the appropriate server, invokes the tool, and returns the result.

This creates a consistent execution path regardless of which MCP server provides the capability.

The distinction is important:

- MCP servers are responsible for exposing capabilities.
- The gateway is responsible for connecting to and executing those capabilities.
- The application decides how to use the returned results.

The gateway also gives the application one place to handle execution concerns rather than duplicating connection and invocation logic throughout the codebase.

As more MCP servers are added, the application can use the same gateway rather than introducing another custom integration for every service.

### Registry and capability discovery

Having multiple servers is useful, but an application also needs to know what capabilities are available.

This led to another part of the project: a capability registry.

The registry stores information about MCP servers and their exposed tools. It allows GeoIntel to search available capabilities and identify which tools might be relevant to a request.

This is particularly interesting for agentic applications.

Imagine asking an application to investigate recent natural hazards. It needs to determine whether earthquake or natural event capabilities are available before it can execute anything.

GeoIntel experiments with separating this process into distinct stages:

1. Discover available capabilities through the registry.
2. Identify tools relevant to the user's request.
3. Select the tools and prepare their arguments.
4. Pass the execution plan to the gateway.
5. Collect and process the returned results.

AI-assisted selection is an additional layer on top of MCP. The protocol provides access to capabilities; the model helps decide which capabilities should be used.

Keeping these responsibilities separate makes the architecture easier to understand and evolve.

### The Stack

The implementation uses Python and the MCP SDK for server development and communication. SQLite stores the capability registry, while Ollama with Qwen3 is used for experimenting with AI-assisted capability discovery and selection.

The project also uses FastAPI-related Python tooling and Streamlit for the application interface, with Folium for geospatial visualization.

These technologies support the experiment, but the main learning objective remains MCP server development, client communication, capability discovery, and execution.

### What's next?

GeoIntel is still evolving. There are plenty of things to improve, particularly around capability discovery, execution reliability, and connecting additional MCP servers.

I also want to experiment further with how an agent can discover tools dynamically rather than relying on integrations that are explicitly wired into its code.

For me, the most valuable part of this project is understanding the architecture behind the interaction:

**Build independent servers. Expose capabilities through MCP. Discover them through a client. Execute them through a common gateway. Let the agent reason about when and how to use them.**

That's the foundation I'm exploring with GeoIntel, and it's a useful step in understanding how larger agentic systems can be designed.

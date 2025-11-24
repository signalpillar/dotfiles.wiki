---
# 47
* "Control structures in programming languages | Control structures in programming languages: from goto to algebraic effects" [on xavierleroy.org](https://xavierleroy.org/control-structures/)

# 44
* Serialisation methods that implement object-capability RPC model: Cap'n Web.

# 41

## Secure API

* "A modern approach to preventing CSRF in Go" [on simonwillison.net](https://simonwillison.net/2025/Oct/15/csrf-in-go/#atom-everything)
---

## Architecture & Design

* "Scaling Systems, Companies, and Careers with Suhail Patel - InfoQ" [on www.infoq.com](https://www.infoq.com/podcasts/scaling-systems-companies-careers/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Architecture+%26+Design)
  * Because software platforms allow systems to easily grow, companies need to invest in them to prevent technology from becoming a blocker to meeting customer needs. This requires all levels of the organization to buy into the need to build tools.
  * Communication is key for making sure future tooling and platform needs are in place when product teams will need them.
  * For your own professional development, as well as being more prepared to have those conversations about future needs, you need to understand new technologies. Attending conferences, such as QCon, allows you to hear from and have discussions with the innovators using the latest tech.
  * As you become a more senior software professional, share your knowledge and teach others. Incidents can be a great way of learning if you break down and explain your thought process and allow others to develop similar gut instincts.
  * At any level, being able to analyze software using first principles will always be necessary. This will be increasingly true to understand and debug something an AI has created.

* "Microservices rules H:7: Design loosely design-time coupled services - part 1" [on premium.microservices.io](https://premium.microservices.io/microservices-rules-7-design-loosely-design-time-coupled-services-part-1/)
* "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl" [on martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

---

## GraphQL

"Viaduct, Five Years On: Modernizing the Data-Oriented Service Mesh | by Adam Miskiewicz | The Airbnb Tech Blog | Sep, 2025 | Medium" [on medium.com](https://medium.com/airbnb-engineering/viaduct-five-years-on-modernizing-the-data-oriented-service-mesh-e66397c9e9a9)

> This runs counter to what many consider to be best practices in GraphQL, which is that GraphQL servers should be a thin layer over microservices that host the real business logic. We’ve created a serverless platform for hosting business logic, allowing our developers to focus on writing business logic rather than on operational issues.

---

## AI

> [context engineering](https://www.thoughtworks.com/insights/podcasts/technology-podcasts/talking-context-engineering) — the art of structuring and routing context so models can reason effectively without overloading or drifting

* "How LinkedIn Built Enterprise Multi-Agent AI on Existing Messaging Infrastructure - InfoQ" [on www.infoq.com](https://www.infoq.com/news/2025/09/linkedin-multi-agent/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Architecture+%26+Design)
  * Designing for human-in-the-loop control ensures trust and safety while enabling agents to operate autonomously when appropriate. 
  * Observability and context engineering have become essential for debugging, continuous improvement, and delivering adaptive, personalized experiences.
    * The architecture implements a two-tier observability strategy addressing the unique challenges of debugging non-deterministic agent systems. Pre-production environments use [LangSmith](https://www.langchain.com/langsmith) for rich execution tracing and developer introspection, while production relies on [OpenTelemetry](https://opentelemetry.io/) for structured, privacy-compliant monitoring integrated with LinkedIn's existing observability stack. This hybrid approach enables developers to iterate quickly while maintaining enterprise-grade reliability and compliance.
  * Finally, adopting open protocols is critical to enabling interoperability and avoiding fragmentation as agent ecosystems grow.

* "Why context engineering is like teaching AI to skip stones | Thoughtworks" [on www.thoughtworks.com](https://www.thoughtworks.com/insights/blog/generative-ai/why-context-engineering-is-like-teaching-AI-to-skip-stones)
  * compliance-aware orchestration
### MCP

> Think of **MCP** like a USB-C port for AI applications, which captures the goal of uniform connectors with minimal client glue.

"**Roadmap** - Model Context Protocol" [on modelcontextprotocol.io](https://modelcontextprotocol.io/development/roadmap)

* "Knowledge Graph Memory MCP Server by Anthropic | PulseMCP" [on www.pulsemcp.com](https://www.pulsemcp.com/servers/modelcontextprotocol-knowledge-graph-memory)

### MCP Registry

> **MCP Registry** — an open catalog and API for publicly available MCP servers

* federated discovery rather than a single-walled list
* Centralized discovery raises questions about curation, governance, and schema drift across public and private sub-registries.
* MCP clients can query the registry API, filter by capability or policy, then install servers without copying manifests by hand

* "Introducing the **MCP Registry** - InfoQ" [on www.infoq.com](https://www.infoq.com/news/2025/09/introducing-mcp-registry/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Microservices)
* "agentgateway/agentgateway: Next Generation Agentic Proxy for AI Agents and MCP servers" [on github.com](https://github.com/agentgateway/agentgateway)
  * [ ] watch the intro video
  * gentgateway offers a **single ingress** where platform teams can **enforce** authN/Z, rate limits, and request inspection across heterogeneous agent frameworks while emitting telemetry via OpenTelemetry.

### A2A

[A2A](https://github.com/a2aproject/A2A)

A2A remains a more experimental protocol, focusing specifically on enabling seamless collaboration between different AI agents. A2A addresses the challenges of agents discovering each other's capabilities, negotiating task delegation, and coordinating complex workflows that span multiple specialized agents.

---

## IDP

* "Pinterest Unifies Engineering Tools with New Pinconsole Platform - InfoQ" [[https://www.infoq.com/news/2025/09/pinterest-pinconsole-unified-idp/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=Architecture+%26+Design][on www.infoq.com]]
* https://github.com/backstage/backstage
---

## Design System

* "Welcome to Gestalt - Gestalt" [on gestalt.pinterest.systems](https://gestalt.pinterest.systems/home)
---

## Consumerism

* "What I learned about KVMs and USB switches | The Art Of Not Asking Why" [on taonaw.com](https://taonaw.com/2025/09/18/what-i-learned-about-kvms.html)
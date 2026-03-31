# Enterprise Multi-Agent AI Platform
> A modern, production-oriented, near enterprise production-ready AI agent system built on Microsoft Azure.

## Overview
This is my personal, production-oriented multi-agent AI platform inspired by modern Azure agent architecture patterns and adapted into a practical enterprise-ready design.

It is designed for:
- enterprise internal copilots
- multi-agent workflow orchestration
- auditable task execution
- tool-enabled agent collaboration
- secure deployment in Azure
- real-world integration between data engineering and AI agent applications

Unlike many demo-only agent projects, this system is intentionally designed to be **near enterprise production-ready**:
- clear separation between frontend, backend, and tool protocol layer
- auditable plan-based execution
- human-in-the-loop approval and clarification flows
- pluggable MCP tools
- Azure-native deployment model
- production-friendly networking direction
- monitoring, governance, and scale considerations built into the architecture

---

## Why this project is different

### 1. It is not a toy chat app
This is not just a single LLM chatbot with a UI.  
It is a **multi-agent execution platform** with:
- team-based agent composition
- orchestration manager
- plan creation and persistence
- streaming intermediate outputs
- approval gates
- clarification loops
- tool calling through MCP

### 2. It connects data engineering and AI agents
A major design highlight is that **Azure AI Search is not fed from Azure Storage in the main story here**.  
Instead, the knowledge path is centered on **Microsoft Fabric / OneLake**, which helps bridge the gap between:
- enterprise data platforms
- searchable knowledge systems
- practical AI agent execution

This matters because it moves the project closer to how real enterprises work:
- data engineering teams build and govern data in Fabric
- AI systems retrieve from governed enterprise data
- agents can act on top of that knowledge instead of being isolated demos

### 3. It uses the latest Microsoft AI platform direction
This architecture is aligned with **Azure AI Foundry / Microsoft Foundry**, which is now the platform for:
- building AI applications
- managing and hosting agents
- connecting models, tools, and knowledge
- governing and monitoring AI workloads at scale

In simple terms:

> Azure AI Foundry is the platform layer.  
> The agents are the workers.  
> The orchestration is the execution engine.  
> The MCP layer is the tool marketplace.  
> The data layer is the enterprise memory.

---

## Core Architecture

### Main components
- **Frontend**: user-facing web application
- **Backend**: orchestration API, planning, session and task management
- **MCP Server**: tool protocol layer for external actions and integrations
- **Azure AI Foundry**: agent platform and model/runtime integration
- **Azure AI Search**: enterprise retrieval layer
- **Microsoft Fabric / OneLake**: knowledge source for indexing and retrieval
- **Cosmos DB**: operational state, plans, sessions, execution metadata
- **Azure Container Apps**: backend and MCP hosting
- **Azure App Service**: frontend hosting
- **Azure Monitor / Application Insights**: observability

---

## High-Level Flow Logic (Mermaid)

```mermaid
flowchart TD
    U[User] --> FE[Frontend Web App]
    FE -->|HTTP request| BE[Backend API]

    BE --> AUTH[Identity / Session Resolution]
    AUTH --> TEAM[Current Team Resolution]
    TEAM --> PLAN[Create Plan + Persist State]
    PLAN --> ORCH[Build or Refresh Orchestration]

    ORCH --> MANAGER[Manager Agent]
    MANAGER --> A1[Specialist Agent A]
    MANAGER --> A2[Specialist Agent B]
    MANAGER --> A3[Proxy / Human Clarification Agent]

    A1 --> SEARCH[Azure AI Search]
    SEARCH --> FABRIC[Microsoft Fabric / OneLake]

    A2 --> MCP[MCP Server]
    MCP --> TOOLS[Business Tools / External Services / APIs]

    A3 --> HUMAN[Human Approval / Clarification]

    MANAGER --> STREAM[Streaming Events]
    STREAM --> WS[WebSocket Channel]
    WS --> FE

    BE --> COSMOS[Cosmos DB]
    ORCH --> COSMOS
    PLAN --> COSMOS
```
## Improved Enterprise Network Architecture (Mermaid)

```mermaid
flowchart LR
    USER[Enterprise User on VPN / Corporate Network]
    DNS[Corporate DNS / Private DNS Resolution]
    FEP[Frontend Private Endpoint]
    FE[Frontend App Service]
    VNETI[VNet Integration Subnet]
    BE[Backend on Azure Container Apps]
    MCP[MCP on Azure Container Apps]
    SEARCH[Azure AI Search]
    FABRIC[Microsoft Fabric / OneLake]
    KV[Key Vault / Internal Azure Services]

    USER --> DNS
    DNS --> FEP
    FEP --> FE
    FE --> VNETI
    VNETI --> BE
    BE --> MCP
    BE --> SEARCH
    SEARCH --> FABRIC
    BE --> KV
```

### Network design intent

This is the improved enterprise direction:

* users access the frontend through a **private endpoint**
* frontend uses **VNet integration** for private outbound calls
* backend and MCP are private-facing service layers
* AI Search and supporting services are treated as internal dependencies
* the architecture supports enterprise DNS, VPN, and private networking patterns

---

## Execution Model

### What happens during a request

1. User submits a task from the frontend
2. Backend resolves identity and current team
3. A new plan is created and stored
4. Orchestration is created or refreshed
5. Manager agent coordinates specialists
6. Specialists retrieve knowledge, use tools, or request clarification
7. Intermediate outputs stream back to the frontend
8. Human approval can pause execution when needed
9. Final result is returned and persisted

### Why this matters

This gives the system:

* traceability
* control
* structured execution
* recoverability
* better UX than blocking synchronous agent calls

---

## Why this is near enterprise production-ready

### Production-oriented strengths

* **multi-service separation**

  * frontend, backend, and tool layer are cleanly separated
* **orchestration-first design**

  * not just prompt chaining, but managed multi-agent execution
* **stateful plan model**

  * requests become tracked execution units
* **human-in-the-loop**

  * approval and clarification are part of the core design
* **streaming UX**

  * users do not wait in the dark while the system runs
* **tool isolation**

  * MCP keeps tool integrations separate from agent logic
* **Azure-native deployment**

  * App Service + Container Apps + Foundry + Search + Cosmos DB
* **observability-friendly**

  * monitoring can be enabled as part of the infrastructure design
* **network-hardening direction**

  * architecture supports migration toward enterprise private networking

### What makes it modern

* multi-agent orchestration instead of single-agent chat
* Azure AI Foundry-aligned runtime model
* MCP for tool interoperability
* Fabric-to-Search-to-Agent knowledge path
* streaming execution events
* modular cloud infrastructure
* production-style separation of control plane, execution plane, and tool plane

---

## Technology Stack

### AI / Agent Layer

* Azure AI Foundry
* Foundry Agent Service
* Azure OpenAI models
* Multi-agent orchestration
* MCP-based tool calling

### Knowledge Layer

* Azure AI Search
* Microsoft Fabric / OneLake

### Application Layer

* React frontend
* Python backend
* WebSocket streaming
* FastAPI-style API architecture
* MCP server for tool exposure

### Cloud / Infra Layer

* Azure App Service
* Azure Container Apps
* Azure Cosmos DB
* Azure Monitor / Application Insights
* Bicep-based infrastructure
* azd-driven deployment workflow

---

## Key Design Decisions

### Frontend on App Service

The frontend is treated as a web entry point, so App Service is a natural fit.

### Backend and MCP on Container Apps

These are service-style workloads:

* API-oriented
* container-first
* internal-service friendly
* better aligned with microservice-style hosting

### Fabric as the knowledge source

This is a strategic decision:

* enterprise data engineering often already lives in Fabric
* AI Search can index from the governed data estate
* agents consume real enterprise knowledge instead of isolated file dumps

### Plans before execution

Requests are persisted as plans before orchestration runs.
This improves:

* auditability
* traceability
* state management
* execution recovery

---

## Example Enterprise Use Cases

* internal enterprise assistant
* policy and compliance copilots
* HR onboarding automation
* IT support orchestration
* procurement and operations workflows
* knowledge-grounded multi-step task execution
* agent-driven business process automation

---

## Repository Structure

```text
src/
  frontend/      # User-facing web application
  backend/       # Planning, orchestration, APIs, execution state
  mcp_server/    # Tool layer exposed through MCP

infra/
  main.bicep
  modules/
    ai-project.bicep
    ai-services-deployments.bicep
    aifp-connections.bicep
    virtualNetwork.bicep
    web-sites.bicep
    web-sites.config.bicep
```

---

## What I would improve next

* stricter enterprise-grade ACL / RBAC / ABAC
* full private endpoint rollout for frontend and dependent services
* stronger policy enforcement for team and tool access
* richer audit packaging
* more explicit production secrets strategy
* deeper Fabric governance integration
* environment-specific deployment profiles

---

## Summary

This project is a **modern Azure-native multi-agent platform** designed to be much closer to real enterprise deployment than a typical agent demo.

Its strongest ideas are:

* multi-agent orchestration instead of single-agent chat
* human approval and clarification built into execution
* MCP-based tool extensibility
* Fabric-to-Search-to-Agent knowledge flow
* cloud-native deployment and scaling model
* strong architecture for enterprise internal AI applications

In short:

> This is not just an LLM app.
> It is a near enterprise production-ready agent platform.


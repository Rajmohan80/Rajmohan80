# Hi, I'm Rajmohan 👋

**I build AI systems for enterprise voice and network infrastructure** — RAG pipelines, MCP servers, and agentic tool integration, built on deep enterprise experience in contact center and network architecture (CCIE Collaboration #55207, CCDE Specialist).

My background is in the infrastructure these systems run on — contact center platforms, SIP trunks, and enterprise networks — so the tools I build are designed around how that infrastructure works.

## 🔧 What I'm building
**[agentic-aiops](https://github.com/Rajmohan80/agentic-aiops)** — AI agent for network operations on Google Cloud.
An engineer asks about a lab network in plain English; an AI model picks router commands (BGP, OSPF, routes, interfaces, ping) through an MCP server, runs them on three FRRouting routers, and answers from the live output. Router changes stop and wait for an explicit YES CONFIRM. Includes the architecture, lab setup steps, test sessions, and results, including what failed.


**[claude-mcp-cc-provisioning](https://github.com/Rajmohan80/claude-mcp-cc-provisioning)** — AI-driven Cisco Webex Contact Center provisioning via Claude Desktop and ACP. Customer requirements → Excel design workbook → 9 MCP tool calls → live IVR. No Control Hub clicks required.

**[mcp-for-cisco](https://github.com/Rajmohan80/mcp-for-cisco)** — A technical guide to the Model Context Protocol for Cisco network and contact center engineers. 23 chapters covering Catalyst Center, SD-WAN, Webex and Contact Center, with working code examples and a field troubleshooting guide mapping Cisco CLI commands to their MCP equivalents. Written with AI assistance.

**[wxcc-slm](https://github.com/Rajmohan80/wxcc-slm)** — Domain-specific AI assistant for Cisco Webex Contact Center solution design.
RAG pipeline (BGE-M3 embeddings + Qdrant vector store), 9-step LangGraph intent flow, and an MCP server with 11 tools — capacity calculator, compliance checker, HLD generator. Answers solution design questions from Cisco reference material instead of guessing.

**[wxcc-slm-evals](https://github.com/Rajmohan80/wxcc-slm-evals)** — RAGAS evaluation harness for the wxcc-slm pipeline. 27-question golden test set from Cisco Tier-1 corpus, scored on faithfulness, answer relevancy, context precision, and context recall. Adversarial hallucination-resistance testing

**[project-acp](https://github.com/Rajmohan80/project-acp)** — Agentic Control Plane: governed MCP server for AI agent access to enterprise tools.
OAuth 2.1 scope enforcement, policy-based access control, and full audit logging. Serves Webex Contact Center knowledge and Cisco SD-WAN topology tools (path finding, device role lookup) to AI agents under policy.

**[abhavtech](https://github.com/Rajmohan80/abhavtech)** — Enterprise reference design portfolio.
Multi-region SD-WAN, SASE, SD-Access, and UC infrastructure design documentation.

**Next up:** BYOVA — Bring Your Own Voice Agent integration for cloud contact center platforms.

## 🧰 Stack

- **AI/ML:** Python, RAG (embeddings, chunking, vector retrieval), LangGraph, LangChain, MCP / A2A, FastMCP, Qdrant, OAuth 2.1
- **Voice & Contact Center:** Cisco Webex Contact Center, CCAI, UCCX, Five9, Avaya (migration), CUCM, Webex Calling, MS Teams Direct Routing, SBC architecture, SIP trunking, IVR/routing design
- **Network:** Cisco Catalyst SD-WAN, Catalyst Center, SASE, QoS, BGP/OSPF, VXLAN/EVPN, Ansible

## 📌 Background

Enterprise Voice & Contact Center Architect across AT&T and HCL — large-scale UC transformation spanning 200+ sites and 200,000+ endpoints, Avaya→Five9 and CUCM→Teams migrations, global ISDN→SIP programmes.

**Certifications:** CCIE Collaboration #55207 · CCDE Specialist · Cisco AI Technical Practitioner

## 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/rajmohanmangattu) · rajmohan80@gmail.com

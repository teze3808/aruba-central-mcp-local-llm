# Aruba Central MCP with a local LLM

A hands-on guide for customers and partners evaluating **HPE-hosted Aruba Central MCP** with a local model such as Qwen. This is an independent lab guide, not an HPE product or a repository for the MCP server.

## How a question travels

![Animated flow: Bionic uses Qwen locally, calls the HPE-hosted MCP service over HTTPS, and receives live evidence from Aruba Central](assets/central-mcp-flow.gif)

**Bionic ⇄ local Qwen** stays on your workstation. **Bionic ⇄ HPE-hosted MCP ⇄ Aruba Central** is the tool and data path. The model proposes the tool call; Bionic sends it, receives the results, and passes them back to local Qwen for the answer.

## Why pair hosted MCP with local inference?

| Layer | Where it runs | What it does |
| --- | --- | --- |
| **Qwen + MCP client** | Your Mac or approved workstation | Interprets the question, chooses tools, and summarizes the results locally. |
| **Aruba Central MCP** | HPE | Provides the supported tools and calls Aruba Central within your authorized scope. |
| **Aruba Central** | HPE | Supplies network inventory, status, and other supported operational data. |

**HPE runs, upgrades, and maintains the MCP service.** Your team does not have to deploy a self-hosted Central MCP process or maintain its runtime and dependencies. Your local model can answer supported questions without calling a cloud-model API such as ChatGPT, Claude, Gemini, or Grok. This can avoid external LLM per-token charges for these queries; factor in local hardware, runtime support, electricity, and any applicable HPE subscription or service requirements.

Local inference is **not** offline or air-gapped: the MCP client still connects to HPE, and returned network data is processed by your local client/model. Check client telemetry, diagnostics, local chat history, and any cloud fallback separately. Follow your organization's approval and retention policies.

## Quick start: Bionic + Qwen

**What I tried in the lab:** I attached the authorized setup PDF in Bionic and typed `help me to setup mcp`. Bionic guided the configuration, and I entered the Central bearer access token in its protected input, not in the chat. I then checked that the server was connected and ran a read-only query. The equivalent manual checks are below. Use only a guide you are authorized to share with that client, and review any proposed configuration before applying it.

1. Confirm hosted MCP access and use the tenant endpoint and authentication instructions provided by your HPE contact. Confirm availability and approved clients for your environment; this lab is not a support or GA statement.
2. In [LM Studio Bionic](https://lmstudio.ai/docs/bionic/models), choose a tool-capable model from the **Local** model picker. The lab model was **Qwen4 35B A3B, 4-bit MLX**. Start with a small query if you are comparing models.
3. In the client's MCP settings, add the authorized server with **Streamable HTTP** and the authentication specified by HPE. Where bearer authentication is required, use the access token in the client's protected input. Never put a token in chat, screenshots, or version control. No endpoints or credentials are included here.
4. Use a **read-only identity** with the minimum Central permissions. Enable only the tools you need and leave cloud model routing and unrelated agent tools off for this test. Prompt wording is not an access control.
5. Run the AP status prompt below. In the tool trace, verify that the server returned data, the model counted the records correctly, and the client stopped when there was no next page.

## Read-only prompts to try

| Task | Example prompt | What to verify |
| --- | --- | --- |
| **AP status** | “How many APs are online or offline?” | Distinguish an estate-wide total from a single page. |
| **AP-to-switch mapping** | “Which switch port is DEMO-AP-01 connected to?” | Check the neighbor record; do not infer the port from a name or an IP. |
| **Site health** | “Any critical alerts at DEMO-SITE right now?” | Do not present a current snapshot as a seven-day trend. |
| **Client onboarding** | “At DEMO-SITE, where did clients get stuck joining Wi-Fi today?” | Check site and time filters and whether data exists for each stage. |
| **Firmware review** | “Which APs are on a different firmware version?” | Check completeness, and group unknown versions separately. |
| **Inventory for reporting** | “How many APs do we have of each model?” | For scheduled exports, paginate and count in code; pass the model only a compact summary. |

Prompts beyond AP status and the existing topology example are starting points; actual operation availability depends on your permissions and service. A tool may return a useful current snapshot without providing root cause or historical evidence.

## Lab evidence

> **Prompt:** “How many APs are online or offline?”
>
> **Bionic reply (captured):** From the latest AP inventory fetch:
>
> 🟢 Online: 24 APs  
> 🔴 Offline: 1 AP  
> Total: 25 APs (96% online)

![Redacted Bionic lab aggregate showing 25 total access points, 24 online and 1 offline](assets/ap-status-lab.svg)

In the lab, Bionic used local Qwen and the hosted Central MCP to retrieve the AP inventory. The tool-backed read used `getAccessPointsV1`, returned one complete page, and reported `next: null`. The one-line question was a follow-up in that same session and returned the same numbers; it was not a separate fresh-connect test or a benchmark. Only aggregate counts are shown. Device names, addresses, site identifiers, and raw payloads are excluded.

An earlier Bionic query also returned an AP-to-switch-port mapping and produced an editable topology drawing. A sanitized illustration of the shape of that output: **DEMO-AP-01 → DEMO-SW-01 → port 1/1/7** (illustrative identifiers and port, not live topology). Confirm the neighbor record before treating a model's answer as fact.

## Further reading

- [HPE Aruba Networking New Central Developer Hub](https://developer.arubanetworks.com/new-central/)
- [HPE Aruba Networking: Managing access tokens](https://developer.arubanetworks.com/new-central/docs/generating-and-managing-access-tokens)
- [Bionic: Choose a local, cloud, or remote model](https://lmstudio.ai/docs/bionic/models)

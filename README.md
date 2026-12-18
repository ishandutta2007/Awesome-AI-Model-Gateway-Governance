<div align="center">

![Awesome AI Model Gateway & Governance Banner](assets/banner.svg)

# 🚀 Awesome AI Model Gateway & Governance

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**The definitive, curated directory of Open-Source & SaaS AI Model Gateways, Unified LLM Proxies, AI Guardrails, Semantic Caching, Observability, and FinOps Governance Platforms.** 🌟 *Star this repo if you find it useful!* 🌟

</div>

---

## 📑 Contents

- [🔓 Open-Source Software](#-open-source-software)
  - [🔀 Unified LLM Proxies, Gateways & Model Routers](#-unified-llm-proxies-gateways--model-routers)
  - [☁️ Cloud-Native & Envoy-Based AI API Gateways](#️-cloud-native--envoy-based-ai-api-gateways)
  - [🛡️ AI Guardrails, Security Firewalls & Policy Governance Proxies](#️-ai-guardrails-security-firewalls--policy-governance-proxies)
  - [📊 AI Gateway Observability, Cost Tracking & Semantic Caching](#-ai-gateway-observability-cost-tracking--semantic-caching)
  - [🖥️ Self-Hosted Inference Routers & Local Model Gateways](#️-self-hosted-inference-routers--local-model-gateways)
- [💼 SaaS / Hosted Platforms](#-saas--hosted-platforms)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)
- [📄 License](#-license)

---

## 🔓 Open-Source Software

### 🔀 Unified LLM Proxies, Gateways & Model Routers

* [LiteLLM Proxy](https://litellm.ai) [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers) - Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ LLMs with virtual keys, RBAC, spend budgets, load balancing, and guardrails. ([Source Code](https://github.com/BerriAI/litellm))
* [New API](https://github.com/Calcium-Ion/new-api) [![GitHub_Stars](https://img.shields.io/github/stars/Calcium-Ion/new-api?style=social&color=white)](https://github.com/Calcium-Ion/new-api/stargazers) - Feature-rich open-source AI model gateway and asset management system supporting token billing, model routing, and multi-channel load balancing.
* [One API](https://github.com/songquanpeng/one-api) [![GitHub_Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers) - Open-source LLM API management and distribution gateway unifying multiple model providers behind a single key with quota and user governance.
* [Portkey AI Gateway](https://portkey.ai) [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers) - Blazing-fast open-source AI gateway written in TypeScript supporting 250+ models, automatic retries, fallbacks, semantic caching, and multimodal routing. ([Source Code](https://github.com/Portkey-AI/gateway))
* [TensorZero](https://tensorzero.com) [![GitHub_Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers) - Open-source industrial-grade LLM gateway, observability, and optimization engine written in Rust with built-in experimentation and feedback loops. ([Source Code](https://github.com/tensorzero/tensorzero))
* [Bifrost (Maxim AI)](https://github.com/maximhq/bifrost) [![GitHub_Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers) - Ultra-low-latency open-source AI gateway written in Go featuring drop-in OpenAI/Anthropic compatibility, automatic failover, and semantic caching.
* [RouteLLM (LMSYS)](https://github.com/lm-sys/RouteLLM) [![GitHub_Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers) - Open-source framework for serving and evaluating ML-driven LLM routers that dynamically optimize cost versus quality across strong and weak models.
* [BricksLLM](https://github.com/bricks-cloud/BricksLLM) [![GitHub_Stars](https://img.shields.io/github/stars/bricks-cloud/BricksLLM?style=social&color=white)](https://github.com/bricks-cloud/BricksLLM/stargazers) - Cloud-native enterprise LLM gateway written in Go offering fine-grained rate limits, cost tracking, and API key management.
* [ai-panel](https://github.com/ai-dashboad/ai-panel) [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) - MIT-licensed, self-hosted AI API gateway and token relay written in Go (Kratos) and React. Provides OpenAI and Anthropic compatibility with cross-protocol conversion, multi-upstream key pools with automatic failover, RPM/TPM rate limits, and prepaid usage billing. Deployable with Docker.

### ☁️ Cloud-Native & Envoy-Based AI API Gateways

* [Kong Gateway (OSS) with AI Plugins](https://konghq.com) [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Cloud-native API gateway featuring open-source AI Proxy, AI Prompt Guard, AI Rate Limiting, and semantic routing plugins. ([Source Code](https://github.com/Kong/kong))
* [Apache APISIX](https://apisix.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - High-performance open-source API gateway built on NGINX and LuaJIT with native `ai-proxy`, token rate-limiting, and LLM load-balancing plugins. ([Source Code](https://github.com/apache/apisix))
* [Higress (Alibaba)](https://higress.cn) [![GitHub_Stars](https://img.shields.io/github/stars/alibaba/higress?style=social&color=white)](https://github.com/alibaba/higress/stargazers) - Cloud-native open-source API gateway powered by Istio and Envoy offering AI proxy, token throttling, and multi-model fallback capabilities. ([Source Code](https://github.com/alibaba/higress))
* [Arch Gateway (Katanemo)](https://github.com/katanemo/archgw) [![GitHub_Stars](https://img.shields.io/github/stars/katanemo/archgw?style=social&color=white)](https://github.com/katanemo/archgw/stargazers) - Intelligent open-source prompt and edge gateway built on Envoy for intent-based routing, function calling, and agentic guardrails.
* [kgateway (formerly Gloo Gateway)](https://kgateway.dev) [![GitHub_Stars](https://img.shields.io/github/stars/kgateway-dev/kgateway?style=social&color=white)](https://github.com/kgateway-dev/kgateway/stargazers) - CNCF open-source Kubernetes-native API gateway and AI gateway supporting prompt enrichment, guardrail webhooks, and MCP routing. ([Source Code](https://github.com/kgateway-dev/kgateway))
* [Envoy AI Gateway](https://aigateway.envoyproxy.io) [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers) - Official open-source AI gateway built on Envoy Proxy providing token-based rate limiting, upstream authorization, and multi-provider routing. ([Source Code](https://github.com/envoyproxy/ai-gateway))

### 🛡️ AI Guardrails, Security Firewalls & Policy Governance Proxies

* [Open Policy Agent (OPA)](https://openpolicyagent.org) [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - General-purpose policy engine for enforcing fine-grained RBAC, model allowlists, and data residency rules at the AI gateway layer. ([Source Code](https://github.com/open-policy-agent/opa))
* [Microsoft Presidio](https://microsoft.github.io/presidio/) [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers) - Open-source context-aware PII detection and anonymization engine commonly paired with AI gateways to redact sensitive data before external API calls. ([Source Code](https://github.com/microsoft/presidio))
* [Guardrails AI](https://guardrailsai.com) [![GitHub_Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers) - Open-source Python framework and server for validating LLM inputs and outputs against structural, compliance, and hallucination risk policies. ([Source Code](https://github.com/guardrails-ai/guardrails))
* [NeMo Guardrails (NVIDIA)](https://github.com/NVIDIA/NeMo-Guardrails) [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers) - Open-source toolkit by NVIDIA for adding programmable topical, safety, fact-checking, and jailbreak guardrails in front of LLM gateways.
* [Purple Llama / Llama Guard (Meta)](https://github.com/meta-llama/PurpleLlama) [![GitHub_Stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=social&color=white)](https://github.com/meta-llama/PurpleLlama/stargazers) - Open-source AI safety and cybersecurity evaluation suite including Llama Guard for input/output content moderation.
* [LLM Guard (Protect AI)](https://llm-guard.com) [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers) - Comprehensive open-source security toolkit and proxy middleware for sanitizing prompts, detecting prompt injections, and redacting PII. ([Source Code](https://github.com/protectai/llm-guard))

### 📊 AI Gateway Observability, Cost Tracking & Semantic Caching

* [Langfuse](https://langfuse.com) [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers) - Open-source LLM engineering platform integrating with LiteLLM and AI gateways for nested trace inspection, cost analytics, and prompt governance. ([Source Code](https://github.com/langfuse/langfuse))
* [GPTCache (Zilliz)](https://github.com/zilliztech/GPTCache) [![GitHub_Stars](https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white)](https://github.com/zilliztech/GPTCache/stargazers) - Open-source semantic cache library for storing and retrieving LLM responses based on vector similarity to cut gateway latency and API costs.
* [OpenLLMetry (Traceloop)](https://github.com/traceloop/openllmetry) [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - OpenTelemetry-based observability extensions for LLM applications, tracking latency, token usage, and gateway routing spans.
* [Helicone](https://helicone.ai) [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers) - Open-source LLM observability gateway logging requests, latency, token spend, user rate limits, and custom properties via a single proxy URL change. ([Source Code](https://github.com/Helicone/helicone))
* [OpenLIT](https://openlit.io) [![GitHub_Stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers) - OpenTelemetry-native AI observability and FinOps platform capturing gateway traces, token costs, and guardrail violations. ([Source Code](https://github.com/openlit/openlit))

### 🖥️ Self-Hosted Inference Routers & Local Model Gateways

* [Ollama](https://ollama.com) [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers) - Leading open-source local model runner exposing an OpenAI-compatible API endpoint easily managed behind LiteLLM or Open WebUI. ([Source Code](https://github.com/ollama/ollama))
* [vLLM](https://docs.vllm.ai) [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) - High-throughput, memory-efficient open-source LLM inference and serving engine with an OpenAI-compatible API server. ([Source Code](https://github.com/vllm-project/vllm))
* [LocalAI](https://localai.io) [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers) - Free, open-source drop-in OpenAI API replacement for running LLMs, embeddings, and audio models locally on consumer hardware. ([Source Code](https://github.com/mudler/LocalAI))
* [vLLM Production Stack / AIBrix](https://github.com/vllm-project/production-stack) [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/production-stack?style=social&color=white)](https://github.com/vllm-project/production-stack/stargazers) - Cloud-native open-source control plane for vLLM offering KV-cache-aware routing, distributed inference load balancing, and GPU autoscaling.

---

## 💼 SaaS / Hosted Platforms

### 📈 Sector Overview & Market Dynamics

The **AI Gateway & Governance** sector is estimated at **$0.88 billion to $4.8 billion** (depending on whether pure-play enterprise AI gateways or broader edge/inference routing infrastructure are included), growing at a **20%–29% CAGR**. The market exhibits a **hybrid structure**: **moderately to highly fragmented** at the developer and specialist startup layer (with many open-source and point-solution routers competing), while **increasingly concentrated** at the enterprise and cloud-native layer as hyperscalers (AWS, Microsoft, Google) and major infrastructure platforms bundle gateway, security, and governance capabilities.

| Product | Description | Pricing (Starting Paid Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Google Cloud Apigee AI Gateway & Model Armor](https://google.com) | Enterprise API management and AI security gateway protecting LLM endpoints against prompt injection, jailbreaks, and sensitive data leaks. | Model Armor: $0.10–$1.50 per 1M tokens; Apigee: pay-as-you-go per proxy/hour | Model Armor: 2M tokens/month free forever; Apigee: 60-day free evaluation trial | ~$3.6T–$4.1T market cap ($400B+ annual revenue, Alphabet Inc.) |
| [Azure AI Content Safety & API Management GenAI Gateway](https://microsoft.com) | Enterprise Azure governance solution combining token-limit policies, semantic caching, load balancing, and real-time harm filtering. | $150/month (APIM Basic v2) or $500/month (dedicated AI Gateway, 10M reqs) | 10,000 free AI Gateway requests/month; APIM Consumption tier: 1M calls/month free | ~$3.5T market cap ($331.8B FY26 revenue, Microsoft) |
| [AWS Bedrock Guardrails & Model Invocation Logging](https://amazon.com) | Managed cloud governance layer enforcing content filters, denied topics, PII redaction, and CloudWatch audit logging across foundation models. | $0.10–$0.15 per 1,000 text units (1,000 chars each) | No permanent free tier; new AWS accounts receive $100–$200 promotional credits | ~$2.8T market cap ($797.4B TTM revenue, Amazon) |
| [Databricks Mosaic AI Gateway](https://databricks.com) | Enterprise governance service inside Databricks providing centralized credential management, rate limiting, usage tracking, payload logging, and guardrails across foundation models. | $0.10 per GB payload logging + DBU compute rates | No permanent free tier; free trial / PoC credits via AWS, Azure, or GCP | $190B valuation ($7B+ revenue run-rate) |
| [Cloudflare AI Gateway](https://cloudflare.com) | Global edge AI proxy providing caching, rate limiting, request logging, dynamic model routing, and DLP guardrails across AI providers. | Workers Paid from $5/month for higher logging & compute | Free forever on base plan, capped at 100,000 persistent logs | ~$100B–$119B market cap (Cloudflare) |
| [Kong Konnect AI Gateway](https://konghq.com) | Enterprise SaaS API and AI governance platform offering multi-LLM routing, token rate limiting, PII sanitization, and centralized compliance policies. | $25/month (serverless control plane) / $200/month (hybrid) + usage | Free forever self-hosted Kong Gateway OSS (no GUI, RBAC, or AI Gateway plugins) | $2B valuation ($100M+ ARR) |
| [OpenRouter](https://openrouter.ai) | Unified cloud model router and marketplace giving developers access to hundreds of commercial and open-weights LLMs through a single API with automatic provider failover. | 5.5% platform fee ($0.80 min) on credit purchases; 0% token markup | Free forever on `:free` models: 20 RPM, 50 RPD (1,000 RPD after $10 lifetime credits) | $1.3B Series B valuation ($140M–$160M ARR) |
| [Martian](https://withmartian.com) | Intelligent cloud model router dynamically selecting the optimal LLM for every prompt in real time based on cost, latency, and quality benchmarks. | Usage-based routing fee per 1M tokens routed + underlying model costs | Limited free developer tier (a few thousand free requests to test routing) | ~$1.3B projected valuation tier ($18M–$32M raised) |
| [Unify](https://unify.ai) | Managed LLM routing and benchmarking platform that automatically directs requests to the best model and provider for your quality and speed targets. | $20–$60+/seat/month (Base/Pro) + credit/token consumption | Free forever tier with limited monthly credits and seats | $260M valuation ($40M Series B) |
| [Portkey Cloud](https://portkey.ai) | Managed enterprise AI gateway and observability platform offering SOC2/HIPAA compliance, prompt management, virtual keys, and automated fallbacks. | $49/month (Production, 100,000 logs; ~$9 per extra 100k logs) | Free forever (Dev): 10,000 recorded logs/requests per month | $1M–$5M+ est. ARR (private venture-backed) |
| [Keywords AI](https://keywordsai.co) | Unified LLM gateway and observability platform enabling teams to route across 250+ models, track token spend, and run production evaluations. | Freemium / usage-based with 0% markup on standard gateway usage | Free forever entry tier for developer routing and basic logging | $5.5M+ raised ($5M Seed + $500K pre-seed; YC W24) |
| [Helicone Cloud](https://helicone.ai) | Hosted AI gateway and LLM observability suite delivering real-time cost tracking, semantic caching, rate limiting, and request replay. | $79/month (Pro) + usage; $799+/month (Team) | Free forever (Hobby): 10,000 requests/month, 1 GB storage, 1 seat, 7-day retention | ~$1M–$1.5M raised (<$1M est. ARR; YC W23) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Model-Gateway-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Model-Gateway-Governance&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source AI gateways, guardrails, observability tools, or SaaS platforms, or to update existing entries.

---

## 💖 Support

Thank you for exploring **Awesome AI Model Gateway & Governance**! 🙏

If this curated list helped you or your team, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 📄 License

This repository is licensed under the MIT License.

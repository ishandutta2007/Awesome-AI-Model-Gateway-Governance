# Awesome-AI-Model-Gateway-Governance

# Awesome AI Model Gateway & Governance [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Model Gateway Governance (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AI model gateways & governance platforms, unified LLM proxies & routers, cloud-native API gateways with AI plugins, semantic caching & rate-limiting engines, AI guardrails & PII redaction proxies, observability & FinOps spend-tracking gateways, and commercial SaaS AI gateway platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Unified LLM Proxies, Gateways & Model Routers](#unified-llm-proxies-gateways--model-routers)
  - [Cloud-Native & Envoy-Based AI API Gateways](#cloud-native--envoy-based-ai-api-gateways)
  - [AI Guardrails, Security Firewalls & Policy Governance Proxies](#ai-guardrails-security-firewalls--policy-governance-proxies)
  - [AI Gateway Observability, Cost Tracking & Semantic Caching](#ai-gateway-observability-cost-tracking--semantic-caching)
  - [Self-Hosted Inference Routers & Local Model Gateways](#self-hosted-inference-routers--local-model-gateways)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Unified LLM Proxies, Gateways & Model Routers

* [LiteLLM Proxy](https://litellm.ai) - Leading open-source AI gateway and proxy server providing a unified OpenAI-compatible API across 100+ LLMs with virtual keys, RBAC, spend budgets, load balancing, and guardrails. ([Source Code](https://github.com))
* [Portkey AI Gateway](https://portkey.ai) - Blazing-fast open-source AI gateway written in TypeScript supporting 250+ models, automatic retries, fallbacks, semantic caching, and multimodal routing. ([Source Code](https://github.com))
* [Bifrost (Maxim AI)](https://github.com) - Ultra-low-latency open-source AI gateway written in Go featuring drop-in OpenAI/Anthropic compatibility, automatic failover, and semantic caching.
* [One API](https://github.com) - Open-source LLM API management and distribution gateway unifying multiple model providers behind a single key with quota and user governance.
* [New API](https://github.com) - Feature-rich open-source AI model gateway and asset management system supporting token billing, model routing, and multi-channel load balancing.
* [RouteLLM (LMSYS)](https://github.com) - Open-source framework for serving and evaluating ML-driven LLM routers that dynamically optimize cost versus quality across strong and weak models.
* [TensorZero](https://tensorzero.com) - Open-source industrial-grade LLM gateway, observability, and optimization engine written in Rust with built-in experimentation and feedback loops. ([Source Code](https://github.com))

### Cloud-Native & Envoy-Based AI API Gateways

* [Envoy AI Gateway](https://envoyproxy.io) - Official open-source AI gateway built on Envoy Proxy providing token-based rate limiting, upstream authorization, and multi-provider routing. ([Source Code](https://github.com))
* [Kong Gateway (OSS) with AI Plugins](https://konghq.com) - Cloud-native API gateway featuring open-source AI Proxy, AI Prompt Guard, AI Rate Limiting, and semantic routing plugins. ([Source Code](https://github.com))
* [Apache APISIX](https://apache.org) - High-performance open-source API gateway built on NGINX and LuaJIT with native `ai-proxy`, token rate-limiting, and LLM load-balancing plugins. ([Source Code](https://github.com))
* [kgateway (formerly Gloo Gateway)](https://kgateway.dev) - CNCF open-source Kubernetes-native API gateway and AI gateway supporting prompt enrichment, guardrail webhooks, and MCP routing. ([Source Code](https://github.com))
* [Arch Gateway (Katanemo)](https://github.com) - Intelligent open-source prompt and edge gateway built on Envoy for intent-based routing, function calling, and agentic guardrails.
* [Higress (Alibaba)](https://higress.cn) - Cloud-native open-source API gateway powered by Istio and Envoy offering AI proxy, token throttling, and multi-model fallback capabilities. ([Source Code](https://github.com))

### AI Guardrails, Security Firewalls & Policy Governance Proxies

* [NeMo Guardrails (NVIDIA)](https://github.com) - Open-source toolkit by NVIDIA for adding programmable topical, safety, fact-checking, and jailbreak guardrails in front of LLM gateways.
* [LLM Guard (Protect AI)](https://llm-guard.com) - Comprehensive open-source security toolkit and proxy middleware for sanitizing prompts, detecting prompt injections, and redacting PII. ([Source Code](https://github.com))
* [Guardrails AI](https://guardrailsai.com) - Open-source Python framework and server for validating LLM inputs and outputs against structural, compliance, and hallucination risk policies. ([Source Code](https://github.com))
* [Microsoft Presidio](https://github.io) - Open-source context-aware PII detection and anonymization engine commonly paired with AI gateways to redact sensitive data before external API calls. ([Source Code](https://github.com))
* [Open Policy Agent (OPA)](https://openpolicyagent.org) - General-purpose policy engine for enforcing fine-grained RBAC, model allowlists, and data residency rules at the AI gateway layer. ([Source Code](https://github.com))

### AI Gateway Observability, Cost Tracking & Semantic Caching

* [Helicone](https://helicone.ai) - Open-source LLM observability gateway logging requests, latency, token spend, user rate limits, and custom properties via a single proxy URL change. ([Source Code](https://github.com))
* [Langfuse](https://langfuse.com) - Open-source LLM engineering platform integrating with LiteLLM and AI gateways for nested trace inspection, cost analytics, and prompt governance. ([Source Code](https://github.com))
* [OpenLIT](https://openlit.io) - OpenTelemetry-native AI observability and FinOps platform capturing gateway traces, token costs, and guardrail violations. ([Source Code](https://github.com))
* [GPTCache (Zilliz)](https://github.com) - Open-source semantic cache library for storing and retrieving LLM responses based on vector similarity to cut gateway latency and API costs.

### Self-Hosted Inference Routers & Local Model Gateways

* [vLLM Production Stack / AIBrix](https://github.com) - Cloud-native open-source control plane for vLLM offering KV-cache-aware routing, distributed inference load balancing, and GPU autoscaling.
* [Ollama](https://ollama.com) - Leading open-source local model runner exposing an OpenAI-compatible API endpoint easily managed behind LiteLLM or Open WebUI. ([Source Code](https://github.com))
* [LocalAI](https://localai.io) - Free, open-source drop-in OpenAI API replacement for running LLMs, embeddings, and audio models locally on consumer hardware. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Databricks Mosaic AI Gateway](https://databricks.com) - Enterprise governance service inside Databricks providing centralized credential management, rate limiting, usage tracking, payload logging, and guardrails across foundation models.
* [Portkey Cloud](https://portkey.ai) - Managed enterprise AI gateway and observability platform offering SOC2/HIPAA compliance, prompt management, virtual keys, and automated fallbacks.
* [Helicone Cloud](https://helicone.ai) - Hosted AI gateway and LLM observability suite delivering real-time cost tracking, semantic caching, rate limiting, and request replay.
* [Cloudflare AI Gateway](https://cloudflare.com) - Global edge AI proxy providing caching, rate limiting, request logging, dynamic model routing, and DLP guardrails across AI providers.
* [Kong Konnect AI Gateway](https://konghq.com) - Enterprise SaaS API and AI governance platform offering multi-LLM routing, token rate limiting, PII sanitization, and centralized compliance policies.
* [OpenRouter](https://openrouter.ai) - Unified cloud model router and marketplace giving developers access to hundreds of commercial and open-weights LLMs through a single API with automatic provider failover.
* [Martian](https://withmartian.com) - Intelligent cloud model router dynamically selecting the optimal LLM for every prompt in real time based on cost, latency, and quality benchmarks.
* [Unify](https://unify.ai) - Managed LLM routing and benchmarking platform that automatically directs requests to the best model and provider for your quality and speed targets.
* [Keywords AI](https://keywordsai.co) - Unified LLM gateway and observability platform enabling teams to route across 250+ models, track token spend, and run production evaluations.
* [AWS Bedrock Guardrails & Model Invocation Logging](https://amazon.com) - Managed cloud governance layer enforcing content filters, denied topics, PII redaction, and CloudWatch audit logging across foundation models.
* [Azure AI Content Safety & API Management GenAI Gateway](https://microsoft.com) - Enterprise Azure governance solution combining token-limit policies, semantic caching, load balancing, and real-time harm filtering.
* [Google Cloud Apigee AI Gateway & Model Armor](https://google.com) - Enterprise API management and AI security gateway protecting LLM endpoints against prompt injection, jailbreaks, and sensitive data leaks.

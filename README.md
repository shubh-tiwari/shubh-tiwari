### Hi, I'm Shubham 👋

I'm a **Staff ML Engineer** at [Atlys](https://atlys.com), based in Delhi. I build **infrastructure that makes LLM agents reliable**: guardrails, memory,
tool routing and evals. I also work on **computer vision**: OCR, object detection, defect detection
and segmentation.

I prefer tools that are **deterministic where it matters**. Checks run with zero LLM tokens, every
blocked action shows its reason, and a human approves anything irreversible.

---

#### 🛡️ Agent reliability

| Project | What it does |
|---|---|
| [**mcp-guard**](https://github.com/shubh-tiwari/mcp-guard) | A prompt-injection and privacy firewall for personal MCP agents. It blocks data exfiltration (for example, a tax return sent to an attacker's address) in under 1 ms, with no LLM calls. |
| [**memory-linter**](https://github.com/shubh-tiwari/memory-linter) | ESLint for your agent's `MEMORY.md`. It catches contradictory facts, such as two current employers, or a meal that clashes with a locked allergy, before they stick. |
| [**spend-gate**](https://github.com/shubh-tiwari/spend-gate) | Give your AI agent an allowance, not your credit card. A deterministic spending firewall for MCP agents: blocks non-refundable bookings, hidden subscriptions and overspending before any money moves. Zero LLM tokens. |
| [**foveal**](https://github.com/shubh-tiwari/foveal) | Multimodal working memory for agents. The agent perceives each image once, references it cheaply, and zooms in only when needed. |
| [**toolmem**](https://github.com/shubh-tiwari/toolmem) | Sends an agent only the tools each request needs, using hybrid retrieval over MCP and function tools, with built-in evals. |
| [**hop-trimmer**](https://github.com/shubh-tiwari/hop-trimmer) | Cuts multi-hop agent latency and keeps prompt caches hot: a cache-safe prompt layout, parallel tool execution, compact payload handles, and per-hop cache telemetry. |
| [**safeswap**](https://github.com/shubh-tiwari/safeswap) | Measures how much quality you lose by switching to a cheaper LLM, with confidence intervals from a small shadow sample. |

#### 🧾 AI agents that run real workflows

| Project | What it does |
|---|---|
| [**munim**](https://github.com/shubh-tiwari/munim) | A WhatsApp bookkeeping agent for small shops. It understands Hinglish voice notes and bill photos, drafts GST invoices, follows up on udhaar (credit) and syncs to Tally. |
| [**quoteforge**](https://github.com/shubh-tiwari/quoteforge) | Instant quotes for 3D-printing and CNC shops. Upload an STL or STEP file and get DFM checks, a 3D heatmap and a GST-ready quote in about a second. |
| [**probin**](https://github.com/shubh-tiwari/probin) | Ask your production a question in plain language and get charts, alerts and code review for teams that build with coding agents. |
| [**strobee**](https://github.com/shubh-tiwari/strobee) | An AI growth team for D2C brands. Specialist agents read Shopify, Meta and Google Ads, Shiprocket and Blinkit/Zepto together, brief the founder every morning, and move ad spend only with approval. |

#### 🔬 Fine-tuning, serving & evaluation

| Project | What it does |
|---|---|
| [**model-probe**](https://github.com/shubh-tiwari/model-probe) | Diagnose small VLMs/LLMs for document extraction: where accuracy is lost, what to LoRA, the cheapest token budget, and what a merge or quantization broke. |
| [**kv-trace**](https://github.com/shubh-tiwari/kv-trace) | Replay LLM request traces through simulated vLLM/SGLang KV caches: find what breaks prefix-cache hits, fix the prompt layout, and compare routing across replicas. |

#### 🎓 Learning tools

| Project | What it does |
|---|---|
| [**glassbox-ai**](https://github.com/shubh-tiwari/glassbox-ai) | See inside generative AI. Interactive visualizers for LLM and image model architecture, training, fine-tuning, inference, AI agents and system design, each with practice code. [Try it live](https://ai-glassbox.vercel.app). |

#### 👁️ Computer vision: OCR & object detection

[captcha-recognition](https://github.com/shubh-tiwari/captcha-recognition) (CRNN) ·
[random-forest-scratch-segmentation](https://github.com/shubh-tiwari/random-forest-scratch-segmentation) ·
[unsupervised_crack_segmentation](https://github.com/shubh-tiwari/unsupervised_crack_segmentation) ·
[barcode_localizer](https://github.com/shubh-tiwari/barcode_localizer) ·
[ocr_improve](https://github.com/shubh-tiwari/ocr_improve)

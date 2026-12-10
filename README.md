# Awesome-Serverless-Edge-Functions 🚀

## Top Serverless Edge Functions Ecosystem 🌍

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Edge Compute, Function-as-a-Service & Self-Hosted Runtimes*  

**Last updated: December 2026**

---

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Serverless Edge Functions Banner" width="100%">
</p>

<p align="center">
  <!-- Left badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">
    <img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/>
  </a>
  <a href="https://discord.gg/jc4xtF58Ve">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <!-- Right badge -->
  <a href="https://github.com/ishandutta2007">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" />
  </a>
</p>

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Edge Functions**. These tools let developers deploy code that runs close to users or events—without managing servers—spanning edge runtimes optimized for low latency (Cloudflare Workers, Deno Deploy), traditional FaaS with broader runtime support (AWS Lambda, Google Cloud Functions), and durable execution platforms for long-running workflows.

**Examples** include Cloudflare Workers, AWS Lambda, Vercel Functions, Netlify Functions, Deno Deploy, Fastly Compute, Google Cloud Functions, Azure Functions, Modal, Val Town, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a genuine open-source foundation at the *runtime* layer. **Deno** (the runtime behind Deno Deploy) and **Node.js** are open-source. **OpenFaaS** and **Knative** provide Kubernetes-native FaaS platforms that can be self-hosted. **Nuclio** offers a high-performance serverless framework. However, the *edge network* itself—Cloudflare's 300+ cities, Fastly's anycast, Vercel's edge regions—is proprietary infrastructure that no open-source project replicates. Self-hosting gives you a function runtime; it does not give you a global edge.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents 📑

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## Sector Overview & Market Dynamics 📊

The **serverless edge computing market** is estimated at **~$15–20B ARR (2024)** and projected to reach **$40–50B by 2028** (CAGR ~20–25%). The sector is **moderately concentrated** at the infrastructure layer (Cloudflare, AWS, Vercel, Netlify, Fastly control the majority of edge PoPs and developer mindshare) but **fragmented at the runtime/framework layer** where open-source projects (Deno, Node.js, Spin, WasmEdge, OpenFaaS, Knative) thrive. Winner-take-all dynamics apply to global edge networks (cap-ex moats), while the developer tooling layer remains competitive and innovative.

---

## SaaS/Hosted Platforms ☁️

| Product | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) | Type |
|---------|------------------------|------------------|----------------------------------|------|
| **[AWS Lambda](https://aws.amazon.com/lambda/)** | $0.20 per 1M requests + $0.0000166667 per GB-second | 1M requests + 400,000 GB-seconds/month forever | ~$2.2T market cap (Amazon) | Regional FaaS |
| **[Google Cloud Run Functions](https://cloud.google.com/functions)** | $0.40 per 1M invocations + $0.0000145 per GB-second + $0.00000725 per vCPU-second | 2M requests + 180,000 vCPU-seconds + 360,000 GiB-seconds/month forever | ~$2.1T market cap (Alphabet) | Regional FaaS |
| **[Azure Functions](https://azure.microsoft.com/en-us/products/functions)** | $0.20 per 1M executions + $0.000016 per GB-second | 1M executions + 400,000 GB-seconds/month forever | ~$3.1T market cap (Microsoft) | Regional FaaS |
| **[Cloudflare Workers](https://workers.cloudflare.com/)** | $5/month (includes 10M requests + 30M CPU-ms); overage $0.30/M requests + $0.02/M CPU-ms | 100,000 requests/day + 10ms CPU/request forever | ~$35B market cap, $1.7B ARR (2024) | Edge FaaS |
| **[Vercel Functions](https://vercel.com/docs/functions)** | Fluid Compute: ~$0.14/CPU-hour (Mumbai), $0.0116/GB-hour; Pro on-demand | Hobby: 4 hrs Active CPU + 360 GB-hrs memory + 1M invocations/month forever | ~$3.25B valuation, ~$100M+ ARR | Edge + Regional |
| **[Deno Deploy](https://deno.com/deploy)** | Pro: $20/month (5M requests, 200 GiB egress, 50 CPU-hrs, 100 domains); Builder: $200/month | 1M requests + 20 GiB egress + 5 custom domains/month forever | ~$500M+ valuation, ~$30M+ ARR | Edge FaaS |
| **[Netlify Functions](https://docs.netlify.com/build/functions/)** | Pro: $20/month (3,000 credits = ~300 GB-hrs); extra credits $5/500 | 300 credits/month (~30 GB-hrs) forever | ~$2B valuation, ~$100M+ ARR | Edge + Regional |
| **[Fastly Compute](https://www.fastly.com/products/compute)** | Custom/sales-only pricing (no public self-serve as of 2026); legacy $0.50/M req + $0.000035/GB-s | No public free tier (trial only, ~30 days, limited requests) | ~$1.5B market cap, ~$500M ARR | Edge FaaS |
| **[Modal](https://modal.com/)** | ~$0.1419/CPU-hour + $0.024/GiB-hour (per-second billing, active resources only) | No free tier (trial credits only, ~$10–20 equivalent) | ~$500M+ valuation, ~$30M+ ARR | Regional (AI/ML) |
| **[Val Town](https://val.town/)** | Pro: $25/month (10K MCP calls, unlimited Townie AI at 0% markup) | Free: 100 MCP calls/month, limited Townie AI forever | ~$50M+ valuation, seed stage | Social Compute |

> **Sorting**: By company size (market cap/valuation), descending.  
> **Notes**: "Regional FaaS" = runs in regional data centers, not edge-optimized. "Edge FaaS" = runs at global edge PoPs. "Edge + Regional" = offers both modes. Pricing reflects 2024–2026 public rates; always verify current pricing on vendor sites.

---

## Open-Source GitHub Projects 💻

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Node.js](https://github.com/nodejs/node)** | [![Stars](https://img.shields.io/github/stars/nodejs/node?style=social&color=white)](https://github.com/nodejs/node/stargazers) | The JavaScript runtime underlying AWS Lambda, Vercel Functions, Netlify Functions, and many others. Open-source (MIT). The runtime is open; the FaaS orchestration and edge distribution are not. |
| **[Deno](https://github.com/denoland/deno)** | [![Stars](https://img.shields.io/github/stars/denoland/deno?style=social&color=white)](https://github.com/denoland/deno/stargazers) | The open-source runtime (MIT) powering Deno Deploy. Secure by default, TypeScript-native, and V8-based. Self-hosting Deno gives you the runtime, but **not** the global edge network, scale-to-zero orchestration, or built-in KV/storage that Deno Deploy provides. |
| **[OpenFaaS](https://github.com/openfaas/faas)** | [![Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers) | Kubernetes-native Functions-as-a-Service framework (Apache-2.0). Deploy functions as containers with auto-scaling, metrics-driven scaling (via Prometheus), and a marketplace of templates. Self-hosted on any Kubernetes cluster. |
| **[Wasmer](https://github.com/wasmerio/wasmer)** | [![Stars](https://img.shields.io/github/stars/wasmerio/wasmer?style=social&color=white)](https://github.com/wasmerio/wasmer/stargazers) | Universal WebAssembly runtime (MIT) supporting WASI and Emscripten. Run Wasm modules anywhere—server, edge, desktop, mobile, plugins. Basis for many edge compute platforms. |
| **[Fission](https://github.com/fission/fission)** | [![Stars](https://img.shields.io/github/stars/fission/fission?style=social&color=white)](https://github.com/fission/fission/stargazers) | Kubernetes-native serverless framework (Apache-2.0) with fast cold starts via container pools. Supports HTTP and event triggers. |
| **[Vercel](https://github.com/vercel/vercel)** | [![Stars](https://img.shields.io/github/stars/vercel/vercel?style=social&color=white)](https://github.com/vercel/vercel/stargazers) | The open-source platform behind Vercel's deployment engine, edge network, and Functions. MIT license. |
| **[WasmEdge](https://github.com/wasmedge/wasmedge)** | [![Stars](https://img.shields.io/github/stars/wasmedge/wasmedge?style=social&color=white)](https://github.com/wasmedge/wasmedge/stargazers) | Lightweight, high-performance WebAssembly runtime (Apache-2.0) for cloud-native, edge, and AI workloads. CNCF Graduated project. |
| **[Spin](https://github.com/fermyon/spin)** | [![Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers) | Open-source framework for building and running serverless WebAssembly apps (Apache-2.0). Fast cold starts, multi-language support (Rust, Go, JS, Python). |
| **[Knative Serving](https://github.com/knative/serving)** | [![Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers) | Kubernetes-based platform for deploying and serving serverless workloads (Apache-2.0). Supports scale-to-zero, request-driven autoscaling (KPA), and traffic splitting. |
| **[Apache OpenWhisk](https://github.com/apache/openwhisk)** | [![Stars](https://img.shields.io/github/stars/apache/openwhisk?style=social&color=white)](https://github.com/apache/openwhisk/stargazers) | Serverless platform originally from IBM, now Apache-2.0. Supports multiple runtimes and event triggers; self-hosted on Kubernetes or Docker. |
| **[Nuclio](https://github.com/nuclio/nuclio)** | [![Stars](https://img.shields.io/github/stars/nuclio/nuclio?style=social&color=white)](https://github.com/nuclio/nuclio/stargazers) | High-performance serverless framework (Apache-2.0) for data, I/O, and ML workloads. Claims 10–100× faster through real-time function deployment and low-overhead execution. Runs on Kubernetes, Docker, and edge devices. |
| **[wasmCloud](https://github.com/wasmcloud/wasmcloud)** | [![Stars](https://img.shields.io/github/stars/wasmcloud/wasmcloud?style=social&color=white)](https://github.com/wasmcloud/wasmcloud/stargazers) | WebAssembly-native application runtime (Apache-2.0) for building distributed, portable, and secure applications. CNCF Sandbox project. |

> **Sorting**: By GitHub_Stars (descending). Stars_Counts fetched Dec 2026.  
> **Additional Strong Open-Source Options** (lower Stars_Count or deprecated):  
> - **Kubeless** — Deprecated Kubernetes-native FaaS; included for historical reference only.  
> - **OpenWhisk (Apache)** — Less actively developed than OpenFaaS or Knative.

**Frameworks for building custom systems**: For a **self-hosted FaaS on Kubernetes**, **OpenFaaS** or **Knative Serving** are the most mature options—OpenFaaS is simpler to operate, Knative offers tighter scale-to-zero and traffic management. **Nuclio** suits high-performance or ML-adjacent workloads. **Spin** and **wasmCloud** are excellent for Wasm-based edge workloads. **Deno** can be self-hosted as a runtime, but you will need to build your own deployment, scaling, and storage layer to approximate Deno Deploy. The **global edge network** (Cloudflare's 300+ cities, Fastly's anycast) has no open-source equivalent—self-hosted functions run in your data centers, not at the edge.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Edge" means different things**: Cloudflare Workers and Deno Deploy run in hundreds of global locations. AWS Lambda, Google Cloud Functions, and Azure Functions run in regional data centers—they are serverless but not edge. Vercel and Netlify offer both edge and regional functions depending on configuration.
- **Open-source gives you the runtime, not the edge**: OpenFaaS, Knative, and Nuclio provide FaaS orchestration on your infrastructure. Deno and Node.js are open runtimes. None provide a global anycast network or scale-to-zero at edge locations.
- **Pricing models differ significantly**: Cloudflare bills per request and CPU-ms, Vercel bills Active CPU only during execution, Netlify uses credit-based GB-hours, Deno Deploy bundles requests/CPU/memory into tiers, and Modal bills per-second for actual resource usage. The cheapest option depends on your workload's I/O vs. CPU profile.
- **Fastly Compute pricing is no longer self-serve**—a sales conversation is required for new customers.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Edge-Functions&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Edge-Functions&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Edge-Functions&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Edge-Functions&type=date&legend=top-left)

---

## Support 💖

Thank you for checking out **Awesome-Serverless-Edge-Functions**! If you found this list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite platforms
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community!

---

---

**Made for developers, platform engineers, and architects evaluating serverless and edge function deployment options.**  

Let's make function compute more open, cost-predictable, and honestly scoped. 🚀

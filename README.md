# Awesome-Serverless-Edge-Functions

# Top Serverless Edge Functions Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Edge Compute, Function-as-a-Service & Self-Hosted Runtimes*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Edge Functions**. These tools let developers deploy code that runs close to users or events—without managing servers—spanning edge runtimes optimized for low latency (Cloudflare Workers, Deno Deploy), traditional FaaS with broader runtime support (AWS Lambda, Google Cloud Functions), and durable execution platforms for long-running workflows.

**Examples** include Cloudflare Workers, AWS Lambda, Vercel Functions, Netlify Functions, Deno Deploy, Fastly Compute, Google Cloud Functions, Azure Functions, Modal, Val Town, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a genuine open-source foundation at the *runtime* layer. **Deno** (the runtime behind Deno Deploy) and **Node.js** are open-source. **OpenFaaS** and **Knative** provide Kubernetes-native FaaS platforms that can be self-hosted. **Nuclio** offers a high-performance serverless framework. However, the *edge network* itself—Cloudflare's 300+ cities, Fastly's anycast, Vercel's edge regions—is proprietary infrastructure that no open-source project replicates. Self-hosting gives you a function runtime; it does not give you a global edge.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Workers](https://workers.cloudflare.com/)**  
  V8-isolate-based edge runtime running in 300+ cities. Paid plan at **$5/month** includes 10M requests and 30M CPU-ms; overage at $0.30/million requests and $0.02/million CPU-ms. Free tier: 100K requests/day, 10ms CPU/request. No egress fees on the base plan. Supports KV, R2, D1, Queues, and AI bindings .

- **[AWS Lambda](https://aws.amazon.com/lambda/)**  
  The original FaaS with broad runtime support (Node.js, Python, Java, Go, .NET, Ruby, custom runtimes). Billed per GB-second of execution plus per-request ($0.20/million after free tier). Free tier: 400,000 GB-s and 1M requests/month. Durable Functions add step/wait semantics with separate operation and storage charges . No edge network—runs in regional data centers.

- **[Vercel Functions](https://vercel.com/docs/functions)**  
  Fluid compute pricing bills **Active CPU** only during actual code execution, pausing during I/O waits. Hobby includes 4 hours Active CPU, 360 GB-hrs provisioned memory, and 1M invocations. Pro is on-demand with regional rates (e.g., Mumbai $0.140/CPU-hour, $0.0116/GB-hr). Edge Functions run on Vercel's edge network .

- **[Netlify Functions](https://docs.netlify.com/build/functions/)**  
  Credit-based compute billing (10 credits per GB-hour). Default 1024 MB memory; Pro/Enterprise can increase to 4096 MB. Free tier: 300 credit limit. Pro starts at $20/month with 3,000 credits included; additional credits at $5/500. Edge Functions available for lower latency .

- **[Deno Deploy](https://deno.com/deploy)**  
  Globally distributed V8-isolate runtime built on Deno. Free: 1M requests/month, 20 GiB egress, 5 custom domains. Pro at $20/month: 5M requests, 200 GiB egress, 50 CPU-hours, 100 custom domains. Builder at $200/month: 25M requests, 2,000 GiB egress, 500 CPU-hours, 1,000 domains. Idle apps scale to zero and stop billing memory after ~20–30 seconds .

- **[Fastly Compute](https://www.fastly.com/products/compute)**  
  WebAssembly-based edge compute running on Fastly's anycast network. **Pricing is no longer self-serve** as of 2026—Fastly removed public per-request and duration pricing, routing new customers to sales quotes. Legacy rates (pre-2026) were $0.50/million requests and $0.000035/GB-second . Bundled with Fastly CDN delivery plans.

- **[Google Cloud Run Functions](https://cloud.google.com/functions)**  
  Current generation prices vCPU and memory independently with request-based or instance-based billing. Free tier: 180,000 vCPU-s, 360,000 GiB-s, 2M requests, 1 GiB egress (Premium Tier, North America). Concurrency matters: setting it too low spins up more instances and increases cost. Runs in regional data centers, not at edge .

- **[Azure Functions](https://azure.microsoft.com/en-us/products/functions)**  
  Flex Consumption plan offers on-demand billing (GB-seconds + executions) or always-ready instances with baseline billing. Free grants apply only to on-demand mode. Execution time includes trigger/binding I/O, not just function code . Regional deployment, not edge-optimized.

- **[Modal](https://modal.com/)**  
  Serverless compute for AI/ML workloads with **active-resource pricing**: Sandboxes burst CPU/memory as needed and bill per-second for actual usage, with a small request floor. Rate: ~14.19¢/CPU-hour and 2.40¢/GiB-hour. Positioned for spiky agent workloads; a 20-minute coding agent task costs ~8.4¢ versus ~20¢ for a fixed reservation . Not edge—runs in Modal's cloud regions.

- **[Val Town](https://val.town/)**  
  Social compute platform for small JavaScript/TypeScript functions. Free plan has limits; Pro starts at **$25/month** (new users). Townie AI billing is usage-based with **0% markup** (down from 50%). MCP limits: 100 calls/month (Free), 10K (Pro), unlimited (Business). Not a traditional edge/FaaS—more a code-sharing and scheduling platform .

## Open-Source GitHub Projects

- **[OpenFaaS](https://github.com/openfaas/faas)**  
  Kubernetes-native Functions-as-a-Service framework (Apache-2.0). Deploy functions as containers with auto-scaling, metrics-driven scaling (via Prometheus), and a marketplace of templates. Self-hosted on any Kubernetes cluster; you provide the infrastructure, OpenFaaS provides the FaaS control plane and runtime orchestration.

- **[Knative Serving](https://github.com/knative/serving)**  
  Kubernetes-based platform for deploying and serving serverless workloads (Apache-2.0). Supports scale-to-zero, request-driven autoscaling (KPA), and traffic splitting for revisions. The foundation for many managed serverless platforms; self-hosting requires Kubernetes expertise.

- **[Nuclio](https://github.com/nuclio/nuclio)**  
  High-performance serverless framework (Apache-2.0) for data, I/O, and ML workloads. Claims 10–100× faster than some alternatives through real-time function deployment and low-overhead execution. Runs on Kubernetes, Docker, and edge devices.

- **[Deno](https://github.com/denoland/deno)**  
  The open-source runtime (MIT) powering Deno Deploy. Secure by default, TypeScript-native, and V8-based. Self-hosting Deno gives you the runtime, but **not** the global edge network, scale-to-zero orchestration, or built-in KV/storage that Deno Deploy provides.

- **[Node.js](https://github.com/nodejs/node)**  
  The JavaScript runtime underlying AWS Lambda, Vercel Functions, Netlify Functions, and many others. Open-source (MIT). The runtime is open; the FaaS orchestration and edge distribution are not.

### Additional Strong Open-Source Options

- **OpenWhisk (Apache)** — Serverless platform originally from IBM, now Apache-2.0. Supports multiple runtimes and event triggers; self-hosted on Kubernetes or Docker. Less actively developed than OpenFaaS or Knative .
- **Fission** — Kubernetes-native serverless framework (Apache-2.0) with fast cold starts via container pools. Supports HTTP and event triggers.
- **Kubeless** — Deprecated Kubernetes-native FaaS; included for historical reference only.

**Frameworks for building custom systems**: For a **self-hosted FaaS on Kubernetes**, **OpenFaaS** or **Knative Serving** are the most mature options—OpenFaaS is simpler to operate, Knative offers tighter scale-to-zero and traffic management. **Nuclio** suits high-performance or ML-adjacent workloads. **Deno** can be self-hosted as a runtime, but you will need to build your own deployment, scaling, and storage layer to approximate Deno Deploy. The **global edge network** (Cloudflare's 300+ cities, Fastly's anycast) has no open-source equivalent—self-hosted functions run in your data centers, not at the edge.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Edge" means different things**: Cloudflare Workers and Deno Deploy run in hundreds of global locations. AWS Lambda, Google Cloud Functions, and Azure Functions run in regional data centers—they are serverless but not edge. Vercel and Netlify offer both edge and regional functions depending on configuration.
- **Open-source gives you the runtime, not the edge**: OpenFaaS, Knative, and Nuclio provide FaaS orchestration on your infrastructure. Deno and Node.js are open runtimes. None provide a global anycast network or scale-to-zero at edge locations.
- **Pricing models differ significantly**: Cloudflare bills per request and CPU-ms , Vercel bills Active CPU only during execution , Netlify uses credit-based GB-hours , Deno Deploy bundles requests/CPU/memory into tiers , and Modal bills per-second for actual resource usage . The cheapest option depends on your workload's I/O vs. CPU profile.
- **Fastly Compute pricing is no longer self-serve**—a sales conversation is required for new customers .

---

**Made for developers, platform engineers, and architects evaluating serverless and edge function deployment options.**  
Let's make function compute more open, cost-predictable, and honestly scoped.

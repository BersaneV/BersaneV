# Victor Bersane Jasaitis

**Software Engineer | Full Stack .NET & Applied AI**  
[AWS Certified Generative AI Developer – Professional](https://www.credly.com/badges/8317d9a7-de66-4f81-9961-5993eb91a753/public_url)

I modernize enterprise applications with C#/.NET and Angular. I use AI agents to plan changes, implement them and test the results. I define acceptance criteria, review the code and check that the tests catch regressions.

[Portfólio em português](https://bersanev.github.io/) · [Portfolio in English](https://bersanev.github.io/?lang=en)

### [Explore the AI playground →](https://bersanev.github.io/playground/?lang=en)

Compare retrieval across three embedding providers, inspect the top passages and examine a false refusal. The playground replays 22 recorded cases and simulates a human approval decision. No account or API key is required.

[Architecture decisions](https://bersanev.github.io/engineering/?lang=en) · [Benchmarks](https://bersanev.github.io/research/?lang=en) · [Engineering notes](https://bersanev.github.io/articles/?lang=en)

## What I build

| Area | Focus |
|---|---|
| AI-assisted engineering | Context, acceptance criteria and regression checks |
| Applied AI | Supervisors, MCP tools, retrieval evaluation and routing |
| Full stack | .NET APIs, Angular applications and Python services |
| Cloud delivery | Staging releases on OCI with GitHub Actions and GitOps |

## Featured projects

### [Enterprise GenAI Gateway](https://github.com/BersaneV/enterprise-genai-gateway)

[Case study · How a human decision controls ticket creation](https://bersanev.github.io/projects/enterprise-genai-gateway/?lang=en)

<img width="650" alt="Enterprise GenAI Gateway project preview" src="https://raw.githubusercontent.com/BersaneV/enterprise-genai-gateway/main/docs/review-flow.png">

A Python supervisor coordinates research, compliance analysis and writing with Strands Agents. Two MCP servers expose tools. Creating a ticket requires human approval. Explore the [model routing implementation](https://github.com/BersaneV/enterprise-genai-gateway/blob/23cedc73d474762e8f644d0c4ebea92baa4d4ff5/src/genai_platform/application/routing.py) on the development branch.

[Development snapshot: token counts and cache timings](https://github.com/BersaneV/enterprise-genai-gateway/blob/f58a48493ff4ae378f6025b634d4389058f84126/evals/reports/slice-05b/cache-demo.md)

### [genai-docs-assistant](https://github.com/BersaneV/genai-docs-assistant)

[Case study · How I measured retrieval and citation quality](https://bersanev.github.io/projects/genai-docs-assistant/?lang=en)

<img width="650" alt="genai-docs-assistant project preview" src="https://raw.githubusercontent.com/BersaneV/genai-docs-assistant/main/docs/screenshots/ask.png">

I built a document Q&A app with .NET 8, Angular and Ollama, backed by [222 .NET and 38 Angular tests](https://github.com/BersaneV/genai-docs-assistant/actions/runs/49344072230). I compared three embedding providers across vector, hybrid and diversity-based retrieval. I used 36 questions for calibration and 64 for evaluation.

**Qwen3 hybrid ranked the expected document first for 53 of 54 answerable questions** and abstained on all 10 unrelated questions. Reranking for diversity did not improve the aggregate scores. In a separate check on a subset, Granite cited the expected document and included the target fact in 11 of 12 answers attempted. One question retrieved no context.

[Compare all nine configurations](https://github.com/BersaneV/genai-docs-assistant/blob/main/data/extended/RETRIEVAL.md) · [Inspect the citations](https://github.com/BersaneV/genai-docs-assistant/blob/main/data/extended/citations.json)

### [Harmony](https://github.com/BersaneV/Harmony)

[Case study · Why received FPS and displayed FPS differ](https://bersanev.github.io/projects/harmony/?lang=en)

<img width="650" alt="Harmony project preview" src="https://raw.githubusercontent.com/BersaneV/Harmony/main/docs/evidence/client-0.png">

I built voice, chat and screen sharing with Rust, Tauri, React and WebRTC. In an [eight-client Linux CI test](https://github.com/BersaneV/Harmony/actions/runs/49347332172) with generated media, seven viewers displayed **13.53–15.00 FPS at 720p** against a 15 FPS target. No frozen intervals or failed audio checks were recorded. The Windows build, installation and removal passed separately.

On macOS, the generated-device run passed 391 checks. The eight-process WebAudio trials failed the audio threshold at both 1 and 4 Mb/s per viewer. I tracked CPU, memory and playback separately to investigate the difference.

[Watch the Windows test overview](https://bersanev.github.io/projects/harmony/?lang=en) · [Review the measurements](https://github.com/BersaneV/Harmony/blob/main/docs/CAPACITY-PROFILES.md)

## Engineering principles

I keep critical decisions under human review, verify that regression tests fail on known defects, and publish evaluation inputs alongside limitations.

## Technical focus

- **Applied AI** — Multi-agent systems, MCP, tool calling, RAG and LLM evaluation
- **Backend and frontend** — C#, ASP.NET Core, REST APIs, Python, Angular, TypeScript and React
- **Delivery** — Docker, GitHub Actions and GitOps for staging deployments on Oracle Kubernetes Engine
- **Quality** — Code review, integration tests, visual comparisons and negative controls

[LinkedIn](https://www.linkedin.com/in/victor-bersane) · [Google Cloud Generative AI Leader](https://www.credly.com/badges/16681c39-3d2b-41fc-8fa9-cb2e83c7ecb3/public_url)

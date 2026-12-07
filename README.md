# AI operating system for two companies

I run two companies, KNS Solutions and KANS Group, with a system of AI agents spread across five platforms: Claude (claude.ai and Cowork), Claude Code, ChatGPT and Codex, and Google Gemini (Gemini 4 Neon). Claude Code is the core: most of the agents, skills, memory, hooks and production pipelines live there. Each platform has its own agents, folders and job. The agents share one set of rules, and work is checked by a different AI from the one that made it before it reaches me.

This repo describes how the system is built. The code and agent files that can be public are in the linked repos. Company data, client quotes, prompts that hold product content, and credentials stay private.

| Company | What it is | What the AI system does for it |
|---|---|---|
| **KNS Solutions** ([getkns-solutions.com](https://getkns-solutions.com)) | Sources high-compute AI infrastructure for highly regulated environments (federal, enterprise and healthcare). Verified SDVOSB, WOSB and VOSB | Federal solicitation analysis and quotations, RFQ tracking, website updates, LinkedIn marketing, company governance |
| **KANS Group: KANSIQ** ([kansiq.com](https://www.kansiq.com)) | Platform and digital products that help small businesses and creators win partnerships with larger companies | Daily short-form video, market research, outbound sales agent, platform build (pre-launch) |
| **KANS Group: BF Beauty** ([bestfriendbeauty.skin](https://bestfriendbeauty.skin)) | Korean skincare store | Product-verified social content and store work. **BF Beauty Studio**, its creative and marketing arm, runs campaign creative, short-form video, product storytelling and AI-assisted production |

## How the platforms divide the work

```mermaid
flowchart TB
    K([Me: approve, steer, say "post"])

    subgraph CL[Claude]
        P[claude.ai Projects<br/>one per company<br/>scheduled tasks]
        CW[Cowork<br/>research, copy, direction]
    end

    subgraph CC[Claude Code]
        COS[Chief of Staff<br/>orchestrator]
        AG[11 specialist agents<br/>research, copy, B-roll,<br/>build, publish, sales]
        QA[Independent checker agents<br/>video QA, ambient QA]
        MEM[(Memory files,<br/>rules hooks,<br/>work board)]
        COS --> AG --> QA
        MEM -.-> COS
    end

    subgraph GPT[ChatGPT and Codex]
        GKNS[KNS: RFQ GPT,<br/>quote template,<br/>governance]
        GLI[LinkedIn<br/>marketing agent]
        CDX[Codex: one folder and<br/>AGENTS.md per company,<br/>checker agent]
    end

    subgraph GEM[Google Gemini 4 Neon]
        GC[Checker agent<br/>reviews Claude and<br/>ChatGPT output]
        GYT[YouTube<br/>automation]
    end

    subgraph GEN[Generation and compute]
        VID[Video: Higgsfield, RunComfy,<br/>Kie, LTX on Modal, Wan2GP]
        GPU[Modal GPUs: RIFE,<br/>Real-ESRGAN, Demucs, FLUX]
        VO[Voice and music:<br/>Fish Audio, ACE-Step]
    end

    H[Harvey<br/>outbound sales agent]

    CL --> K
    CC --> GC
    GPT --> GC
    GC --> K
    AG --> GEN
    CC --> H
```

| Platform | Its job in the system |
|---|---|
| **claude.ai Projects** | One project per company, each with its own instructions and files. Scheduled tasks run a daily post, a Monday and Friday brief built from competitor ads in the Meta Ads Library, and a KNS content line by NAICS code. |
| **Claude Code** | The core of the system and the production floor. A Chief of Staff agent hands work to 11 specialist agents and sends every finished piece to a checker agent that did not make it. Hooks put the house rules into every message and block destructive commands. Agents keep their own memory (60+ files) and a work board where every job needs a proof file. About 15 connected apps (Shopify, Drive, Gmail, Canva, Gamma, Figma, Apollo, Meta Ads, Tavily, Zapier, Composio and others). |
| **Claude Cowork** | Researcher, copywriter and director for content, working from handoff briefs and separate instructions for each company. |
| **ChatGPT** | The KNS side of the business: a custom GPT for RFQ tracking, visibility and submission (an MCP connection for it is planned), solicitation analysis and quotations for high-end compute for federal agencies, and company governance. A separate LinkedIn marketing agent handles posts and media. Deep Research built the five buyer personas for the KANSIQ platform. |
| **Codex** | One folder per company, each with its own AGENTS.md and current-project file. A checker agent reviews every KNS deliverable before I see it. It also runs the Squarespace update process (backup and preview first) and a LinkedIn tracker that keeps its own JSON history and dashboard. |
| **Google Gemini** | Runs on [Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon), Google's newest model (released November 18, 2026). It is the checker across platforms: it reviews Claude's and ChatGPT's work, including from the browser side panel next to Claude and ChatGPT on the web. It is also the workhorse for YouTube automation. |
| **Generation tools** | Video from Higgsfield, RunComfy, Kie, LTX on Modal and Wan2GP (my own deployment on Modal), assembled with ffmpeg, Remotion and the Claude Code video toolkit. GPU jobs on Modal. Fish Audio voice and ACE-Step music. |
| **Harvey** | Outbound sales agent ([ethanplusai/harvey](https://github.com/ethanplusai/harvey), MIT) that I customized: several sending mailboxes, Apollo imports, a credential vault in Docker and a watchdog. |

## Design rules that hold on every platform

1. **Three AIs before me.** Work made on one platform is checked by an agent that did not make it, and then by Gemini. By the time something reaches me it has been through three models.
2. **One honesty rule, written into each platform.** No product, claim, price or number goes out unless it was checked against a primary source (the live store, the official site, the solicitation). Claude reads it in CLAUDE.md, Codex reads it in AGENTS.md, and each claude.ai project has it in its instructions.
3. **Companies never mix.** Each company has its own project, folder, rules file and brand files on every platform. KNS federal work never feeds KANSIQ content.
4. **Agents own their memory.** Memory files, the work board and the LinkedIn tracker are kept up by the agents, so I am not the administrator.
5. **The right model for each job.** Stronger models review and cheaper ones produce. Paid generation follows a fixed order from cheapest up, with a spend cap per run and a pre-flight check before money is spent.
6. **Nothing goes live without me.** Agents stage finished work. Publishing, sending a quote or emailing a prospect needs my explicit yes.

## Where to see the pieces

| Repo | What it shows |
|---|---|
| [multi-agent-content-ops](https://github.com/katherinesetaro/multi-agent-content-ops) | The Claude Code content team: Chief of Staff skill, specialist and checker agent definitions, the rules hook and the ffmpeg guard hook |
| [seamless-loop-video](https://github.com/katherinesetaro/seamless-loop-video) | Ambient video pipeline: optical-flow loops, GPU jobs on Modal, a streaming-spec gate and automated QA |
| [short-form-video-pipeline](https://github.com/katherinesetaro/short-form-video-pipeline) | Short and reel builders: voice with fallback, word-timed captions, safe-zone checks, image-to-video client with a spend cap |
| [reverse-context](https://github.com/katherinesetaro/reverse-context) | Turns a repo or website into context an LLM can work from |
| [applied-ai-portfolio](https://github.com/katherinesetaro/applied-ai-portfolio) | Case studies for each project with its status (live, pre-launch, in development) |

## What is not here, and why

- Federal quotations, solicitation files and client data (KNS).
- Prompts and files that contain the content of paid products.
- The KANSIQ platform source (private, pre-launch).
- Harvey prospect lists and targeting.
- API keys and account details. They live in environment variables and a vault, never in files.

## Status

Running daily as of December 2026. Platform pieces still in progress: the MCP connection for the RFQ GPT, and the KANSIQ platform (pre-launch).

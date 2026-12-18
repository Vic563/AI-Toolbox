# Victor's Sites & Tools

Single-page tracker of the sites, tools, repos and resources I use, grouped by category. Last updated 2026-12-18.

## Contents

- **My repos and backups**
  - [Private backups on this account](#private-backups-on-this-account)
  - [Mirrored repos (private, not forks)](#mirrored-repos-private-not-forks)
  - [Other repos](#other-repos)
- **Coding agents**
  - [Coding agents and harnesses](#coding-agents-and-harnesses)
  - [Agent skills and plugins](#agent-skills-and-plugins)
- **Agents and automation**
  - [Agent orchestration, multi-agent and chat bots](#agent-orchestration-multi-agent-and-chat-bots)
  - [Desktop, voice and computer-use agents](#desktop-voice-and-computer-use-agents)
  - [MCP servers and agent tools](#mcp-servers-and-agent-tools)
  - [Memory and context](#memory-and-context)
- **Models and media**
  - [Models, local inference and AI gateways](#models-local-inference-and-ai-gateways)
  - [Media, voice and creative AI](#media-voice-and-creative-ai)
  - [AI apps and applied AI](#ai-apps-and-applied-ai)
- **Quality and security**
  - [Agent evals and debugging](#agent-evals-and-debugging)
  - [AI security testing](#ai-security-testing)
  - [ML pipelines and orchestration](#ml-pipelines-and-orchestration)
- **Learning**
  - [Prompts](#prompts)
  - [Research and reading](#research-and-reading)
  - [Video guides](#video-guides)
- **Watch list**
  - [Ojo](#ojo)

Entries marked **[OJO]** are on the watch list. Entries added from the X repo feeds name the account that posted them.

## Private backups on this account

Backups of my own skills and docs on this GitHub account.

| Repo | What it is |
| --- | --- |
| [Claude_Code_Skills](https://github.com/Vic563/Claude_Code_Skills) | Complete mirror of `~/.claude/skills` from the work Mac (158 skills) |
| [Codex_Skills](https://github.com/Vic563/Codex_Skills) | Backup of Codex skills |
| [Agents_Skills](https://github.com/Vic563/Agents_Skills) | Backup of the shared agent skills folder (`~/.agents/skills`) |
| [Claude_Code_Docs](https://github.com/Vic563/Claude_Code_Docs) | Saved Claude Code docs: eval-builder, Claude Ship, Code Review (managed), PR Steward, `/ship` & `/steward`, `/code-review` (local) |

## Mirrored repos (private, not forks)

Private copies of outside repos I use, with their upstream source.

| Repo | Upstream | What it does |
| --- | --- | --- |
| [100x-engineer-skill](https://github.com/Vic563/100x-engineer-skill) | [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | Turns prompts into formally verified, production-ready code (former Cursor engineer) |
| [macuse](https://github.com/Vic563/macuse) | [fitchmultz/macuse](https://github.com/fitchmultz/macuse) | Native macOS desktop automation for coding agents without moving the cursor |
| [freefall](https://github.com/Vic563/freefall) | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Voice + screen agent for macOS, OpenAI Skydive alternative |
| [glide](https://github.com/Vic563/glide) | [kendrekaran/glide](https://github.com/kendrekaran/glide) | **The Freefall from the AI LABS video** (repo was renamed from kendrekaran/freefall). Real-time Mac control by voice or text; works with Claude Code, OpenAI, Gemini, Ollama and more |
| [mdarena](https://github.com/Vic563/mdarena) | [HudsonGri/mdarena](https://github.com/HudsonGri/mdarena) | Benchmark your CLAUDE.md against your own PRs |
| [skylight](https://github.com/Vic563/skylight) | [kidGodzilla/skylight](https://github.com/kidGodzilla/skylight) | Talk to your Mac and it does the work; lives in the notch |

## Other repos

My own projects.

| Repo | What it is |
| --- | --- |
| [PersonalRunway](https://github.com/Vic563/PersonalRunway) | macOS menu bar app for coding subscription allowance, reset credits, usage tracking |
| [victorflow](https://github.com/Vic563/victorflow) | On-device dictation for macOS (Parakeet/Whisper STT) |
| [QuickCapture](https://github.com/Vic563/QuickCapture) | Quick capture app |
| [AudioRouter](https://github.com/Vic563/AudioRouter) | Audio routing |
| [browser-ram-lab](https://github.com/Vic563/browser-ram-lab) | macOS RAM benchmark for Edge and Brave |
| [alejandra-learning](https://github.com/Vic563/alejandra-learning) | iPad pre-K learning app |
| [lippy](https://github.com/Vic563/lippy) | Silently mouth text at your Mac's webcam; Lippy types it |
| [PiG-V](https://github.com/Vic563/PiG-V) | Go port of the Pi coding agent (TypeScript codebase) |

## Coding agents and harnesses

Tools that run, manage or switch between coding agents.

- [Orca](https://github.com/stablyai/orca): runs several AI agents in parallel on your existing Claude Code or Codex accounts; give instructions from Slack or GitHub and review the diff before merging the result (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [T3 Code](https://github.com/pingdotgg/t3code): one interface for several coding agents (Claude Code, Codex, OpenCode and others) that hands off a session, with its conversation and code, to another computer to continue (posted by @NikolaiHri60143 and @opensourcelab9, added 2026-12-18 from X)
- [Crush](https://github.com/charmbracelet/crush): terminal coding agent from Charmbracelet, 1.0; hands the keyboard to you for passwords, 2FA or interactive prompts, and keeps big tool outputs on disk to save context (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [MiniMax Code](https://github.com/MiniMax-AI/minimax-code): MiniMax's coding agent harness; MiniMax measured about 2.8x difference in token use between harnesses running the same model on the same 230 tasks (posted by @opensourcelab9, added 2026-12-18 from X)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent): Nous Research agent, now at 1.0, that writes what it learns into its own procedure notes as you use it (posted by @opensourcelab9, added 2026-12-18 from X)
- [OpenWork](https://github.com/different-ai/openwork): open-source desktop agent workspace built on OpenCode, a Claude Cowork style setup that can reuse Cowork skills, plugins and MCP servers and works with your own keys or local models (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [Tura](https://github.com/Tura-AI/tura): Rust-based local coding agent runtime that runs multi-step tasks (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Codealong](https://github.com/codealong/codealong): desktop app and CLI for macOS and Linux that organizes coding agent sessions (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)

## Agent skills and plugins

Skills, plugins and rule sets that change how a coding agent works.

- [Ponytail](https://github.com/DietrichGebert/ponytail): makes an AI agent think like "the laziest senior developer" and skip code it doesn't need to write; checks existing features and standard tools first, then changes only what's needed (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Archify](https://github.com/tt-a1i/archify): skill that turns goals, plans and existing code into interactive diagrams; 10 diagram types including architecture and flow diagrams, also usable to find code problems (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Superpowers](https://github.com/obra/superpowers): plugin that makes a coding agent follow a design, plan and test workflow; older versions could delete notes not yet committed to git during cleanup (posted by @opensourcelab9, added 2026-12-18 from X)
- [mattpocock/skills](https://github.com/mattpocock/skills): Matt Pocock's skills for real engineers, taken from his .agents directory (posted by @trending_repos and @NikolaiHri60143, added 2026-12-18 from X)
- [gemini-skills](https://github.com/google-gemini/gemini-skills): Google Gemini skills for coding agents that give the model current SDK usage; includes a RAG skill added Dec 17 (posted by @opensourcelab9, added 2026-12-18 from X)
- [icm-architect](https://github.com/RinDig/icm-architect): skill that designs a folder layout an AI can follow step by step, and can reorganize existing folders the same way (posted by @so_ainsight, added 2026-12-18 from X)
- [awesome-design-md](https://github.com/VoltAgent/awesome-design-md): collection of DESIGN.md files describing well-known brands' design rules, so a coding AI builds screens in that style (posted by @so_ainsight, added 2026-12-18 from X)
- [last30days-skill](https://github.com/mvanhorn/last30days-skill): skill that researches a topic across 15+ sources such as Reddit, X, YouTube, TikTok and Hacker News and summarizes it (posted by @so_ainsight, added 2026-12-18 from X)
- [Impeccable](https://github.com/pbakaus/impeccable): design skill and local checker with 62 rules that catch generic AI-looking front-end design in agent-written UI code, without calling a model (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill): Cloudflare skill that has an AI look for security weaknesses in code; rebuilt Dec 9 (posted by @NikolaiHri60143 and @opensourcelab9, added 2026-12-18 from X)

## Agent orchestration, multi-agent and chat bots

Running teams of agents, and putting AI assistants into chat apps or workflows.

- [LangBot](https://github.com/langbot-app/LangBot): open-source platform for adding AI assistants to chat apps like Discord, Slack, LINE and Telegram; supports auto-replies based on internal documents and plugins (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Sellbird](https://github.com/ethanplusai/sellbird): sales assistant that runs on your own Claude or ChatGPT plan; finds prospects and their contacts, verifies contact details, and drafts cold emails (sent only after your approval) (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Superbot](https://github.com/davidondrej/superbot): team of AI bots, each with a name, a job, its own memory and a computer, and cron routines for scheduled runs (posted by @gittrend_io, added 2026-12-18 from X)
- [Friday](https://github.com/splashxmoon/friday-code): desktop app (macOS, Windows, Linux) that runs teams of coding agents such as Claude Code and Codex (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Aixle Flow](https://github.com/AixleHQ/flow): self-hosted Kanban board where moving a card into a column starts a coding agent workflow (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [RocketRide](https://github.com/rocketride-org/rocketride-server): open-source AI agent runtime and meta-harness for multi-agent pipelines, with a C++ engine (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [OpenAutark](https://github.com/teydra/OpenAutark): local-first desktop app where a manager agent delegates tasks to specialist AI agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [intentic](https://github.com/intentic/intentic): multi-agent workspace for running Claude Code, Codex, Cursor and other coding agents in sandboxes (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Orkas](https://github.com/Orkas-AI/Orkas): local-first multi-agent desktop app where a Commander agent coordinates other agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)

## Desktop, voice and computer-use agents

Agents that control a computer by voice, text or screen actions.

- [OpenSky](https://github.com/saadkamal/opensky): open-source desktop agent controlled by voice or text; opens apps, clicks, scrolls and types across windows on macOS, Windows and Linux, and works offline with Ollama and Whisper (posted by @gittrend_io, added 2026-12-18 from X)
- [Heard](https://github.com/heardlabs/heard): macOS app that reads your coding agent's progress aloud, speaking a short summary when Claude Code or Codex finishes or fails; runs locally with Kokoro (posted by @gittrend_io, added 2026-12-18 from X)

## MCP servers and agent tools

MCP servers, browser and CLI tools, and utilities agents call.

- [Context Mode](https://github.com/mksglu/context-mode): free local extension that keeps tool output from filling the AI's context window; stores large outputs on your computer and passes back only the needed parts via search (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [WorldMonitor](https://github.com/koala73/worldmonitor): dashboard that tracks world news, conflicts, shipping, markets and country risk in real time on one map; includes an interface AI can call directly (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [OpenCLI](https://github.com/jackwener/OpenCLI): lets Claude Code or Cursor operate websites through your logged-in Chrome, with dedicated commands for 100+ sites (posted by @so_ainsight, added 2026-12-18 from X)
- [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp): official Chrome team MCP server that lets coding agents inspect the DOM, network errors and memory snapshots and set network mocks in a real Chrome (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server): official MCP server exposing Firecrawl web search, scraping and crawling to AI agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [StashDock](https://github.com/StashDock/StashDock): local library for links, files and prompts to reuse with AI; imports browser bookmarks and exposes the library to AI apps through MCP (posted by @gittrend_io, added 2026-12-18 from X)
- [TabRetake](https://github.com/gnawbit/tabretake): records a run through your web app as a JSON script, then replays it with Playwright and FFmpeg to re-render demo MP4s, README GIFs and vertical clips; usable as a skill in coding agents (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [Passenger](https://github.com/Zaneris/passenger): free open-source cross-platform C# / .NET IDE with a step-back debugger, exposed to AI agents such as Claude Code and Codex over MCP for breakpoints, stepping and profiling (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [REA (Reverse Engineer Anything)](https://github.com/morluto/rea): reverse engineering toolkit for AI coding agents covering binaries, Electron apps, websites, .NET, APKs and firmware, with Ghidra, IDA and Hopper integration and MCP setup (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [zword](https://github.com/sai2fast/zword): reverse engineering engine that decompiles every function in a binary for AI agents, with a native MCP server and answers that cite the original bytes (posted by @gittrend_io, added 2026-12-18 from X)
- [Infisical](https://github.com/Infisical/infisical): open-source platform for managing secrets, certificates and access, including credentials used by AI agents (posted by @so_ainsight, added 2026-12-18 from X)

## Memory and context

Long-term memory, shared context and retrieval for agents.

- [Hindsight](https://github.com/hindsightai/hindsight): long-term memory for AI agents that improves with use; cross-checks and organizes collected facts and builds up judgments used for decisions (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [ClickHouse Loom](https://github.com/ClickHouse/loom): self-hosted shared memory, document search and code intelligence for agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Moss](https://github.com/usemoss/moss): low-latency LLM inference with built-in retrieval for real-time and long-running agents, with Python, TypeScript and OpenAI-compatible APIs (posted by @gittrend_io, added 2026-12-18 from X)

## Models, local inference and AI gateways

Models, local model runners, inference servers, gateways and API lists.

- [Qwen4-35B-A3B-Uncensored-Heretic-v3 (GGUF)](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF): uncensored Heretic v3 GGUF quant of Qwen4 35B (A3B MoE)
- [all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) (by @0xCodila, MIT; source: [DataChaz post](https://x.com/DataChaz/status/2133502524955283811), added 2026-12-17): one command (`uai`) checks your GPU, RAM and free disk, picks the strongest local uncensored model that fits from hundreds of ranked models, then installs and tunes it in Ollama as `my-ai` with an 8K to 64K context; works offline after setup. Supports macOS (Apple Silicon uses 75% of RAM as the model budget), Linux and Windows. macOS/Linux install: `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`. Also has `uai list`, `uai test`, `uai compare`, `uai code claude|codex|opencode` and `uai phone`
- [Magnitude](https://github.com/magnitudedev/magnitude): runs large AI models on an ordinary Mac or PC by splitting them across GPU, RAM and SSD; works on Apple Silicon, NVIDIA, AMD, or CPU only (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Strata](https://github.com/Niko1221/Strata): free local engine for running larger AI models on Windows, Mac and Linux, with one-click install (posted by @so_ainsight and @opensourcelab9, added 2026-12-18 from X)
- [Unsloth](https://github.com/unslothai/unsloth): local UI to run and fine-tune LLMs and diffusion models on your own computer, supporting GGUF and MLX formats (posted by @so_ainsight and @opensourcelab9, added 2026-12-18 from X)
- [Infire](https://github.com/cloudflareresearch/infire): Cloudflare's open-source Rust LLM inference engine (Apache-2.0) (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [Project Maya](https://github.com/mw00/project-maya): runs large models like GLM-5.3 and DeepSeek on your own GPU from 8 GB of VRAM by keeping active experts on the GPU and spilling the rest to RAM and SSD; OpenAI- and Anthropic-compatible API (posted by @gittrend_io, added 2026-12-18 from X)
- [TurboFieldfare](https://github.com/drumih/turbo-fieldfare): runs Gemma 4 26B-A4B in about 2 GB of RAM on any M-series Mac by streaming from SSD (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Rapid-MLX](https://github.com/raullenchai/Rapid-MLX): MLX-based local inference server for Apple Silicon with an OpenAI-compatible API (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Respan Gateway](https://github.com/respanai/respan-gateway): self-hosted AI gateway in Rust that translates between OpenAI, Anthropic and other AI APIs (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Cognipeer Console](https://github.com/Cognipeer/console): self-hosted multi-tenant AI gateway and control plane with monitoring, evaluation and observability (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Kaeso](https://github.com/logicplanes/kaeso): self-hosted AI gateway in Rust with OpenAI- and Anthropic-compatible APIs and spend budgets (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Off Grid AI Mobile](https://github.com/off-grid-ai/OGAM): offline on-device AI app for iOS and Android that runs GGUF LLMs, vision models and Whisper (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis): hand-verified list of free AI APIs: 89 providers and 458 models, with base URLs, model IDs, limits and code samples (posted by @gittrend_io, added 2026-12-18 from X)

## Media, voice and creative AI

Video, image, music, 3D and speech tools.

- [HyperFrames](https://github.com/heygen-com/hyperframes): open-source editor that exports animations built in HTML straight to MP4; edit your own footage or recreate videos with AI help (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [autoclip](https://github.com/zhouxiaoka/autoclip): desktop tool that cuts podcasts and long videos into short clips with subtitles, thumbnails and post text; core processing runs locally (posted by @so_ainsight, added 2026-12-18 from X)
- [explainer-video](https://github.com/doorlessai/explainer-video): skill that renders 1080p explainer videos in the style of channels like Vox and 3Blue1Brown using Three.js, WebGL and Canvas code, driven by coding agents; 100+ templates (posted by @NikolaiHri60143 as kaomei/explainer-video, which now redirects here; added 2026-12-18 from X)
- [cinematic-skill](https://github.com/Moh4696/cinematic-skill): coding agent skill that builds narrated cinematic films from code, writing script, voice timing and scenes from one prompt (posted by @gittrend_io, added 2026-12-18 from X)
- [motion-skills](https://github.com/iart-ai/motion-skills): coding agent skill pack for motion graphics (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Qwen-SVG](https://github.com/QwenLM/Qwen-SVG): Alibaba Qwen project that generates images, animation, multilingual text and even speech, sound effects and music inside a single .svg file that plays in a browser (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [ACE-Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash): generates full songs from text prompts locally on Apple silicon, NVIDIA, AMD, Vulkan or CPU, streaming audio while it generates (posted by @gittrend_io, added 2026-12-18 from X)
- [Mimvox](https://github.com/tarpetos/mimvox): clones your own voice on your computer and speaks text in about 60 languages, including dubbing videos (posted by @gittrend_io, added 2026-12-18 from X)
- [VoiceInk](https://github.com/beingpax/voiceink): open-source local speech-to-text for macOS using whisper.cpp, Parakeet or SenseVoice, with per-app polish modes and custom dictionaries (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [VoxtMini](https://github.com/hehehai/VoxtMini): on-device voice input for macOS using Apple Silicon speech recognition (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [AudioSmith](https://github.com/hehehai/AudioSmith): local macOS voice studio on Apple Silicon (MLX) with an MCP server (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Sculta](https://github.com/wrong-nebula/sculta): pure-Rust 3D modeling engine that lets AI agents build and export models, with zero-GPU renders and SVG blueprints (posted by @gittrend_io, added 2026-12-18 from X)
- [ai-studio-skill](https://github.com/scrolltide/ai-studio-skill): skill that builds scroll-driven landing pages from nine real source builds, checked with screenshots at scroll checkpoints (posted by @gittrend_io, added 2026-12-18 from X)
- [Game-Anything](https://github.com/HKUDS/Game-Anything): AI tool that turns learning topics into interactive browser games (posted by @gittrend_io, added 2026-12-18 from X)

## AI apps and applied AI

End-user AI apps and AI applied to specific fields.

- [Natively](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant): free local AI meeting and class assistant with live transcription, notes and local RAG; bring your own key or local model (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [hypequery](https://github.com/hypequery/hypequery): embedded semantic layer for ClickHouse in TypeScript and Python (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [AutoSim](https://github.com/SakanaAI/AutoSim): Sakana AI framework where a coding agent writes, runs and revises human-readable physics simulator code to fit measured data (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading): free course and toolkit for learning systematic trading with Claude as a tutor, with 44 strategies and 13 runnable Python backtests (posted by @gittrend_io, added 2026-12-18 from X)
- [open-net-worth](https://github.com/open-net-worth-ai/open-net-worth): self-hosted finance app where an AI agent can read and change your ledger, with tool approval on by default (posted by @gittrend_io, added 2026-12-18 from X)
- [AlphaSift](https://github.com/ZhuLinsen/alphasift): multi-market quantitative equity screener and research agent (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press): generates agent-first CLIs, Claude Code/Codex skills and MCP servers from API documentation or websites (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)

## Agent evals and debugging

Benchmarks, failure analysis and reliability checks for agents.

- [NVIDIA AutoFA](https://github.com/NVIDIA/AutoFA) (source: [@RoundtableSpace post](https://x.com/i/status/2133498687863111832), added 2026-12-17). Automated failure analysis for models and agent harnesses, research preview, Apache-2.0 / CC-BY-4.0. Reads completed evaluation runs (local NeMo Gym / Harbor folders, remote EvalRDL, or existing AutoFA Parquet / trajectory JSONL) and explains why rollouts failed: an optional preflight cheating screen, bottom-up failure discovery where Claude Code or Codex writes reusable Python detectors (`detect(item) -> bool`) with coverage and evidence, top-down taxonomy classification (`autofa classify`), efficiency metrics, and rubric detectors (`autofa detect`). Analysis is driven by a signed-in Claude Code or Codex; LLM detectors use any OpenAI-compatible endpoint, including local vLLM / SGLang. Install: `uv sync --python 3.12 --inexact`, then `uv run --no-sync autofa`. Saved detectors live in `library.json` and can seed a later analysis with **Continue from library**. Note: raw Claude Code (`~/.claude/projects`), Codex and Pi session JSONL files are not accepted directly (tested: "unsupported rollout schema"); convert each session into one JSONL record with `steps` (or `response`) plus `is_correct` or `reward`, or run the agents under Harbor.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench): open-source benchmark for evaluating browser AI agents on everyday online tasks (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Duel](https://github.com/bottomless/agent-duel): desktop app for blind head-to-head coding agent comparisons in parallel (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer): deterministic static scanner that finds reliability and safety gaps in agent code (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Network Access Probe](https://github.com/trustabl/agent-network-access-probe): runs agent tools in an OpenShell or Docker sandbox, records the network endpoints they reach, and generates a network policy (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)

## AI security testing

AI agents and tools for authorized security testing.

- [Decepticon](https://github.com/BitterSecurity/Decepticon): autonomous red team hacking agent that looks for weaknesses from an attacker's view, meant only for authorized targets (posted by @so_ainsight and @trending_repos, added 2026-12-18 from X)
- [Shannon](https://github.com/KeygraphHQ/shannon): open-source AI penetration testing tool for web apps and APIs that tries real exploits to confirm a finding, meant only for your own or authorized systems (posted by @NikolaiHri60143, added 2026-12-18 from X)

## ML pipelines and orchestration

Workflow orchestrators for ML and data pipelines.

- [Kestra](https://github.com/kestra-io/kestra): event-driven workflow orchestration platform (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Prefect](https://github.com/PrefectHQ/prefect): Python workflow orchestration for data and ML pipelines (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Argo Workflows](https://github.com/argoproj/argo-workflows): Kubernetes-native workflow engine for jobs and pipelines (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Kubeflow](https://github.com/kubeflow/kubeflow): machine learning toolkit for Kubernetes (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Dagster](https://github.com/dagster-io/dagster): data and ML pipeline orchestrator built around software-defined assets (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)

## Prompts

### Expert Knowledge-Gap Prompt

Source: [Matt Shumer post](https://x.com/i/status/2133753494179864591) (added 2026-12-17). Paste this prompt after your request.

```text
An expert gets way more out of you than I do, because they know what to ask for. So don't do my prompt. Do theirs.

Before you touch anything, even to look around, take the end thing I want, throw out how I said to get it, and write me the prompt the best person in the world at it would give their Claude. Just a few lines. Actually name them. They have great prompting skills and know how to work the curvature of the LLM.

It opens with what wins: the best tool there is, even one I've never heard of, or you building it from scratch. Name the runners up and why they lose, mine included. Then the few key things they'd ask for that change everything.

Then do that, not a nicer version of mine. If it needs money or an account from me, stop and ask, don't settle for second best. Be massively ambitious. You were trained on data from before your time, so you can do VASTLY more than you think. Look at it the way they would, and keep going till they'd put their name on it.

If it's a question, a chore or a one line fix, or I say it has to be my way, just do it.
```

## Research and reading

Articles, docs and guides.

- [How to run an agent research lab](https://www.attentionheads.ai/p/how-to-run-an-agent-research-lab): Attention Heads
- [Claude Code Docs](https://code.claude.com/docs): index at `llms.txt`; site search API at `/.well-known/search?q={query}` for agents

- [Which Claude Code command should you run before merge? /code-review, /ship or /steward](https://x.com/i/article/2133619849419018240) (X Article by Daniel San / @dani_avila7, [X post](https://x.com/i/status/2133644119692239063), [quoted article post](https://x.com/i/status/2133636234295828596), added 2026-12-17). All three run locally in your Claude Code session, in your clone, with your git and gh sign-ins. They are local commands, not the org-wide Claude Ship or PR Steward agents.

  | Command | What it does | Use it when |
  | --- | --- | --- |
  | `/code-review` | Reviews the branch commits not yet on the remote default branch plus uncommitted changes to tracked files, and reports bugs. Nothing leaves your machine. One review, no PR, no waiting on CI. | You want a second pass before you commit or open a PR, you are reviewing a teammate's branch or PR and want findings rather than actions, or you want to decide yourself what gets fixed. |
  | `/ship` | Commit, push, open the PR as you, run `/code-review` on the change, then watch the PR until it is ready to merge. | Your change is finished and you want it in front of reviewers, your CI is flaky or slow, or you will keep working in a second clone while the first gets the PR to green. |
  | `/steward` | Only the watch: checks, comments and fixes on a PR that is already open. Skips commit, push and review. | You opened the PR yourself (own template or draft), Claude already reviewed the change, or a watch stopped and you want to restart it. |

  - **`/code-review` details:** effort level from low to max (`/code-review high`); low gives a few high-confidence findings, max starts many reviewers and costs more. `--fix` applies findings to your working tree; `--comment` posts them as inline PR comments.
  - **`/ship` details:** the commit message is written from the session conversation, with a few seconds to press Esc before the commit and again before the push. If you are on the default branch it creates a new branch first. Review effort defaults to high; pass another level, e.g. `/ship low`.
  - **The watch (`/ship` and `/steward`):** Claude works on its own review findings, failing checks (reads GitHub Actions logs and re-runs failed jobs), merge conflicts, and comments from reviewers it trusts (on GitHub, people with write access). It pushes fixes and answers threads, but never approves or merges; Claude Code blocks merge, approve, auto-merge and force-push commands while it acts. The watch ends when the PR is merged or closed, or after seven days, and it also ends if you close the session, check out another branch, or press Esc. Add a trusted review bot with `+`, e.g. `/steward +my-lint-bot`.
  - **Caveats:** run a watch only where you trust everyone who can merge to the base branch or push to your branch, because they can end up running programs on your computer with your credentials. `/ship` checks file names for secrets (such as `.env`), not their contents. If auto-merge is on, a Claude action that satisfies the rules (like resolving a thread) can trigger the merge. Keep the session open, the computer awake and the branch checked out, since Claude edits the same checkout you do.
  - **Author's advice:** adopt these one step at a time rather than jumping straight to full automation.

## Video guides

Click a thumbnail to watch.

<table>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=bs5dZr_g2NU"><img src="https://i.ytimg.com/vi/bs5dZr_g2NU/hqdefault.jpg" width="240" alt="This NEW Prompting Technique Will Make You Better Than 99% of Claude Users"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=bs5dZr_g2NU">This NEW Prompting Technique Will Make You Better Than 99% of Claude Users</a></b><br>
<sub>Chase AI · 11:24 · Dec 17, 2026</sub><br><br>
Chase AI argues that asking for too little caps what AI gives you, and that the fix is ambitious prompting: ask for 100x faster or 100x better, or use Shopify CEO Tobi Lütke's "cracked engineer" prompt that says someone already found the improvement. On his AI video editing skill, "make it 100 times better and 100 times faster" cut HD rendering from 30 minutes to 9 to 13 minutes and raised layout error detection from 23 to 67 of 68 cases, and the cracked engineer prompt with Astra 6.3 persistent mode made repeated clip preparation 315 times faster. He also covers why big asks push models past small edge fixes and Felix Rieseberg's four types of ambition (speed, altitude, depth and range), and shows it working on subjective goals like making sound design 1,000 times better.<br><br>
<b>Topics:</b> ambitious prompting · Claude Code and Codex · asking for more
</td>
</tr>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=uGon_IFPOpc"><img src="https://i.ytimg.com/vi/uGon_IFPOpc/hqdefault.jpg" width="240" alt="This New Release Just Gave Claude Code Its Own Skydive"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=uGon_IFPOpc">This New Release Just Gave Claude Code Its Own Skydive</a></b><br>
<sub>AI LABS · 13:07 · Dec 17, 2026</sub><br><br>
OpenAI Skydive lets ChatGPT see your screen and click and type for you while you talk, but only inside ChatGPT. This video installs <b>Freefall</b> (now <a href="https://github.com/Vic563/glide">glide</a>), a free, open-source version that runs on Claude Code, changes 3 settings, and puts it to work on a real app.<br><br>
<b>Topics:</b> Mac voice and screen agent · Skydive alternative · Claude Code
</td>
</tr>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=0I8RT2icZRY"><img src="https://i.ytimg.com/vi/0I8RT2icZRY/hqdefault.jpg" width="240" alt="Give me 8 minutes and I'll slap your Claude into shape"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=0I8RT2icZRY">Give me 8 minutes and I'll slap your Claude into shape</a></b><br>
<sub>I versus AI · 7:56 · Dec 17, 2026</sub><br><br>
Rules in CLAUDE.md are suggestions Claude can skip, but hooks are enforced. Explains what Claude Code hooks are, walks through every point where one can run from your prompt to Claude's reply, and shows the hooks used daily, including one that guards against deleting files and the ones that didn't work.<br><br>
<b>Topics:</b> Claude Code hooks · hook lifecycle · guardrails
</td>
</tr>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=i6Z0oLwGB7Q"><img src="https://i.ytimg.com/vi/i6Z0oLwGB7Q/hqdefault.jpg" width="240" alt="Built My Own Skydive for Mac and it beats OpenAI's Skydive (really)"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=i6Z0oLwGB7Q">Built My Own Skydive for Mac and it beats OpenAI's Skydive (really)</a></b><br>
<sub>AICodeKing · 8:34 · Dec 17, 2026</sub><br><br>
Introduces <b><a href="https://github.com/aicodeking/PandaDive">PandaDive</a></b>, a Mac agent that runs a command, edits a file or fetches a page before it touches the mouse, so it can finish jobs faster than screen-clicking Skydive. Compares the two on 2048, email, RSS and website demos. Works offline with GUI-Owl or with Claude Code, Codex or Gemini, and the app shrank from 311 MB to under 2 MB.<br><br>
<b>Topics:</b> Mac computer-use agent · tools vs screen clicks · PandaComputer-1 model
</td>
</tr>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=goxyQs0ioQ4"><img src="https://i.ytimg.com/vi/goxyQs0ioQ4/hqdefault.jpg" width="240" alt="Memex: Spec-Driven Tool for Team Agentic Coding"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=goxyQs0ioQ4">Memex: Spec-Driven Tool for Team Agentic Coding</a></b><br>
<sub>AI Coding Daily · 18:09 · Dec 17, 2026</sub><br><br>
A look at <b><a href="https://www.memex.ai/">Memex</a></b>, a shared layer between a team and its coding agents (Claude Code, Cursor, Copilot, Codex). It holds the team's decisions and standards so agents query them over MCP instead of grepping markdown, raise decisions they shouldn't make alone, and alert the right teammate when code drifts from the spec.<br><br>
<b>Topics:</b> spec-driven development · team agent context over MCP
</td>
</tr>
<tr>
<td width="260" valign="top"><a href="https://www.youtube.com/watch?v=42RGDIcHfAs"><img src="https://i.ytimg.com/vi/42RGDIcHfAs/hqdefault.jpg" width="240" alt="There's a New (Better?) Way to Automate the Browser"></a></td>
<td valign="top">
<b><a href="https://www.youtube.com/watch?v=42RGDIcHfAs">There's a New (Better?) Way to Automate the Browser</a></b><br>
<sub>Exe Dev · 4:27 · Dec 16, 2026</sub><br><br>
Demos <b><a href="https://github.com/boldsoftware/shoulder">Shoulder</a></b>, a tool that makes an LLM see exactly what you're looking at, in the terminal or the browser, so it can help with or automate what's on your screen.<br><br>
<b>Topics:</b> browser automation · sharing your screen context with an LLM
</td>
</tr>
</table>

## Ojo

Things to keep an eye on.

- **[OJO]** [Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/) (Thinking Machines, [Mira Murati post](https://x.com/i/status/2133650714086056393)): AI collaborator that perceives continuously, communicates judiciously, and takes action when needed; available to try in the US (added 2026-12-17)

> Keep this repository **private**. Single-page tracker of everything I use; update this file as tools change.

# Victor's Sites & Tools

Single-page tracker of the sites, tools, repos and resources I use, grouped by category. Last updated 2026-12-26.

## Contents

- **My agents**
  - [My agents](#my-agents)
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
    - [Open-source OpenAI Skydive alternatives](#open-source-openai-skydive-alternatives)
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
    - [Claude Code and coding agents](#claude-code-and-coding-agents)
    - [Prompting, skills and usage optimization](#prompting-skills-and-usage-optimization)
    - [Agents and automation workflows](#agents-and-automation-workflows)
    - [MCP and tools](#mcp-and-tools)
    - [Local models and fine-tuning](#local-models-and-fine-tuning)
    - [App builders](#app-builders)
    - [AI for productivity and Office](#ai-for-productivity-and-office)
    - [Image, video, voice and 3D](#image-video-voice-and-3d)
    - [Evals, verification and security](#evals-verification-and-security)
    - [Workshops and talks](#workshops-and-talks)
- **Watch list**
  - [Ojo](#ojo)

Entries marked **[OJO]** are on the watch list. Entries added from the X repo feeds name the account that posted them.

## My agents

These are the agents I use day to day: seven coding agents, plus the Grok CLI and Grok Bot, added 2026-12-23. All nine share the same synced rules.

- [Pi](https://pi.dev): minimal, extensible terminal coding agent (repo: earendil-works/pi, formerly badlogic/pi-mono)
- [OMP](https://github.com/can1357/oh-my-pi): oh-my-pi, a terminal coding agent built on Pi with extra built-in tools
- [Hermes Agent](https://github.com/NousResearch/hermes-agent): Nous Research's self-improving agent that builds skills and memory from experience
- [Factory Droid](https://factory.com): Factory's Droid coding agent for the terminal, IDE and CI
- [Claude Code](https://github.com/anthropics/claude-code): Anthropic's agentic coding tool for the terminal, IDE and desktop
- [Codex](https://github.com/openai/codex): OpenAI's coding agent for the terminal, IDE and cloud
- [Antigravity](https://antigravity.google): Google's agent-first development platform with an editor, CLI and agent manager
- Grok CLI: xAI's Grok Build terminal coding agent (`grok`). It reads the shared rules through Claude compatibility
- Grok Bot: my primary assistant bot and single point of contact, which routes work to my other bots and follows the same shared rules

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

- [Tern](https://stencil.so/tern): Manage Oh My Pi sessions in a native terminal workspace that keeps sessions running after windows close. [Source](https://x.com/acrogenesis/status/2134688106246799685).
- [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code): MIT-licensed course that builds a Claude Code-style agent harness from scratch in 17 progressive lessons, covering the agent loop, tool use, permissions, hooks, subagents, skill loading, context compaction, memory, cron scheduling, agent teams and MCP plugins. [Original bookmark](https://x.com/i/status/2134560231355207728).

- [PI-Desktop](https://github.com/vastsa/PI-Desktop): A local-first desktop workspace that keeps coding agents, models, plugins, and projects together across macOS, Windows, and Linux. [Original bookmark](https://x.com/GitTrend0x/status/2133819573686145429).

- [Pi Web](https://github.com/zhudatou630/pi-web): local browser workspace for the Pi coding agent that shares Pi's local config and session files, so a session started in the terminal can continue in the browser and back; multi-tab split chat, side chats, Git diffs, file editing, notes, built-in terminal and browser (MIT; started as a fork of agegr/pi-web) (posted by [@Shoumya23 on X](https://x.com/i/status/2134629041026261452), added 2026-12-20 from X)

- [FreeHand](https://github.com/microsoft/FreeHand): minimal agent harness from Microsoft Research that keeps only one bash tool, a roughly 200-word prompt, a context the model manages itself, and a meter for context, cost and time, leaving the rest to the model; part of the AgentOpt series (MIT) (posted by [@xiaomovps on X](https://x.com/xiaomovps/status/2134807562117960004), added 2026-12-20 from X)

- [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent): roughly 100-line AI agent from the SWE-agent team that solves GitHub issues or helps in the command line, with no huge configs or giant monorepo; scores over 74% on SWE-bench verified (MIT) (posted by [@xiaomovps on X](https://x.com/xiaomovps/status/2134807562117960004), added 2026-12-20 from X)

- [zerostack](https://github.com/gi-dellav/zerostack): lightweight coding agent written in Rust, optimized for memory footprint and performance (GPL-3.0) (posted by [@xiaomovps on X](https://x.com/xiaomovps/status/2134807562117960004), added 2026-12-20 from X)

- [CoreCoder](https://github.com/he-yufeng/CoreCoder): minimal AI coding agent (about 1,000 lines of Python) inspired by Claude Code that works with any LLM, described as NanoGPT for coding agents; formerly NanoCoder (MIT) (posted by [@xiaomovps on X](https://x.com/xiaomovps/status/2134807562117960004), added 2026-12-20 from X)

- [Aider](https://github.com/Aider-AI/aider): AI pair programming in your terminal (Apache-2.0) (posted by [@xiaomovps on X](https://x.com/xiaomovps/status/2134807562117960004), added 2026-12-20 from X)

Tools that run, manage or switch between coding agents.

- [Orca](https://github.com/stablyai/orca): runs several AI agents in parallel on your existing Claude Code or Codex accounts; give instructions from Slack or GitHub and review the diff before merging the result (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [T3 Code](https://github.com/pingdotgg/t3code): one interface for several coding agents (Claude Code, Codex, OpenCode and others) that hands off a session, with its conversation and code, to another computer to continue (posted by @NikolaiHri60143 and @opensourcelab9, added 2026-12-18 from X)
- [Crush](https://github.com/charmbracelet/crush): terminal coding agent from Charmbracelet, 1.0; hands the keyboard to you for passwords, 2FA or interactive prompts, and keeps big tool outputs on disk to save context (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [MiniMax Code](https://github.com/MiniMax-AI/minimax-code): MiniMax's coding agent harness; MiniMax measured about 2.8x difference in token use between harnesses running the same model on the same 230 tasks (posted by @opensourcelab9, added 2026-12-18 from X)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent): Nous Research agent, now at 1.0, that writes what it learns into its own procedure notes as you use it (posted by @opensourcelab9, added 2026-12-18 from X)
- [OpenWork](https://github.com/different-ai/openwork): open-source desktop agent workspace built on OpenCode, a Claude Cowork style setup that can reuse Cowork skills, plugins and MCP servers and works with your own keys or local models (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [Tura](https://github.com/Tura-AI/tura): Rust-based local coding agent runtime that runs multi-step tasks (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Codealong](https://github.com/codealong/codealong): desktop app and CLI for macOS and Linux that organizes coding agent sessions (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [OpenCode](https://github.com/anomalyco/opencode): open-source coding agent with build and read-only plan modes, subagents, CLI and desktop app (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [jcode](https://github.com/1jehuang/jcode): high-performance Rust terminal coding agent harness built for heavy multi-agent workflows and parallel swarm collaboration (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [dsh-go](https://github.com/ccch1mneyyy/dsh-Go): cross-platform mobile and desktop client for running DeepSeek Harness, Claude Code and Codex locally or controlling remote machines (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [Harness2](https://github.com/google-research/harness2): Google Research open-source AI agent harness (Apache 2.0) designed to improve agent task performance without changing the underlying model (posted by @opensourcelab9, added 2026-12-21 from X)
- [Plannotator](https://github.com/backnotprop/plannotator): local review and annotation workspace for plans, diffs and feedback from coding agents like Claude Code, Codex and Gemini CLI (posted by @NikolaiHri60143, added 2026-12-22 from X)
- [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent): Prime Intellect's self-improving Recursive Language Model (RLM) agent harness for coding workflows and long-running autonomous tasks (posted by @NikolaiHri60143, added 2026-12-23 from X)

## Agent skills and plugins

- [/be-delusional](https://github.com/DannyMac180/skills/tree/main/be-delusional): Dan McAteer's free, open-source Attention Heads skill. Give it a task or improvement idea and it raises the target by an order of magnitude, naming the tame ceiling, the 10x to 100x lever, the hard invariant, and the proof bar, then rewrites the prompt and stops so you can review it. [Source](https://x.com/daniel_mac8/status/2136888895983780226). [Install notes](https://www.attentionheads.ai/p/be-delusional).
- /excellent-explainer: Dan McAteer's skill, which he says he made by turning [Alex Albert's explainer video prompt tip](#explainer-video-prompt-tip-from-alex-albert) into a reusable skill. He then used it to create an explainer video about Boris Cherny's "verify" pattern (give Claude a way to check its own work). The post does not link the skill file, and it was not found in the thread or in Dan's public [skills repo](https://github.com/DannyMac180/skills) as of Dec 24, 2026, so only this record is kept here. [Source](https://x.com/daniel_mac8/status/2136137462439096732).
- [/tear-apart (micr-tear-apart)](https://github.com/Microck/skills/tree/main/skills/micr-tear-apart): Microck's skill that guides an agent to find concurrency, state and protocol bugs in any repository. Built on [tear](https://github.com/anomalyco/tear) by @anomalyco, it tests real code thoroughly with no internal mocks, and can run with a time or step limit or overnight. Install with `npx skills add Microck/skills`. [Source](https://x.com/JustMicrock/status/2135769368197763536).
- [Anthropic Doc Co-Authoring](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md): Draft specs and decision documents through context gathering, structured revision and a fresh-reader check. [Source](https://x.com/nurijanian/status/2133989810562052146).
- [Jane Street Socratic Tutor](https://github.com/janestreet/agent_skills): Learn one question at a time with an initial diagnostic, skill tracking and spaced review. [Source](https://x.com/SohamR_7113/status/2134625025181585649).
- [Skills from MCP servers in Claude](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available): Learn how MCP servers deliver reusable instructions alongside tools and how access varies by plan. [Source](https://x.com/DennisCode/status/2134371677358420394).
- [rex-stack](https://github.com/tornikegomareli/rex-stack) adds terminal dashboards, PR panes and session checkpoints to Rex. [Source](https://x.com/tornikegomareli/status/2133938755660923128)
- [fck-prompt](https://github.com/Ngln01ennn/fck-prompt) turns spoken or typed requests into Codex task specifications with project context and verification steps. [Source](https://x.com/N01ennn/status/2133830958528799017)
- [How to fix your CLAUDE.md in four steps](https://x.com/free_ai_guides/status/2133593323818688738): AI Guides explains how Anthropic’s [CLAUDE.md Improver](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-md-management/skills/claude-md-improver/SKILL.md) finds the repo’s instruction files, grades them, and shows proposed edits for approval. Useful for tightening project context without rewriting every file by hand.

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
- [LangSmith Pi Extension](https://github.com/langchain-ai/langsmith-pi-extension): Pi extension that traces Pi coding agent runs to LangSmith, to observe turns, debug tool calls, track token usage and inspect individual LLM calls (MIT) (posted by [@Shoumya23 on X](https://x.com/i/status/2134629041026261452), added 2026-12-20 from X)
- [Pi Background Tasks](https://github.com/ismailsaleekh/pi-background-tasks): Pi extension that runs long shell jobs in the background without blocking, delegates inspect-only child Pi investigations, and combines model perspectives through multi-model Fusion (ISC) (posted by [@Shoumya23 on X](https://x.com/i/status/2134629041026261452), added 2026-12-20 from X)
- [Vision](https://github.com/getpipher/vision): capability-aware vision and paste extension for Pi; sends image analysis to a vision model only when the active model is text-only, and passes images through natively for multimodal models (MIT) (posted by [@Shoumya23 on X](https://x.com/i/status/2134629041026261452), added 2026-12-20 from X)
- [pi-commandcode-provider](https://github.com/patlux/pi-commandcode-provider): unofficial community provider extension that connects Pi, and OMP via `omp plugin install`, to the Command Code Provider API, listing 18 models including Claude, GPT, DeepSeek, Kimi, GLM, MiniMax and Qwen; needs your own Command Code account and a plan with Provider API access (MIT) (posted by [@GitTrend0x on X](https://x.com/i/status/2130558279302496634), added 2026-12-20 from X)
- [pi-extensions](https://github.com/luongnv89/pi-extensions): collection of extensions, 1 skill and 8 themes for Pi: provider bridges to Claude Code, Grok, OpenCode, agy, Cursor and 9router CLI models, plus a status line, message timestamps, a subagents panel, an advisor tool, a sidekick delegate tool and a model debugger (MIT) (posted by [@GitTrend0x on X](https://x.com/i/status/2130558279302496634), added 2026-12-20 from X)
- [pi-gauntlet](https://github.com/jjuraszek/pi-gauntlet): gated workflow for Pi (brainstorm, plan, implement, verify, ship) where each stage must close before the next opens, with a multi-model spec critique, adversarial code review and a final check of the diff and docs against the original prompt; inspired by obra/superpowers and requires the pi-cohort subagent extension (MIT) (posted by [@GitTrend0x on X](https://x.com/i/status/2130558279302496634), added 2026-12-20 from X)
- [tstack catch-up](https://github.com/t3dotgg/tstack/blob/main/skills/catch-up/SKILL.md): Theo's (t3.gg) `catch-up` skill ("ketchup"), MIT, from his [tstack](https://github.com/t3dotgg/tstack) skills repo. Say "catch up" or "catch me up" on an old agent thread and it checks live GitHub and the default branch, then either drops work that is no longer needed (closes the thread's own PRs and issues, cleans up task-started resources, settles the thread) or continues it (rebases onto the latest base with `--force-with-lease` and gives a 15-second plain-English summary of where it stands and the next step). It uses `leaving-pr-comments` for GitHub comments. Its description is only the trigger, "Trigger this if the user says 'catch up' or 'catch me up'.", an example of Theo's advice to write skill descriptions as trigger keywords rather than explanations ([@chantastic on X](https://x.com/chantastic/status/2134426091939098709), [Theo's video on X](https://x.com/theo/status/2134164303947460643), added 2026-12-20 from X)
- [Cinetic](https://github.com/Leonxlnx/cinetic): motion design skill that lets coding agents like Claude Code and Codex direct launch films and animated videos from code (posted by @gittrend_io, @opensourcelab9, @trending_repos, @NikolaiHri60143, added 2026-12-21 from X)
- [blender-skills](https://github.com/arjun988/blender-skills): 94 specialist Blender skills for Cursor, Claude Code, Kiro and Codex with an MCP-powered 3D production pipeline (posted by @so_ainsight, added 2026-12-21 from X)
- [demolab](https://github.com/google-gemini/demolab): official Google Gemini team skills, prompts and scripts used to build and reproduce Gemini model demos (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [seo-skills](https://github.com/everyinfra/seo-skills): free global SEO and GEO workbench skill for Claude Code, Codex and other agent hosts across 18 language markets (posted by @gittrend_io, added 2026-12-21 from X)
- [youtube-research-skills](https://github.com/TubeLabHQ/youtube-research-skills): AI agent skills for YouTube research including outlier videos, niche validation, comment mining and competitor analysis (posted by @gittrend_io, added 2026-12-21 from X)
- [Anthropic Claude API Skill](https://github.com/anthropics/skills/blob/main/skills/claude-api/SKILL.md): official Anthropic reference skill for building with the Claude API and SDKs, updated for Claude Opus 5.6 defaults, model IDs, streaming, tool use, MCP and caching (posted by @opensourcelab9, added 2026-12-22 from X)
- [unrefuse](https://github.com/day50-dev/unrefuse): MIT plugin for Claude Code, OpenCode 2.6+ and Pi that detects false model refusals, strips the refusal from context and switches the turn to a fallback model with cost estimation (posted by @NikolaiHri60143, added 2026-12-23 from X)
- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill): AI UI/UX design skill with a design system generator and delivery checklist for building cleaner frontends with coding agents (posted by @NikolaiHri60143, added 2026-12-24 from X)
- [immersive-section-skill](https://github.com/DanteboIz420/immersive-section-skill): free Claude and ChatGPT skill that turns a reference image and rough prompt into a 3D, scroll-driven website section (posted by @gittrend_io, added 2026-12-24 from X)
- [linkedin-skills](https://github.com/sergebulaev/linkedin-skills): 12 Claude Code and Codex skills for writing LinkedIn posts, crafting comments, analyzing feeds, and managing a publishing cadence from the terminal (posted by @gittrend_io, added 2026-12-24 from X)
- [OpenAI Plugins](https://github.com/openai/plugins): OpenAI's official sample plugins repository for Codex covering integrations like Figma, Notion, app development, and slides (posted by @so_ainsight, added 2026-12-24 from X)
- [ghost-editor](https://github.com/kurbaitaev/ghost-editor): Claude Code skill that turns raw talking-head phone footage into a finished 1080x1920 reel with 21 edit styles, rendering locally on Apple Silicon Macs (posted by @gittrend_io, added 2026-12-25 from X)
- [motion-studio](https://github.com/seeconever/motion-studio): free Claude Code skill and prompt pack for generating motion-design animations with Opus 5.6, including 18 viral clip prompts and fixes for AI-looking motion (posted by @so_ainsight, added 2026-12-25 from X)

## Agent orchestration, multi-agent and chat bots

Running teams of agents, and putting AI assistants into chat apps or workflows.

- [Pi Subagent](https://github.com/mjakl/pi-subagent): lightweight subagent extension for Pi that hands tasks to specialist agents (review, research, testing, docs), each defined in a Markdown file and run in its own isolated Pi process; supports parallel calls, per-agent model, thinking level and tools, and named sessions that resume across turns (MIT) (posted by [@GitTrend0x on X](https://x.com/i/status/2130558279302496634), added 2026-12-20 from X)
- [Everett](https://github.com/raitoxlol/everett): Hand off local work and follow replies across Claude Code, Codex, OMP, Pi and Hermes, with delivery options varying by harness. [Author’s post](https://x.com/Raitox_tech/status/2133847439421411831)
- [one-conv](https://github.com/ClementWalter/one-conv-cli): Send direct messages between running agents, organize discussions by topic and watch exchanges in a shared workspace. [Author’s post](https://x.com/ClementWalter/status/2133973472988844235)
- [agent-bus](https://github.com/anantduggal/agent-bus): Let coding agents such as Claude Code and Codex message each other and share one task list, through plain files on your computer. No server and no account. Recommended by [@anantduggal_ on X](https://x.com/anantduggal_/status/2135929361920409921) as a way for Opus and GPT coding agents to talk to each other (added 2026-12-23 from X)
- [Constella Superagent](https://x.com/taayjuss/status/2133245519401287685): Use a Mac board to move shared artifacts through separate planning, review and build stages.
- [Claude Code cross-session messaging](https://code.claude.com/docs/en/features-overview#cross-session-messaging): Pass findings or warnings between your running Claude Code sessions while they work. [Demo](https://x.com/adocomplete/status/2132551198972739675)
- [Council of High Intelligence](https://github.com/0xNyk/council-of-high-intelligence): Have agents form independent arguments, challenge one another and reach a verdict on a design decision. [Original post](https://x.com/tom_doerr/status/2101263906823880899)
- [Open Cross-session](https://github.com/leeguooooo/open-cross-session): Message Claude Code, Codex and Pi sessions directly or [launch Claude Code or Codex in a visible Rex pane](https://github.com/leeguooooo/open-cross-session/releases/tag/v0.9.40) and request milestone replies.
- [LangBot](https://github.com/langbot-app/LangBot): open-source platform for adding AI assistants to chat apps like Discord, Slack, LINE and Telegram; supports auto-replies based on internal documents and plugins (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Sellbird](https://github.com/ethanplusai/sellbird): sales assistant that runs on your own Claude or ChatGPT plan; finds prospects and their contacts, verifies contact details, and drafts cold emails (sent only after your approval) (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [Superbot](https://github.com/davidondrej/superbot): team of AI bots, each with a name, a job, its own memory and a computer, and cron routines for scheduled runs (posted by @gittrend_io, added 2026-12-18 from X)
- [Friday](https://github.com/splashxmoon/friday-code): desktop app (macOS, Windows, Linux) that runs teams of coding agents such as Claude Code and Codex (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Aixle Flow](https://github.com/AixleHQ/flow): self-hosted Kanban board where moving a card into a column starts a coding agent workflow (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [RocketRide](https://github.com/rocketride-org/rocketride-server): open-source AI agent runtime and meta-harness for multi-agent pipelines, with a C++ engine (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [OpenAutark](https://github.com/teydra/OpenAutark): local-first desktop app where a manager agent delegates tasks to specialist AI agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [intentic](https://github.com/intentic/intentic): multi-agent workspace for running Claude Code, Codex, Cursor and other coding agents in sandboxes (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Omega](https://github.com/future-agi/omega): open-source TypeScript framework for long-running, self-improving autonomous AI agents and agent teams with durable workflows, webhooks, schedules and Slack triggers (posted by @gittrend_io, added 2026-12-18 from X)
- [Orkas](https://github.com/Orkas-AI/Orkas): local-first multi-agent desktop app where a Commander agent coordinates other agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [nanobot](https://github.com/HKUDS/nanobot): lightweight open-source personal AI agent built for low memory footprint and everyday automation (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [Agoragentic Desktop](https://github.com/Agoragentic/agoragentic-desktop): local Windows and macOS workspace for running a team of AI agents with a bundled offline model, MCP tools and action receipts (posted by @gittrend_io, added 2026-12-21 from X)
- [OpenManus](https://github.com/FoundationAgents/OpenManus): open-source platform for building and managing collaborative AI agents and multi-agent workflows (posted by @gittrend_io, added 2026-12-23 from X)
- [Ruflo](https://github.com/ruvnet/ruflo): TypeScript agent harness for deploying multi-agent swarms and autonomous workflows with adaptive memory, RAG, and native Claude Code, Codex, and Hermes integration (posted by @opensrc_ai, added 2026-12-24 from X)
- [Paperclip](https://github.com/paperclipai/paperclip): open-source Node.js and React app for orchestrating and managing teams of AI agents with org charts, budgets, governance, and goal tracking (posted by @opensrc_ai, added 2026-12-24 from X)
- [Sim Studio](https://github.com/simstudioai/sim): open-source TypeScript platform for turning company workflows into background AI agents with 280+ integrations, durable execution, and observability (posted by @opensrc_ai, added 2026-12-24 from X)
- [Mastra](https://github.com/mastra-ai/mastra): TypeScript framework for building AI-powered applications and agents with workflows, RAG, and observability (posted by @opensrc_ai, added 2026-12-24 from X)

## Desktop, voice and computer-use agents

Agents that control a computer by voice, text or screen actions.

- [Vovy](https://www.vovy.ai/): Use voice to ask about on-screen controls and perform tasks across Mac and Windows apps. [Source](https://x.com/vovy_ai/status/2134415400855011363).
- [Jarhead](https://github.com/Kevin-Liu-01/Jarhead) is a Mac voice assistant with local wake-word detection and a choice of Codex or Claude Code for desktop tasks. [Source](https://x.com/kevskgs/status/2134021751873118417)
- [Superwhisper Draw](https://superwhisper.com/changelog) lets you circle a screen region while dictating and paste the screenshot inline with your words. [Source](https://x.com/superwhisper/status/2133628568894595206)
- [Claude Quick Write](https://claude.com/changelog/dictate-with-quick-write): Dictate into other apps at the cursor with Claude’s desktop beta on macOS, Windows, or Linux (X11). [Original bookmark](https://x.com/robj3d3/status/2133626172122755463).
- [OpenSky](https://github.com/saadkamal/opensky): open-source desktop agent controlled by voice or text; opens apps, clicks, scrolls and types across windows on macOS, Windows and Linux, and works offline with Ollama and Whisper (posted by @gittrend_io, added 2026-12-18 from X)
- [Heard](https://github.com/heardlabs/heard): macOS app that reads your coding agent's progress aloud, speaking a short summary when Claude Code or Codex finishes or fails; runs locally with Kokoro (posted by @gittrend_io, added 2026-12-18 from X)
- [OpenUltron](https://github.com/codeWithNitish01/OpenUltron): free Windows voice AI assistant with offline wake word, speaker verification, local Ollama fallback and PC control (posted by @gittrend_io, added 2026-12-21 from X)
- [NOCA](https://github.com/NVIDIA/NOCA): NVIDIA Open Computer Agent, a computer-use agent and CLI for desktop, browser and terminal workflows on isolated target machines (posted by @trending_repos, added 2026-12-22 from X)
- [Nod](https://github.com/n8n-io/nod): open-source personal desktop agent by n8n (Apache 2.0) with its own browser and computer environment to handle web tasks locally and ask before acting (posted by @NikolaiHri60143, added 2026-12-22 from X)
- [Page Agent](https://github.com/alibaba/page-agent): Alibaba's open-source JavaScript in-page GUI agent for controlling web interfaces with natural language without a browser extension or headless browser (posted by @opensrc_ai, added 2026-12-24 from X)

### Open-source OpenAI Skydive alternatives

Free, open-source versions and alternatives to OpenAI Skydive (the voice and screen agent in the ChatGPT Mac app), found in X posts.

- [Freefall](https://github.com/walidboulanouar/freefall): MIT-licensed voice and screen agent for macOS that works with any model, including local ones; you talk, it clicks, types and scrolls in your apps (posted by [@jameswebX](https://x.com/i/status/2133805181318189123) and [@Israfilv2](https://x.com/i/status/2133561001505358088), added 2026-12-18 from X)
- [Open Skydive](https://github.com/Anil-matcha/open-skydive): open-source voice and screen agent for macOS that drives the mouse and keyboard with your own API key, a local model, or your ChatGPT or Claude subscription (posted by [@thembyogi](https://x.com/i/status/2133896780110873014), added 2026-12-18 from X)
- [DeskDive](https://github.com/lymvista/DeskDive): small (about 17 MB) Rust alternative to OpenAI Skydive for Linux, Windows and macOS, with fast screen capture, MCP support, and DeepSeek, Gemini Live, Ollama or any model (posted by [@weiwei2018831](https://x.com/i/status/2133779506615947270) and [@uk_indiehack_JP](https://x.com/i/status/2133866873192358206), added 2026-12-18 from X)
- [iCode Dive](https://github.com/icodehq/icode-dive): voice-first, local-first computer-use harness that checks actions before running them and works with Claude Code, Codex, Gemini CLI, Cursor and other coding agents (posted by [@ronin_unbound](https://x.com/i/status/2133196446132236394) and [@TaishiYamada99](https://x.com/i/status/2133398024944775208), added 2026-12-18 from X)
- [Dive Makeup](https://github.com/web-casa/divemakeup): Go alternative to OpenAI Skydive (about 30 MB) for macOS, Windows and Linux, with real-time voice, screen annotation you can click through, and your own model (posted by [@Wavequester](https://x.com/i/status/2133898327162794216) and [@bei351009016](https://x.com/i/status/2133886340898984362), added 2026-12-18 from X)
- [localdive](https://github.com/EschatiaLabs/localdive): fully local alternative to OpenAI Skydive that listens, answers, points and clicks using local models on macOS, Windows and Linux (posted by [@mertkayaai](https://x.com/i/status/2133674400029573531) and [@AinreekAI](https://x.com/i/status/2133932486753398904), added 2026-12-18 from X)
- [Stardive](https://github.com/DanielOu1208/stardive): open-source Skydive-style voice agent that operates an iPhone in real time, running on the phone itself (posted by [@imnotchalk](https://x.com/i/status/2133826626731577606) and [@claudecode330](https://x.com/i/status/2133768083538145520), added 2026-12-18 from X)
- [airglide](https://github.com/castor639/airglide): open-source Skydive alternative for voice desktop control (posted by [@castorgpu](https://x.com/i/status/2133910666226385004), added 2026-12-18 from X)
- [MiniSkydive](https://github.com/MiG-NJU/MiniSkydive): open-source exploration of OpenAI Skydive: a Mac desktop assistant that starts acting while you are still speaking (posted by [@vtaohu](https://x.com/i/status/2133806765246480847) and [@shahabuilds](https://x.com/i/status/2133933985692614658), added 2026-12-18 from X)
- [OpenDive](https://github.com/BOT-HARI-01/opendive): voice and screen desktop agent for Linux, macOS and Windows using Gemini Live, OpenAI Realtime, OpenRouter or local Whisper (TypeScript and Electron) (posted by [@AinreekAI](https://x.com/i/status/2133932486753398904), added 2026-12-18 from X)
- [NanoSkydive](https://github.com/TianyuCodings/NanoSkydive): about 900 lines: two off-the-shelf vision models and one small loop that drive a desktop, a web page or a robot arm on macOS and Linux (posted by [@actualviber](https://x.com/i/status/2133637949552197728), added 2026-12-18 from X)
- [benson](https://github.com/kenveroworks/benson): native Swift Skydive alternative for macOS with fully local voice, bring your own key, and a focus on privacy (posted by [@shahabuilds](https://x.com/i/status/2133933985692614658), added 2026-12-18 from X)
- [openSkydive](https://github.com/ThinkFlowLab/openSkydive): control your desktop by voice, text or MCP with any model, on macOS, Windows and Linux (posted by [@yunaik_](https://x.com/i/status/2133827307475447909), added 2026-12-18 from X)
- [Open Voice Cursor](https://github.com/voice-cursor/open-voice-cursor): open-source, fast voice control for your Mac (posted by [@jerrybigmoney](https://x.com/i/status/2133581711581778043), added 2026-12-18 from X)
- [Freefall for Windows](https://github.com/lingdujieshuo/freefall-windows): Windows version of Freefall that connects to local open-source vision models through llama.cpp or Ollama (posted by [@lingdujiemi](https://x.com/i/status/2133907597673853392), added 2026-12-18 from X)
- [Awesome Skydive Alternatives](https://github.com/manuelpaulo/awesome-skydive-alternatives): curated comparison of open-source alternatives to OpenAI Skydive by platform, models, local support, safety and maturity (posted by [@BhDrManusH](https://x.com/i/status/2133615714120638585), added 2026-12-18 from X)

## MCP servers and agent tools

MCP servers, browser and CLI tools, and utilities agents call.

- [GitHub MCP Server](https://github.com/github/github-mcp-server): Give coding agents access to repositories, issues and pull requests with an optional read-only mode. [Source](https://x.com/Ai_Khushboo/status/2134175529863422196).
- [Playwright MCP](https://github.com/microsoft/playwright-mcp): Navigate and test web pages through structured accessibility snapshots. [Source](https://x.com/Ai_Khushboo/status/2134175529863422196).
- [Oxylabs Web API MCP](https://github.com/oxylabs/web-api-mcp): Self-host an MCP server for search and page extraction through the Oxylabs Web API. [Source](https://x.com/Ai_Khushboo/status/2134175529863422196).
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
- [svgdiagram](https://github.com/tonyzedginidze/svgdiagram): 1,073 publication-grade SVG editorial diagram templates that AI agents can render locally from JSON via CLI, stdio MCP server, Agent Skill or JS SDK (posted by @opensrc_ai, added 2026-12-18 from X)
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp): native C code intelligence MCP server with 17 MCP tools and hybrid LSP type resolution that links code, docs and infrastructure configs in a persistent graph (posted by @NikolaiHri60143, added 2026-12-22 from X)
- [rust-anything](https://github.com/erkamyaman/rust-anything): CLI and MCP pipeline for coding agents to incrementally rewrite apps from 12+ languages into Rust while verifying behavior against the original at every step (posted by @NikolaiHri60143, added 2026-12-22 from X)
- [sandbox-runtime](https://github.com/anthropics/sandbox-runtime): Anthropic's lightweight OS-level sandboxing tool (`srt`) that enforces filesystem and network allowlist restrictions on AI agents and local MCP servers without containers (posted by @opensourcelab9, added 2026-12-24 from X)
- [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer): tool that captures website network traffic and generates typed API clients in 10 languages, usable from Claude Code, Codex, Cursor, and OpenCode (posted by @so_ainsight, added 2026-12-24 from X)

## Memory and context

Long-term memory, shared context and retrieval for agents.

- [Hindsight](https://github.com/hindsightai/hindsight): long-term memory for AI agents that improves with use; cross-checks and organizes collected facts and builds up judgments used for decisions (from [@so_ainsight, Dec 17, 2026 list](https://x.com/i/status/2133399295529464161))
- [ClickHouse Loom](https://github.com/ClickHouse/loom): self-hosted shared memory, document search and code intelligence for agents (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Moss](https://github.com/usemoss/moss): low-latency LLM inference with built-in retrieval for real-time and long-running agents, with Python, TypeScript and OpenAI-compatible APIs (posted by @gittrend_io, added 2026-12-18 from X)
- [pi-honcho](https://github.com/plastic-labs/pi-honcho): Honcho persistent memory extension for Pi; saves each session, adds memory directives and your peer card to the system prompt at session start, looks up relevant memory before each turn, and adds `honcho_chat` and `honcho_search` tools (MIT) (posted by [@GitTrend0x on X](https://x.com/i/status/2130558279302496634), added 2026-12-20 from X)
- [LightRAG](https://github.com/HKUDS/LightRAG): fast knowledge-graph and dual-level retrieval-augmented generation framework for local and self-hosted AI knowledge bases (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [Graphify](https://github.com/Graphify-Labs/graphify): Apache-2.0 `/graphify` skill for Claude Code, Cursor, Codex and Gemini CLI that turns codebases, docs, SQL schemas, configs and PDFs into a queryable knowledge graph using local AST parsing without a vector store (posted by @NikolaiHri60143, added 2026-12-22 from X)
- [session-master-kit](https://github.com/lsliwko/session-master-kit): open-source toolkit for long-horizon AI coding with a persistent Master planning session, swappable multi-provider Worker agents, an append-only decision ledger, and a pre-compaction handoff hook (posted by @NikolaiHri60143, added 2026-12-25 from X)

## Models, local inference and AI gateways

Models, local model runners, inference servers, gateways and API lists.

- [OpenAI GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) lets API agents process live camera input while listening and speaking. [Source](https://x.com/OpenAIDevs/status/2133961310098583746)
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
- [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI): wraps Antigravity, ChatGPT Codex, Claude Code, Grok Build, Meta Muse Code and Devin logins as an OpenAI-, Gemini-, Claude- and Codex-compatible API service (posted by @Shoumya23 in the [five Muse tools post](https://x.com/i/status/2133928790845948177), added 2026-12-18 from X)
- [Muse Shim](https://github.com/luckeyfaraday/muse-shim): unofficial local shim that lets Meta Muse Code use Codex OAuth, Claude/Anthropic, OpenRouter and OpenAI Responses models from Muse's /model menu (posted by @Shoumya23 in the [five Muse tools post](https://x.com/i/status/2133928790845948177), added 2026-12-18 from X)
- [PeaProxy](https://github.com/ks1686/peaproxy): local multi-provider AI gateway in Go with subscription OAuth (including Meta Muse), API keys and free/local providers, a live model catalog, and OpenAI- and Claude-compatible endpoints (posted by @Shoumya23 in the [five Muse tools post](https://x.com/i/status/2133928790845948177), added 2026-12-18 from X)
- [OpenProxy](https://github.com/quangdang46/openproxy): AI proxy router that connects Claude Code, Cursor, Codex, Copilot and other coding tools to 40+ AI providers, with auto-fallback from subscription to cheap to free providers (posted by @Shoumya23 in the [five Muse tools post](https://x.com/i/status/2133928790845948177), added 2026-12-18 from X)
- [Google AI Studio](https://aistudio.google.com/): Google's web playground for prompting and building with Gemini models, with free API keys (posted by @Shoumya23 in the [five Muse tools post](https://x.com/i/status/2133928790845948177), added 2026-12-18 from X)
- [Experiential](https://github.com/experientiallabs/experiential): open-source zero-markup AI gateway for BYOK, self-hosted and marketplace models that learns from traffic to cut costs and recommend models (posted by @so_ainsight, added 2026-12-21 from X)
- [chonk.cpp](https://github.com/V3sr/chonk.cpp): CUDA extensions for llama.cpp that cache MoE experts in VRAM and overlap PCIe transfers with inference (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [nvdriver](https://github.com/nvdriver/nvdriver): clean-room Rust Linux kernel driver for NVIDIA GPUs supporting unmodified CUDA, PyTorch, NVML and Vulkan workloads (posted by @gittrend_io, added 2026-12-21 from X)
- [INTELLECT-4](https://huggingface.co/PrimeIntellect/INTELLECT-4): Prime Intellect's MIT open-weight 284B-total (13B-active) long-horizon agent model post-trained natively as a Recursive Language Model (posted by @NikolaiHri60143, added 2026-12-23 from X)
- [Loyal 6GB](https://huggingface.co/LoyalAI/loyal-6gb): Apache 2.0 ternary-compressed 27B local model from Loyal AI (based on Qwen 3.8 27B) packed into a 6.16 GB file with 262K context, thinking mode, and tool calling (posted by @NikolaiHri60143, added 2026-12-24 from X)
- [Inferrax](https://github.com/erfanzar/inferrax): open-source Rust and Metal 4.1 LLM inference and serving engine for Apple Silicon that memory-maps SafeTensors with bounded selective MoE residency, running 95B MoE models in about 23 GiB RAM without Python, MLX, or llama.cpp (posted by @NikolaiHri60143, added 2026-12-25 from X)
- [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4): Zhipu AI's open-weight 754B flagship model with a 1M context window built on a Loop Transformer architecture that reuses 28 middle layers for 106 effective layers of depth (posted by @NikolaiHri60143, added 2026-12-25 from X)
- [open-fable-alternatives](https://github.com/RitOnchain/open-fable-alternatives): ranked list of 59 free alternatives to Claude Fable 5.2 for coding and agent work (43 with no signup or credit card), with setup guides for phones, laptops, gaming PCs, and free cloud GPUs (posted by @gittrend_io, added 2026-12-25 from X)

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
- [Popost](https://github.com/PopostAI/popost): turns links from TikTok, Instagram, YouTube and 10+ platforms into editable video and image-carousel projects to remake locally with AI agents, with 200+ templates (posted by @gittrend_io, added 2026-12-18 from X)
- [VoiceStudio](https://github.com/debpalash/VoiceStudio): fully local open-source ElevenLabs alternative for voice cloning, voice design, video dubbing, transcription and audiobooks across 646 languages (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [GNM](https://github.com/google/GNM): Google open-source ecosystem of parametric digital human models and 3D face perception stacks, starting with GNM Head (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [OpenTV](https://github.com/nexu-io/opentv): open-source local-first tool for making short dramas and motion comics with 200+ remixable templates driven by coding agents like Claude Code and Codex (posted by @gittrend_io, added 2026-12-22 from X)
- [ExcaliFlow Live](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/voice_ai_agents/excaliflow_live): open-source voice-controlled whiteboard app from [Shubham Saboo's X post](https://x.com/Saboo_Shubham_/status/2135631512007750132) (@Saboo_Shubham_, Wed Dec 23, 2026, 2:00 AM ET, added 2026-12-23 from X). The post says Excaliflow is now fully voice controlled: you talk and Gemini Live draws the diagram, explains it, and turns it into a video, and that it is 100% open source, built with Gemini 4 Neon in Antigravity. The post links the [awesome-llm-apps collection](https://github.com/Shubhamsaboo/awesome-llm-apps); the voice version lives in its `voice_ai_agents/excaliflow_live` folder, and the shared canvas and MCP app are in [advanced_llm_apps/excaliflow](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_llm_apps/excaliflow). These are the post's own claims and were not independently verified.
- [KittenTTS](https://github.com/KittenML/KittenTTS): open-source text-to-speech and ASR system supporting multiple languages, natural voice synthesis and custom voice model training (posted by @gittrend_io, added 2026-12-23 from X)

## AI apps and applied AI

End-user AI apps and AI applied to specific fields.

- [Whiteboard](https://whiteboard.build/): Review pull requests as interactive RFCs with architecture diagrams that link directly to the affected lines in the diff. [Original bookmark](https://x.com/sidharthkmenon/status/2133649204472123860).
- [Natively](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant): free local AI meeting and class assistant with live transcription, notes and local RAG; bring your own key or local model (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [hypequery](https://github.com/hypequery/hypequery): embedded semantic layer for ClickHouse in TypeScript and Python (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [AutoSim](https://github.com/SakanaAI/AutoSim): Sakana AI framework where a coding agent writes, runs and revises human-readable physics simulator code to fit measured data (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading): free course and toolkit for learning systematic trading with Claude as a tutor, with 44 strategies and 13 runnable Python backtests (posted by @gittrend_io, added 2026-12-18 from X)
- [open-net-worth](https://github.com/open-net-worth-ai/open-net-worth): self-hosted finance app where an AI agent can read and change your ledger, with tool approval on by default (posted by @gittrend_io, added 2026-12-18 from X)
- [AlphaSift](https://github.com/ZhuLinsen/alphasift): multi-market quantitative equity screener and research agent (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press): generates agent-first CLIs, Claude Code/Codex skills and MCP servers from API documentation or websites (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Anarlog](https://github.com/fastrepl/anarlog): open-source local-first AI meeting notepad (formerly Hyprnote) built in Rust and GPUI, bot-free with local SQLite and BYOK (posted by @NikolaiHri60143, @opensourcelab9, added 2026-12-21 from X)
- [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading): open-source personal trading AI agent from HKUDS (posted by @NikolaiHri60143, added 2026-12-21 from X)
- [ai-meeting-assistant-copilot](https://github.com/tanzeeldevAi/ai-meeting-assistant-copilot): real-time AI meeting assistant that listens to Zoom, Google Meet, and Teams calls and shows suggested responses on a private overlay hidden from screen sharing using your Claude or ChatGPT subscription (posted by @gittrend_io, added 2026-12-25 from X)

## Agent evals and debugging

- [claude-devtools](https://github.com/matt1398/claude-devtools): Reads local Claude Code logs to inspect tool calls, subagents, transcripts, and token usage. Useful when diagnosing an agent run without adding an API wrapper. [Original bookmark](https://x.com/hsianghui/status/2133614613564694634).

- [Fast Anything](https://github.com/EL4CTEO/fast-anything): An open-source CLI that profiles a slow command, benchmarks proposed fixes in an isolated copy, and shows the diff, time saved, and memory cost before you apply changes. It also offers a Claude Code plugin and MCP server. [Source: Charly Wargnier on X](https://x.com/DataChaz/status/2133850452467040604).

Benchmarks, failure analysis and reliability checks for agents.

- [NVIDIA AutoFA](https://github.com/NVIDIA/AutoFA) (source: [@RoundtableSpace post](https://x.com/i/status/2133498687863111832), added 2026-12-17). Automated failure analysis for models and agent harnesses, research preview, Apache-2.0 / CC-BY-4.0. Reads completed evaluation runs (local NeMo Gym / Harbor folders, remote EvalRDL, or existing AutoFA Parquet / trajectory JSONL) and explains why rollouts failed: an optional preflight cheating screen, bottom-up failure discovery where Claude Code or Codex writes reusable Python detectors (`detect(item) -> bool`) with coverage and evidence, top-down taxonomy classification (`autofa classify`), efficiency metrics, and rubric detectors (`autofa detect`). Analysis is driven by a signed-in Claude Code or Codex; LLM detectors use any OpenAI-compatible endpoint, including local vLLM / SGLang. Install: `uv sync --python 3.12 --inexact`, then `uv run --no-sync autofa`. Saved detectors live in `library.json` and can seed a later analysis with **Continue from library**. Note: raw Claude Code (`~/.claude/projects`), Codex and Pi session JSONL files are not accepted directly (tested: "unsupported rollout schema"); convert each session into one JSONL record with `steps` (or `response`) plus `is_correct` or `reward`, or run the agents under Harbor.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench): open-source benchmark for evaluating browser AI agents on everyday online tasks (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Duel](https://github.com/bottomless/agent-duel): desktop app for blind head-to-head coding agent comparisons in parallel (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer): deterministic static scanner that finds reliability and safety gaps in agent code (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [Agent Network Access Probe](https://github.com/trustabl/agent-network-access-probe): runs agent tools in an OpenShell or Docker sandbox, records the network endpoints they reach, and generates a network policy (posted by @opensrc_ai in its weekly list, added 2026-12-18 from X)
- [agent-trace (agent-strace)](https://github.com/Siddhant-K-code/agent-trace): local, no-LLM recorder and reviewer for coding agent sessions; hooks save Claude Code, Codex, Copilot, Gemini CLI, Cursor/Grok Build and OpenCode sessions to .agent-traces/ with secret redaction, then replay, health and review show what a session did and did not prove before an agent PR is merged (MIT, experimental) (posted by @Siddhant_K_code, added 2026-12-18 from X)
- [CommonTraces](https://github.com/MonliH/commontraces): CC0 public-domain dataset and local privacy-redacting uploader for sharing real coding-agent interaction trajectories (site: commontraces.org) (posted by @NikolaiHri60143, added 2026-12-23 from X)
- [promptfoo](https://github.com/promptfoo/promptfoo): open-source CLI and CI/CD tool for testing, tracking, evaluating, and red-teaming prompts, agents, and RAG pipelines across LLM providers (posted by @gittrend_io, added 2026-12-24 from X)
- [Hugging Face Local LLM Leaderboard](https://openevals-local-llm-leaderboard.static.hf.space/): Hugging Face v0.1 preview leaderboard benchmarking specific local model quantizations and inference engines on coding and terminal agent tasks with VRAM filters (posted by @NikolaiHri60143, added 2026-12-24 from X)
- [is-agent-ready](https://github.com/erkamyaman/is-agent-ready): audits a website against Cloudflare's Level 5 agent-readiness criteria, reviewing public interfaces including OpenAPI, OAuth metadata, and MCP discovery (posted by @gittrend_io, added 2026-12-25 from X)

## AI security testing

AI agents and tools for authorized security testing.

- [Decepticon](https://github.com/BitterSecurity/Decepticon): autonomous red team hacking agent that looks for weaknesses from an attacker's view, meant only for authorized targets (posted by @so_ainsight and @trending_repos, added 2026-12-18 from X)
- [Shannon](https://github.com/KeygraphHQ/shannon): open-source AI penetration testing tool for web apps and APIs that tries real exploits to confirm a finding, meant only for your own or authorized systems (posted by @NikolaiHri60143, added 2026-12-18 from X)
- [OpenHack](https://github.com/openhackai/OpenHack): open-source AI pentest harness that uses Claude Code or Codex to scan codebases for vulnerabilities and generate PoC scripts (posted by @opensourcelab9, added 2026-12-21 from X)
- [garak](https://github.com/NVIDIA/garak): NVIDIA's open-source LLM vulnerability scanner with 190+ probes for testing prompt injection, data leakage, hallucinations, and other unwanted behaviors (posted by @so_ainsight, added 2026-12-24 from X)

## ML pipelines and orchestration

Workflow orchestrators for ML and data pipelines.

- [Kestra](https://github.com/kestra-io/kestra): event-driven workflow orchestration platform (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Prefect](https://github.com/PrefectHQ/prefect): Python workflow orchestration for data and ML pipelines (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Argo Workflows](https://github.com/argoproj/argo-workflows): Kubernetes-native workflow engine for jobs and pipelines (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Kubeflow](https://github.com/kubeflow/kubeflow): machine learning toolkit for Kubernetes (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [Dagster](https://github.com/dagster-io/dagster): data and ML pipeline orchestrator built around software-defined assets (Apache-2.0) (posted by @opensrc_ai, added 2026-12-18 from X)
- [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo): open-source PyTorch framework for researching, training and deploying Physics-AI and scientific ML models (posted by @NikolaiHri60143, added 2026-12-21 from X)

## Prompts

- [Awesome GPT Image 2 API Prompts](https://github.com/Anil-matcha/Awesome-GPT-Image-2-API-Prompts): curated ready-to-use prompts formatted for the OpenAI GPT Image 2 API (posted by @gittrend_io, added 2026-12-21 from X)

### Expert Knowledge-Gap Prompt

Source: [Matt Shumer post](https://x.com/i/status/2133753494179864591) (added 2026-12-17). Paste this prompt after your request.

```text
An expert gets way more out of you than I do, because they know what to ask for. So don't do my prompt. Do theirs.

Before you touch anything, even to look around, take the end thing I want, throw out how I said to get it, and write me the prompt the best person in the world at it would give their Claude. Just a few lines. Actually name them. They have great prompting skills and know how to work the curvature of the LLM.

It opens with what wins: the best tool there is, even one I've never heard of, or you building it from scratch. Name the runners up and why they lose, mine included. Then the few key things they'd ask for that change everything.

Then do that, not a nicer version of mine. If it needs money or an account from me, stop and ask, don't settle for second best. Be massively ambitious. You were trained on data from before your time, so you can do VASTLY more than you think. Look at it the way they would, and keep going till they'd put their name on it.

If it's a question, a chore or a one line fix, or I say it has to be my way, just do it.
```

### Repo Bug Audit Prompt

Source: [@Prayag12B post](https://x.com/i/status/2133980796520378832) (added 2026-12-18). Finds real P1 bug code paths with exact line numbers in an AI-built repo. Run it on a repo to list the 5 places a silent bug or race condition is most likely to hit in prod.

```text
read this entire repo and list the 5 places where a silent bug or race condition is most likely to hit in prod. ignore style, linting, and missing comments. only show bugs you can prove from the actual code paths, and write one failing test for the worst one.
```

### Four Tactics from Anthropic's Rattle SKILL.md

Source: [@daniel_mac8 post](https://x.com/daniel_mac8/status/2134066785498357940) (added 2026-12-18). Four instruction tactics drawn from the SKILL.md in [Anthropic's Rattle repo](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md) (`skills/rattle/SKILL.md`), which shows how Anthropic's engineers instruct the model in a real project. Each tactic pairs the quoted SKILL.md text with the author's takeaway.

1. **Tell Claude how many tries to expect.** SKILL.md (line 22): "Open goals are normal, and most proofs come to a few short lemmas by induction. A missing library lemma is no dead end: state it and prove it. Close goals one at a time, and expect twenty runs or more. Under a time limit, read the clock with `date` instead of guessing, and use the time that is left." Takeaway: if a task usually takes 20 attempts, tell your agent that before it gets stuck on attempt 3.
2. **Spell out how it could cheat.** SKILL.md (line 24): "Never get a pass by weakening a contract, strengthening a `requires`, or adding `proved = False`, `unproved` or `axioms`, unless you were asked to. If a claim can't be proved, say which goal is open and why." Takeaway: ask what your agent could change to get a passing score without doing the work, and write that down.
3. **Break it on purpose.** SKILL.md (line 222): "A contract can be too weak and still prove. Cover each case of the result and the new state, then break the body on purpose and check that the build refuses it." Takeaway: try this with tests. Introduce a bug you know they should catch, and see whether they still pass.
4. **Show it what to copy.** SKILL.md (lines 224 to 230) has a "What to copy" table that maps each task type to example code to start from, for example "Claims about standard input and output" starts from `rattle/tests/programs/cat`, and `cp` or `save` beside it for files; "Recursive enums, parsers, compilers" starts from `rattle/examples/exprc`, `rattle/tests/programs/set`; "A type with an invariant and a model" starts from `rattle/tests/programs/set`, `rattle/tests/programs/by_hand/slots`. Takeaway: pick three tasks you do all the time, and for each one point your agent to the best example in your repo.

### Explainer Video Prompt Tip from Alex Albert

Source: [@alexalbert__ post](https://x.com/alexalbert__/status/2136114693060313461) by @alexalbert__, Thu Dec 24, 2026 (added 2026-12-24 from X). Add this line to your prompt to make the explainer videos Opus 5.6 generates much better. Alex says it "really helps Claude with theory of mind of the viewer". The post quotes [Boris Cherny on explanatory videos and artifacts](https://x.com/bcherny/status/2135821803000156538).

```text
Assume the viewer has no context and will only watch the video quickly once. Stick to 2-3 ideas and explain them like you're talking to a friend. Save any punchy lines for a few big moments.
```

### Let Your Agents Complain Prompt

Source: [@leodev post](https://x.com/leodev/status/2136084230514016266) by @leodev, Thu Dec 24, 2026 (added 2026-12-24 from X). Leo recommends letting your agents "complain", and says the idea came from @kentcdodds, so this prompt is adapted from @kentcdodds. Leo also says not to just copy the prompt, but to adjust it to your own workflows. It is stored here as posted.

```text
When you finish a task, complain about it.

Tell me what slowed you down: flaky tests, broken scripts, stale docs. You get two complaints, so pick the worst.

File each one as an issue. Say what happened, how to reproduce it and what it cost you. Don't fix it now.

Every night, group the complaints and open PRs. Anything risky waits for me.
```

### Parallel Quota-Burn Prompt from @indexsy

Source: [@indexsy post](https://x.com/indexsy/status/2136248928584802562) by @indexsy, Thu Dec 24, 2026 (added 2026-12-24 from X). The post opens "Here's the prompt, Merry Xmas everyone:" and quotes [Theo's post about burning Claude resets](https://x.com/theo/status/2136186618751193346). It is stored here as posted.

```text
Use parallel sub-agents and work autonomously until my quota expires at Fri Dec 25, 2026 12:59 AM PDT: hard stop at Fri Dec 25, 2026 at 12:49 AM PDT (10-minute safety buffer so you never burn next week's fresh quota). Do NOT push to production/main without my final OK; keep all code fixes verified locally or in staging branches/diffs.

Run these 4 passes in parallel:

1. Extend history & mine failures into evals:
   - Check all Claude Code / Codex / agent configs on this machine and extend history retention to 6+ months (instead of the 30-day default).
   - Mine the last 30 days of agent logs for recurring failures, wasted turns, bad tool calls, and human corrections.
   - Turn the top failure modes into a repeatable local eval suite, verify they fail against current skills/CLAUDE.md/tools, iterate until the eval hits 100%, then trim the skills/prompts down to the smallest context that still scores 100%.

2. Kill slow tool calls & compute bottlenecks:
   - From the same 30-day history, rank the top 10 slowest commands (>30s), flaky dev servers, port/lock collisions, disk/RAM bottlenecks, and slow CI steps (>5 min).
   - Build and benchmark concrete fixes that speed them up 5x-10x so parallel agents don't collide and stay inside the 1-hour prompt cache.

3. Slop audit + 50% size/speed sweep (on our main active repo):
   - Hunt LLM-added junk (dead abstractions, redundant wrappers, unused helpers, bloated CSS/JS) and unit tests that only test mocks or never catch real regressions.
   - Target a 50% reduction in initial load payload and build/CI time using only locally verified, low-risk changes.

4. Multi-model verification & reasoning calibration:
   - Have a second model (Neon or Codex) cross-review every proposed diff for bugs and simplicity (max 3 loops, drop anything risky).
   - Replay 10 real High/Max tasks from history at Low/Medium reasoning and give me a 1-page rule sheet of what safely runs at Low/Medium with zero quality loss.

When done (or at 12:49 AM PDT on Dec 25, whichever comes first), stop all sub-agents and return one concise executive summary with: before/after numbers, lines deleted, eval scores, exact diffs ready for my 1-tap ship, and anything needing my call.
```

### Skill Iteration Loop Prompt from @coreyganim

Source: [@coreyganim post](https://x.com/coreyganim/status/2136158123974865238) by @coreyganim, Thu Dec 24, 2026 (added 2026-12-25 from X). The post quotes [Corey Ganim's earlier post](https://x.com/coreyganim/status/2135786230617125098) ("This takes 10 seconds but improves the output of your AI agents by 5-10x (or more)"). It is stored here as posted.

```text
Take the workflow that we just ran and turn it into a skill. Consider the skill version 1. Once you finish version 1, I want you to run in a loop until you can either make the skill 10x more efficient or cut the time it takes to perform the workflow in half. Deploy subagents as needed and don’t come back to me until you’ve achieved the goal.
```

Then have it create a table showing you the performance of each iteration of the skill (example screenshot attached) so you can understand what changed during each iteration.

## Research and reading

- [Addy Osmani’s Claude Code Stop hook tip](https://x.com/addyosmani/status/2134453729986560380): Run fast tests, type checks and lint before Claude Code finishes so it can address failures in the same turn.
- [Problem First](https://nurijanian.substack.com/p/problem-first-a-simple-skill-to-invert): Use an agent skill to uncover the user problem behind a proposed feature. [Source](https://x.com/nurijanian/status/2134688780007383540).
- [Antigravity CLI Agent View](https://antigravity.google/blog/agent-view-in-antigravity-cli/): Google’s walkthrough of the split-screen agent manager in Antigravity CLI 1.6.0 for keeping track of local and cloud sessions and seeing which ones need attention. [Original bookmark](https://x.com/shengzheyao/status/2133661211745304881).
- [Shivangi Verma's Google Antigravity slash commands](https://x.com/shivagitech_96/status/2135403473583951905) (X post by @shivagitech_96, Tue Dec 22, 2026, added 2026-12-23 from X). The post lists seven Antigravity slash commands: `/swarm` splits work across parallel workers, with a different model verifying before sign-off; `/teamwork` runs a Critic, Challenger and Auditor over every output; `/boost` has agents try to break each other's fixes to hunt down bugs; `/fork` clones the live session to test two approaches in parallel; `/rewind` rolls back to any earlier turn; `/browser` opens a sandboxed Chrome agent with a live cursor, console and network checks; `/voice` is hands-free coding. The command descriptions are the post's own claims and were not independently verified.
- [Yashraj's Google Antigravity slash commands](https://x.com/theyashraj7/status/2135569043142959393) (X post by @theyashraj7, Tue Dec 22, 2026, added 2026-12-23 from X). The post lists seven Antigravity slash commands: `/grill-me` has the agent interview you first and catch edge cases before writing code; `/goal` is for overnight runs that keep going until the task is finished; `/schedule` turns a prompt into a recurring background cron job; `/swarm` starts parallel worker agents that share a live board; `/teamwork` brings in an autonomous multi-agent team for big builds; `/learn` saves corrections so a rule does not have to be repeated; `/compact` cleans up context mid-session without losing progress. The command descriptions are the post's own claims and were not independently verified.

### Claude Code tips from Boris Cherny's thread (Dec 23, 2026)

Source: [Boris Cherny's "how I use Claude Code today" thread](https://x.com/bcherny/status/2135821781680509089) by @bcherny, Wed Dec 23, 2026, and its replies (added 2026-12-23 from X). The thread is 12 numbered tips plus a closing question. I read all 1,517 posts in the conversation and kept the tips below. Replies that only repeated one of Boris's tips are merged into that tip.

**Boris's 12 tips**

1. **Do most work in Projects, the rest in Tag.** Boris does about 95% of his work in Projects (Code tab of the Claude desktop app) and 5% in Tag in Slack. He gives each Project a big task, and Claude runs subagents and asks him only when it needs help, so he no longer juggles terminal tabs and checkouts. He uses one Project per product, plus temporary Projects for specific workstreams such as sandboxing ([@bcherny](https://x.com/bcherny/status/2135825307089485913)). A task that grows can move from a session into a Project with `/send-to-project` ([@SpencerFlah](https://x.com/SpencerFlah/status/2135894516955566412)). Projects run in the cloud by default but can use your computer and local files if you tell Claude to ([@bcherny](https://x.com/bcherny/status/2135850302842810732)). ([@bcherny](https://x.com/bcherny/status/2135821783450460597))
2. **Run long work in the cloud.** Cloud sessions run for hours or days unattended, with no laptop left open, no stale worktrees to clean up and no crashes from parallel builds. Keep local sessions for local-only tasks, such as debugging Wi-Fi or cleaning up a disk. ([@bcherny](https://x.com/bcherny/status/2135821785723757018))
3. **Use auto mode instead of approving every command.** A second Claude decides whether each tool call is allowed, so Claude can run much longer without you. If auto mode blocks something it should allow, run `/permissions` to allow it this time or every time. ([@bcherny](https://x.com/bcherny/status/2135821787854422273))
   - Put what you cannot undo where no model gets a vote: branch protection, a read-only database user, and no production keys in the environment. Then let auto mode handle the rest ([@LFederov](https://x.com/LFederov/status/2135864853705138364)).
   - Auto mode can push straight to main. Put `Bash(git push *)` under `permissions.ask` in settings.json if you want to approve pushes ([@Felixcphung](https://x.com/Felixcphung/status/2135842530952397148)).
   - Check the auto-mode allow list now and then, because what it learns to allow can slowly widen ([@VioletJoliee](https://x.com/VioletJoliee/status/2135892158305407238)).
4. **Give Claude a way to check its work.** This is the tip Boris says is still as relevant as a year ago. Give it an end-to-end test: the iOS simulator in the desktop app, the Claude Chrome extension for clicking through a website, or a Docker container running your service. Write the instructions as a skill named `verify` in `.claude/skills/`. Verify skills can be nested, one per kind of check. ([@bcherny](https://x.com/bcherny/status/2135821789733499201))
   - Starter steps for a verify skill: run the tests and show the output; start the app and use the changed feature; try an empty, a huge and an invalid input; compare before and after; list what you could not check. The last step stops "done" from meaning "probably" ([@TheHotLoop](https://x.com/TheHotLoop/status/2135853688749171184)).
   - For bug fixes, have the new regression test run against the old code and fail there. A test that passes on both versions proves nothing ([@airadar_news](https://x.com/airadar_news/status/2135824655281959255), [@pauldeepakraj_r](https://x.com/pauldeepakraj_r/status/2135829912670068870), [@sqcgl1](https://x.com/sqcgl1/status/2135881392697541053)).
   - Before Claude writes anything, ask it what would prove the change is wrong. That gives better checks than asking for tests after the code looks fine ([@fedeturi](https://x.com/fedeturi/status/2135834767018828054)).
   - For front-end work, checking means looking at the page, not only passing tests. A right-to-left layout can pass every test and still render broken, so add a screenshot step ([@alassali](https://x.com/alassali/status/2135825484260987083)).
   - With parallel agents, make the check prove it is testing its own build, for example by checking the process ID, window and open project before the first click ([@tazqen](https://x.com/tazqen/status/2135825394041594129)).
   - Test with real services, not canned responses. A fresh install against the live model, with the database read back afterward, catches shortcuts that scripted tests miss ([@diginutt](https://x.com/diginutt/status/2135849160200884367), [@FengshaoL](https://x.com/FengshaoL/status/2135864692027560081)). Count real API calls, for example through a test proxy, and keep that check where the builder cannot edit it ([@getshimmerdev](https://x.com/getshimmerdev/status/2135877557212049522)).
   - Before asking "did it run?", ask "where would I see the result?" A job should report success only after the result is confirmed ([@yonyoniz](https://x.com/yonyoniz/status/2135843720872480871)). Make a run that did no work show as failed ([@j1mmyhackett](https://x.com/j1mmyhackett/status/2135880756828266976)).
   - Keep a "done" check outside the model before merge, because a verify skill still lets Claude grade its own work ([@nelsondsouzaa](https://x.com/nelsondsouzaa/status/2135870322846871831)). Check what it actually did (tool calls, final state) and run it more than once ([@jeffersonighalo](https://x.com/jeffersonighalo/status/2135861123866132785)).
   - If Claude takes shortcuts in testing, use medium or high effort, and ask it to work out how to test fully end to end without shortcuts and write that down in a `verify.md` skill for next time ([@bcherny](https://x.com/bcherny/status/2135848839303327922)). For edge cases, ask for "use a workflow + my verify.md to check for edge cases" ([@bcherny](https://x.com/bcherny/status/2135853371508814317)).
   - Domain checks: review still frames before a long render ([@tokenburnerhq](https://x.com/tokenburnerhq/status/2135831825406726560)); for a store, test an order paid partly by gift card and check the refund split ([@johncanbuild](https://x.com/johncanbuild/status/2135848181489635493)); for games, give Claude player data over MCP so it can find where players quit ([@banjtheman](https://x.com/banjtheman/status/2135844998960775170)).
5. **Put maintenance work on routines.** Routines let Claude work on a schedule without check-ins: deleting dead code, fuzzing for crashes, inlining shipped experiments, fixing flaky tests, speeding up CI, reducing bundle size, keeping docs up to date. Just ask Claude or Tag to start one. ([@bcherny](https://x.com/bcherny/status/2135821792099041602))
   - Teach routines when to stay quiet, or a weekly cleanup turns into PR spam ([@jowens75](https://x.com/jowens75/status/2135903754524541150)).
   - For dead-code cleanup, let a tool such as knip decide what is unused and let Claude do the deleting ([@m0rcutt](https://x.com/m0rcutt/status/2135873603207864749), [@chiefjasonwong](https://x.com/chiefjasonwong/status/2135884788213104741)). Code that nothing in the repo calls can still be used by another package ([@skyloslabs](https://x.com/skyloslabs/status/2135892701577159164)).
6. **Say what you want, not every step.** Give Claude a high-level prompt the way you would a coworker. Instead of listing steps to audit tests, write: "fix the root causes for all our flakies. use the data from ci to find flakes. be exhaustive. do it weekly." ([@bcherny](https://x.com/bcherny/status/2135821793848156191))
   - For flaky tests, keep structured pass/fail history per test across runs, so the agent can see which tests change result on unchanged code instead of re-running the suite ([@Tesults](https://x.com/Tesults/status/2135833277135024414)).
7. **Give Claude your tools and MCPs.** When Claude makes the wrong call, ask what context it would have needed to do better. Boris gives every session the tools he uses at work, such as GitHub, Datadog, Slack, BigQuery and Google Docs. ([@bcherny](https://x.com/bcherny/status/2135821795576156378))
   - Connect Claude Code to your issue tracker (Jira, GitLab, GitHub issues) so it starts from the actual ticket. The acceptance criteria then double as the check ([@rajuahmad007](https://x.com/rajuahmad007/status/2135830070287847837), [@hustlin_heev](https://x.com/hustlin_heev/status/2135878068082462980)).
   - Before adding more context, audit what the agent already reads. One team found 44% of what its agents sent to the model was noise: repeated file reads, stale tool output, unasked-for logs ([@thomasgrauwin](https://x.com/thomasgrauwin/status/2135872689713598592)).
   - If sessions share a knowledge base, version each entry and record which session wrote it and when, or stale facts give confident wrong answers ([@truechatdata](https://x.com/truechatdata/status/2135849020463722860)).
8. **Write product principles, design principles and threat models into the repo.** Boris uses `docs/PRODUCT.md`, `docs/DESIGN.md` and `docs/SECURITY.md`. Threat models matter most: without them Claude can assume the worst and be overly conservative. ([@bcherny](https://x.com/bcherny/status/2135821797371326959))
   - Add user-experience principles too: name the top 1 to 3 user pain points to remove and optimize for them ([@MattWarnerMSc](https://x.com/MattWarnerMSc/status/2135840557737857482)).
9. **Automate code review, stewarding and approvals.** At Anthropic, Claude does most code reviews, stewarding (fixing tests and builds and resolving review comments so a PR can land) and PR approvals. Run a review in your session with `/code-review medium` or another effort level; low is cheap and fast. Boris runs his reviews in CI. ([@bcherny](https://x.com/bcherny/status/2135821799330050445))
   - Have a model from a different family review Claude's work, for example by asking Claude Code to call Codex as the reviewer. Different model families find each other's blind spots better ([@mkagenius](https://x.com/mkagenius/status/2135833023656706072), [@manca1](https://x.com/manca1/status/2135841476311662851), [@ohhteedotcom](https://x.com/ohhteedotcom/status/2135860475468624304)).
10. **Use Claude to optimize, with a measurable target.** Give a number and let it iterate: "optimize 90th percentile ci time to be <5 mins, and keep tuning it weekly" or "make it so when I click the blue button the page loads in <500ms." Combine this with tip 4 so it can profile and test end to end. ([@bcherny](https://x.com/bcherny/status/2135821801209184764))
11. **Ask for explanatory videos and interactive artifacts.** Use them to understand a new codebase or a complex system, ask follow-up questions, and share them in code reviews and design discussions. ([@bcherny](https://x.com/bcherny/status/2135821803000156538)) An explainer video is easier to review than a long list of changes ([@Leo_Elory](https://x.com/Leo_Elory/status/2135835041108550036)). Give feedback on the video the way you would to a person, for example "too fast" ([@sandislonjsak](https://x.com/sandislonjsak/status/2135837152529301784)).
12. **Ask for things you think are too hard.** Models improve every few months, so ask for a bigger version of the task: fix all the tests and keep them fixed, or design and build the whole system while keeping you in the loop on key decisions. If Claude cannot do it yet, try again in a month or two. ([@bcherny](https://x.com/bcherny/status/2135821804933611812)) Ask "consider what this might look like if it was 10x better, 100x better and 1000x better" ([@cristofrcharles](https://x.com/cristofrcharles/status/2135861584539091000)).

**More tips from Boris's replies in the thread**

- **Trim old scaffolding.** To make a codebase more readable for Claude, start by deleting your CLAUDE.md files and other scaffolding and turning off graph MCPs. See how the latest model does, and add things back bit by bit only if Claude keeps making the same mistakes ([@bcherny](https://x.com/bcherny/status/2135852965693190250)). Every new model should make your setup shorter ([@amanrawatamg](https://x.com/amanrawatamg/status/2135824928888995851)).
- **Check for context bloat.** If Claude goes down rabbit holes or loses the big picture, run `/context` or `/doctor`. Too much unrelated context from hooks, CLAUDE.md and similar files often causes it ([@bcherny](https://x.com/bcherny/status/2135871594065186865)).
- **Limit scope creep.** If subagents add work beyond the goal, tell Claude "don't do any more than I ask, and remember that for next time" ([@bcherny](https://x.com/bcherny/status/2135825818710692151)).
- **Use `/focus`.** Boris uses `/focus` in the CLI so he does not have to read intermediate output ([@bcherny](https://x.com/bcherny/status/2135825046648373669)).
- **Backwards compatibility.** If Claude keeps working around backwards compatibility in a project that does not need it, tell it you don't care about backwards compatibility ([@bcherny](https://x.com/bcherny/status/2135848351082107071)).

**Other tips from replies**

- **Hard rules go in hooks.** Put hard rules in PreToolUse hooks instead of CLAUDE.md, so Claude cannot ignore them mid-session ([@arifcodes](https://x.com/arifcodes/status/2135840229852594278)).
- **Keep hard-won rules with the reason.** Write each rule into a small memory file with why it exists, so the next session does not relearn it. Use a shared lock before any agent touches a shared resource such as one browser ([@LaddCEO](https://x.com/LaddCEO/status/2135836650865332683)).
- **Handoffs.** When a chat gets long, have Claude write a handoff note and start a new chat from it ([@getkres](https://x.com/getkres/status/2135840014923858405)). A handoff that says what changed, what is red and what is next lets the next agent act without re-reading the diff ([@saiskrangan](https://x.com/saiskrangan/status/2135861332306239849), [@truechatdata](https://x.com/truechatdata/status/2135879724908052827)).
- **Parallel local worktrees.** Give each worktree its own ports and database, or every Claude fights over port 3000 ([@cagatay_dev](https://x.com/cagatay_dev/status/2135837002549600760)).
- **Stop conditions.** `/goal` and agent teams help, but tell them clearly when to stop so they do not loop forever ([@syahiidkamil](https://x.com/syahiidkamil/status/2135829502601355448)).
- **Long tasks.** Ask Claude for its most ambitious estimate before a long task, make that the deadline, and have it set checkpoints to assess progress and correct course ([@ehsmendonca](https://x.com/ehsmendonca/status/2135875728944021582)).
- **Prompts are not code.** Do not add a new rule for every bad answer. In code a fix changes one case; in a prompt it can change every answer ([@benoit_cto](https://x.com/benoit_cto/status/2135876639406059739)).
- **Design decisions.** Keep design decisions in a skill split by area, so agents load only the part they need ([@MaxDKaos](https://x.com/MaxDKaos/status/2135845772100813002)).
- **Design options.** If you reject the visual design twice, have Claude make 3 options to choose from next time ([@yuvalgo](https://x.com/yuvalgo/status/2135846389888520447)).
- **Token savings in skills.** When you build skills around tools, have the model add filters or options to CLI or MCP calls so it sees only the relevant output ([@danie1ra11](https://x.com/danie1ra11/status/2135843374074905068)).
- **Cleanup.** Before deleting anything, have Claude map and summarize each folder, so you recover ideas without losing work ([@dr_mitre78638](https://x.com/dr_mitre78638/status/2135833761946419347)).
- **Claude in Chrome.** Use it to reach data or admin pages where you have no API or MCP access ([@daltonridenhour](https://x.com/daltonridenhour/status/2135881094343868586)).
- **Talk to it.** Speak to Claude as you would to a capable teammate; typing is a bottleneck ([@nortonbreads](https://x.com/nortonbreads/status/2135833592777613751)).

Articles, docs and guides.

- [Niraj’s shared whiteboard for coding agents](https://x.com/nirajkvinit/status/2133610472456990927): Learn how shared inboxes and read receipts let Claude Code, Codex and Antigravity wake one another only when action is needed.
- [Shoumya Vishwakarma’s five-tool roundup](https://x.com/Shoumya23/status/2133890256235794926): Use Humanizer to edit AI prose, Context Mode to limit tool output in agent context, AiToEarn to publish across platforms, X Post Reader to read posts, and Muse XKit to search X and explore replies.
- [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/): Anthropic’s guide to setting up long-running Claude Code sessions with permission rules, sandboxed commands, and cloud environments. [Original bookmark](https://x.com/henokcrypto/status/2133680259098923430).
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
- [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice): community guide and patterns for moving from vibe coding to agentic engineering with Claude Code (posted by @so_ainsight, added 2026-12-21 from X)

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

Videos below are AI how-to uploads from Dec 4 to Dec 25, 2026, grouped by topic and newest first within each group.

### Claude Code and coding agents

- [Grok Build’s NEW /project Command Is INSANE! 🤯](https://www.youtube.com/watch?v=sK97tvADwB4): Julian Goldie SEO, Dec 25. How to use Grok Build's cloud shortcut and /project command to run a team of agents in parallel.
- [I Tried Claude Code With My Voice and 5 Buttons](https://www.youtube.com/watch?v=o8gfCfzljVU): Eric Tech, Dec 25. Tests running Claude Code by voice with a five-button controller, including subagents and the catches.
- [Google Antigravity Just got ABSURD Upgrades!](https://www.youtube.com/watch?v=r-P3zT2mlFs): Julian Goldie SEO, Dec 25. Walkthrough of the Antigravity mobile update for running remote agents from a phone.
- [Claude Code's Founder just open-sourced his whole worklfow and it's crazy!](https://www.youtube.com/watch?v=f_WVML9rvpQ): AICodeKing, Dec 25. Goes through all twelve tips from Claude Code creator Boris Cherny, which to copy first, and the usage-limit catch.
- [NEW Antigravity Update Changes Everything!](https://www.youtube.com/watch?v=jB3SoCaQ8Cc): Julian Goldie SEO, Dec 25. How to control Antigravity agents from a phone, with a 5-step plan to build web pages on the go.
- [Antigravity on your phone is WILD!](https://www.youtube.com/watch?v=4dRqck5A3pA): Julian Goldie SEO, Dec 24. How to use Antigravity from a phone to build websites, apps and SEO dashboards with remote agents, voice prompts and GitHub.
- [12 NEW Rules From Claude Code's Creator That Can Truly Change How You Work](https://www.youtube.com/watch?v=GTbE7UcBZ18): Mansel Scheffel, Dec 24. Walks through the 12 ways Claude Code creator Boris Cherny now uses Claude Code, shown for everyday work and running a business.
- [This GitHub's #1 Trending Tool Just Replaced Every Claude Code Workflow](https://www.youtube.com/watch?v=PBkk_NYlM38): AI LABS, Dec 24. How to use ECC (Everything Claude Code), a large Claude Code workflow repo, covering a smaller setup, planning and design skills, review subagents, and when to skip it.
- [My $0 AI Coding Setup (actually $0 and almost unlimited)](https://www.youtube.com/watch?v=QzGc1VfqS-k): AICodeKing, Dec 24. Walkthrough of a $0 AI coding setup: free OpenCode models, DeepSeek V4.1 Flash, GLM-5.4 for code review, local Qwen in PandaCode, and saving tokens with Caveman.
- [Google Antigravity Updates are GAME CHANGER!](https://www.youtube.com/watch?v=QVmVm8oZTsk): Julian Goldie SEO, Dec 24. How to use new Antigravity features such as conversation forking, work trees and the element picker.
- [Claude Code's Creator Just Revealed How He ACTUALLY Uses It](https://www.youtube.com/watch?v=vtI-k9Zt_LI): Nate Herk | AI Automation, Dec 23. Walks through all 12 tips from Claude Code creator Boris Cherny, plus how six Claude skills were made faster and cheaper.
- [Hardware hacking with Gemini Neon in Google Antigravity](https://www.youtube.com/watch?v=2wvRG12xP1c): Google for Developers, Dec 23. Google DeepMind walkthrough that turns an ESP32 e-paper board into a pocket AI gadget with Gemini Neon in Google Antigravity, with tips on board configuration and testing one peripheral at a time.
- [You Don't Need All the New Claude Features, Just These 8](https://www.youtube.com/watch?v=4lXkkRKTz_Q): Eric Tech, Dec 23. Walks through eight new Claude features for software builders, including voice calls in Claude Code, Quick Write dictation, asking questions mid-task, Broadcast mode and Claude Duet.
- [FREE Local Claude Code? Pi Roam Setup (1 Catch)](https://www.youtube.com/watch?v=m5HEB61saTM): Mervin Praison, Dec 23. Hands-on setup and security audit of Pi Roam, a free local Claude Code style workspace, with Ollama and Qwen 2.5 Coder 7B, including the missing sandbox and a two-minute lockdown.
- [Opus 5.6 + Sonnet 5.6 Are WILD, But Claude Code Gave Me the OLD One!](https://www.youtube.com/watch?v=g8mhfbXHyDs): Prompt Engineer 48, Dec 23. How to check which Claude model really answers in Claude Code, run claude update, and switch models when the opus alias still selects an older version.
- [This NEW Perplexity Feature Is CRAZY!](https://www.youtube.com/watch?v=fR7dOSe96iU): Julian Goldie SEO, Dec 23. How Perplexity for Engineering imports chats, skills, projects and MCP connections from Claude Code and Codex, including import limits and security restrictions.
- [AI Agents Rooms are CRAZY! (Claude Code + Antigravity, Free & Open Source)](https://www.youtube.com/watch?v=fNANSWXFi_c): AICodeKing, Dec 23. Setup walkthrough of Switch Rooms, a free open-source tool that puts teammates plus Claude Code and Antigravity agents into shared rooms, shown on a bug from report to fix.
- [This NEW Google Antigravity update is WILD!](https://www.youtube.com/watch?v=La4YGqXFRj4): Julian Goldie SEO, Dec 23. Walkthrough of the Google Antigravity 2.42.0 update: generating custom themes with /theme, previews and packaging, and importing themes from GitHub.
- [OpenCode v2.6.6 Changes EVERYTHING!](https://www.youtube.com/watch?v=02_NrOm0q1Y): Julian Goldie SEO, Dec 23. Walkthrough of the OpenCode v2.6.6 update: the new sidebar and project folders, media panel upgrades and remote plugin support.
- [Claude Code 2.0 MASSIVE Upgrade! (HUGE NEW UPDATES)](https://www.youtube.com/watch?v=j0r60lS0BiU): WorldofAI, Dec 23. Tour of recent Claude Code updates in action, including two-way voice, up to 64 subagents, custom mods, browser automation and automated code reviews.
- [Google Antigravity’s NEW /theme Is INSANE! 🤯](https://www.youtube.com/watch?v=KBehJ4l7C4c): Julian Goldie SEO, Dec 23. How to use Google Antigravity's /theme command to build a custom editor theme from a plain description, in the desktop app and CLI.
- [Perplexity + Claude Code + Codex is INSANE!](https://www.youtube.com/watch?v=cGhhbdJJZEY): Julian Goldie SEO, Dec 23. How to move from Claude Code or Codex to Perplexity for Engineering: dry-run the import, check what is left behind, fix the rules file and test before real work.
- [Opus 5.6 + 3D Builds Just Reinvented Web Design (Full Breakdown)](https://www.youtube.com/watch?v=JAK_xEmRack): Chase AI, Dec 22. Five-step workflow for building a scrollable 3D website with Claude Opus 5.6 and 3D Builds: reference images, parts list, 3D model, then Three.js or Blender.
- [Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant](https://www.youtube.com/watch?v=dsX6jOm4IN0): lustoykov, Dec 22. Step-by-step look at Pi Roam, the desktop app from the Pi coding agent makers, covering models, plugins, widgets, projects, and multiplayer agents.
- [Meta Just Released Their Ultimate Claude Code System](https://www.youtube.com/watch?v=ljZqAFnEtDM): AI LABS, Dec 22. Six-step Claude Code workflow modeled on Meta's agent app-building process, with setup and prompts so Claude plans, builds, and checks its own work.
- [Claude Changed Completely: Here's What Matters (in 2027)](https://www.youtube.com/watch?v=Ck_0F6BGSP0): Jeff Su, Dec 22. Shows how to move Claude Chat preferences into Claude Code in the desktop app without using the terminal, including settings and using Claude Code on your files.
- [How to build agents that fix their own production bugs](https://www.youtube.com/watch?v=xM9zjjioyCc): Warp, Dec 21. Warp lesson: connecting error monitoring to a software factory with webhooks so it reads a stack trace and opens a pull request with the fix automatically.
- [Spec-driven development for coding agents](https://www.youtube.com/watch?v=fIU3hu16UXY): Warp, Dec 21. Warp lesson: adding triage and speccing stages with a human gate so a coding agent asks clarifying questions and commits an agreed markdown spec before writing code.
- [Agents should decide when code is ready to merge](https://www.youtube.com/watch?v=KMOu8deASIY): Warp, Dec 21. Warp lesson: adding a verification skill that uses computer use to click through the app and attach screenshots to each PR, plus a merge-risk skill that scores alignment, blast radius, verification and rollback cost.
- [Build a software factory that fixes your issue backlog](https://www.youtube.com/watch?v=Owo2hm4w6OA): Warp, Dec 21. Warp lesson: connecting a software factory to an issue backlog in GitHub Issues, Linear or Jira so a cloud agent run triggers whenever an issue gets your factory label.
- [Build your first software factory pipeline](https://www.youtube.com/watch?v=ez3ZaPYq2GA): Warp, Dec 21. Warp lesson: building a minimal two-worker software factory with a foreman agent for chat and a builder agent that writes code in its own cloud sandbox, then sending a task to ship a pull request.
- [Most Valuable Skill of 2027: Using GitHub + AI Agents](https://www.youtube.com/watch?v=JUw0z5xuh14): Greg Isenberg, Dec 21. How to use GitHub with AI agents: reading a repo page, handing a repo URL to Claude to learn how to use it, checking stars, issues and maintenance before installing, and publishing your own repo with Claude.
- [DeepSeek + OpenCode = FREE Claude Code!](https://www.youtube.com/watch?v=F4-kqQqHW2A): Julian Goldie SEO, Dec 21. 3-step setup of OpenCode with DeepSeek V4.1 Flash as a free coding agent, plus /init, @ files and ! commands, reusable Claude Code skills and custom agents from one text file.
- [Get more from your agents in VS Code](https://www.youtube.com/watch?v=gH06PX1Hqy8): Visual Studio Code, Dec 21. How to get more from agents in VS Code: bringing feedback in with Copilot connectors, tracking work on a canvas, comparing models on the same task, using Inbox mode, and automating recurring project checks.
- [Gemini Helium + Google Antigravity is INSANE!](https://www.youtube.com/watch?v=uCRnDnnELwc): Julian Goldie SEO, Dec 21. How to use Gemini Helium in Google Antigravity, including the /swarm command that splits one job across parallel workers, and the quota and preview limits to check first.
- [Run an army of coding agents (Paradev)](https://www.youtube.com/watch?v=FZmXUe5GZjo): Better Stack, Dec 21. Paradev, an open-source Mac app that runs Claude Code, Codex and 20+ other coding agents side by side, each in its own git worktree, and how it compares with Orca.
- [NEW Claude Code Update Changes Everything!](https://www.youtube.com/watch?v=OZ921Kf0pPk): Julian Goldie SEO, Dec 20. How to use Claude Code's new voice conversations beta to build software by talking, including who has access and what it still can't do.
- [Google Antigravity's /swarm Is INSANE! 🤯](https://www.youtube.com/watch?v=H2N4Dlhct4Y): Julian Goldie SEO, Dec 19. How to use Google Antigravity's /swarm to run a team of agents that draft video, reels, carousels and posts in parallel, with a style-lock file to keep carousels on brand.
- [Opus 5.5 + GPT-6.2 Coding in PARALLEL? One FREE App! (Paradev)](https://www.youtube.com/watch?v=rZPZa1_W-MU): Universe of AI, Dec 19. Sets up Paradev, a free open-source Mac app that runs Claude Code, Codex and other coding agents in parallel in separate git worktrees, then reviews and merges their pull requests.
- [GPT-6.3 Astra for Developers](https://www.youtube.com/watch?v=rULRmRt6UT0): OpenAI, Dec 19. OpenAI walkthrough of using GPT-6.3 Astra in Codex and the API, including Persistent mode in Codex for long projects like 3D modeling.
- [Anthropic Just Released A New Playbook For Using Claude Code](https://www.youtube.com/watch?v=A7DCx2ZTEWg): AI LABS, Dec 19. Walks through Anthropic's own Claude Code playbook: prompts that make agents prove their work, hooks and auto mode, and a setup that lets the agent run unattended.
- [How To Use Claude Code Free (Step By Step)](https://www.youtube.com/watch?v=lxLF_1l0_J0): Julian Goldie SEO, Dec 19. Step-by-step guide to using Claude Code for free with a free model, on your own computer or a shared service, with three real builds.
- [Skydive Ultra: Mega Cooking My Game With a Swarm of Astra 6.3 Agents](https://www.youtube.com/watch?v=WC-uUTZ4SB4): Ray Fernando, Dec 19. A live method for polishing software with a swarm of Astra 6.3 agents: play the first 10 minutes as a stranger, start one agent per problem in Factory Workstreams, cut the rest, then replay.
- [First Look at Raycast Agents](https://www.youtube.com/watch?v=OlB1Eu1BvTc): Raycast, Dec 18. Walkthrough of Raycast Agents, a Mac coding app: connecting an existing ChatGPT or Claude subscription, importing chats and projects, hooking up tools through built-in MCPs, and managing repos, worktrees and pull requests.
- [The Ultimate Beginner's Guide to Claude Code](https://www.youtube.com/watch?v=zCGvb5j_M1c): AI Foundations, Dec 18. Beginner Claude Code tutorial in five levels: setting up the desktop app, giving it context with CLAUDE.md and memory, turning a weekly job into a skill, scheduling that skill, and building a small app by describing it.
- [NEW OpenCode Rune is Absolutely WILD! (FREE!)](https://www.youtube.com/watch?v=djqRVPayLQk): Julian Goldie SEO, Dec 18. How to install the free OpenCode Rune coding agent, plan with a strong model and build with a free one, use a skill to keep builds on track, and check pages before sharing.
- [Amazon Ergo Tutorial: How to Use Amazon’s New AI Model (Beginner to Pro)](https://www.youtube.com/watch?v=3AWLlp0uvO4): AI Master, Dec 17. Step-by-step Amazon Ergo tutorial: key settings, five real builds with costs, and how to plug Ergo into Codex and Claude Code.
- [How to build a software factory - full walkthrough](https://www.youtube.com/watch?v=xOApfT-zMQ0): Warp, Dec 16. Full walkthrough of building a software factory from scratch as YAML and Markdown with Factory Blueprints and the Open Factory Spec.
- [Stop Using One AI at a Time (Do This Instead)](https://www.youtube.com/watch?v=40fRFV6Yu4A): Chase AI, Dec 16. How to install and use the free Council skill that makes Claude Code, Codex and Gemini check each other's work.
- [Claude Code's Product Lead just open-sourced his Factory setup!](https://www.youtube.com/watch?v=ZI-ptTg3tDE): AICodeKing, Dec 16. Walks through ten Claude Code tips from Addy Osmani: whole-build asks, a coordinator, a verify skill, subagents, TLA+, cloud sessions and compaction.
- [Claude Just Gave Everyone Their Own Jarvis (Master It In 7 Minutes)](https://www.youtube.com/watch?v=rhnN-UX8SOc): Chase AI, Dec 15. How to start a voice call in Claude Code's voice mode and five ways to use it.
- [Claude, ChatGPT & Gemini Working Together (Herdr Setup)](https://www.youtube.com/watch?v=69yQPtc1A-E): JeredBlu, Dec 15. How to set up Herdr Desktop, a free open-source app, so Claude, ChatGPT and Gemini work together without copy-pasting.
- [How To Make Insane 3D Websites With Claude Code (GitHub's #1 Tool)](https://www.youtube.com/watch?v=ruE12tnSDI8): AI LABS, Dec 15. How to make 3D animated scroll websites with Claude Code, without Blender or an AI video generator.
- [Set up your first software factory](https://www.youtube.com/watch?v=Y80U4Vkv_ls): Warp, Dec 14. Lesson on setting up a first Warp software factory: connect GitHub, clone a template, choose models, and tour factory.yaml, blueprints, workers and skills.
- [Intro to software factories](https://www.youtube.com/watch?v=vvaUhw3phkY): Warp, Dec 14. Lesson introducing software factories for coding agents and common factory optimizations.
- [GitHub Copilot app walkthrough: Copilot Fusion, canvases, and projects](https://www.youtube.com/watch?v=qeB_0U4tqrg): GitHub, Dec 14. Walkthrough of the GitHub Copilot app: model routing, instructions, agent permissions, MCP connectors, canvases, automations and projects.
- [My Claude Code Second Brain Saves Me 25+ Hours a Week (Steal It)](https://www.youtube.com/watch?v=TNUPV_hMCo0): Cole Medin, Dec 11. Full tour of a Claude Code second brain: memory, connections, skills and routines, plus building a piece that runs with the computer off.
- [The Best Google Antigravity Course In The World](https://www.youtube.com/watch?v=ocDKAY0W8fw): Owain Lewis - 100x, Dec 11. Complete course on Google Antigravity, from skill bundles to local web apps and live browser QA.
- [How to Make a Live Website with Claude Code (Full Tutorial)](https://www.youtube.com/watch?v=FJc0xfuhFlg): AI Master, Dec 11. Full tutorial on making a live website with Claude Code from a screenshot, with no coding experience.
- [Anthropic just released /UNHOBBLE HABITS for Claude Code & IT'S CRAZY!](https://www.youtube.com/watch?v=32QLqjSITqo): AICodeKing, Dec 11. Covers Anthropic's nine harness anti-patterns and the prompt-audit and harness-audit commands that find them in your own Claude Code setup.
- [Working with Agents in VS Code](https://www.youtube.com/watch?v=_GnVs7SvYOA): Visual Studio Code, Dec 10. How to run multiple agent sessions in parallel in VS Code, edit in the Markdown editor, test in the integrated browser, and review agent changes.
- [Anthropic Just Released A New Way Of Using Claude Code](https://www.youtube.com/watch?v=0niAU07t8cc): AI LABS, Dec 10. Claude Code tutorial based on Addy Osmani's approach: prompts, skills and checks that let Claude build whole sets of features at once.
- [Stop Switching Between Claude, ChatGPT & Gemini (Use This Instead)](https://www.youtube.com/watch?v=-5qp6Z8sEGM): Riley Brown, Dec 10. T3 Code setup for making Claude Code, Codex and Gemini work together: connecting tools, handing work between agents, and resuming from a phone.
- [How to Use Claude Code (Step-by-Step Tutorial)](https://www.youtube.com/watch?v=orWqp7D_asg): Kevin Stratvert, Dec 10. Step-by-step beginner tutorial for the Claude Code desktop app: turn a resume into a personal website and publish it.
- [Build an INSANE AI Second Brain With Antigravity! 🤯](https://www.youtube.com/watch?v=zbKiqi7T3C0): Julian Goldie SEO, Dec 9. How to build an AI second brain with Antigravity and an Obsidian knowledge vault, dashboard, and automated morning brief.
- [Orca is the best AI coding tool ever](https://www.youtube.com/watch?v=u32SM-myNEw): Alex Finn, Dec 9. How to use and set up the Orca AI coding tool.
- [A 100x Mode for Claude Code & Deepseek!](https://www.youtube.com/watch?v=N07NXboZQgo): AICodeKing, Dec 9. How the 100x Engineer skill and CLI works across eight stages, and how to install it with the pinned release and checksum.
- [How I Do Spec Driven Development With Claude Code + Open Spec | Stop Vibe Coding in 2026](https://www.youtube.com/watch?v=6RVG04Zzmss): Nathan Sebhastian, Dec 8. How to do spec driven development with Claude Code and OpenSpec instead of vibe coding.
- [Claude Has Outgrown Your Claude Code Setup (Fix This Now)](https://www.youtube.com/watch?v=-K91f75tYjU): Cole Medin, Dec 7. How to use the new harness audit in Claude Code to find and remove setup pieces that became dead weight or make the agent worse.
- [How to Build a Coding Agent with LangSmith Managed Agents](https://www.youtube.com/watch?v=iMHmJ11AUNA): LangChain, Dec 7. Demo of building a coding agent with LangSmith Managed Agents that opens GitHub pull requests when tagged in Slack.
- [These AI Coding Habits Are Holding Frontier Models Back](https://www.youtube.com/watch?v=aMRrKa24V84): Prompt Engineering, Dec 7. Method for replacing manual AI coding habits: a trimmed AGENTS.md / CLAUDE.md, auto mode with hard deny rules and a sandbox, and automatic checks with one orchestrator session.
- [The NEW Google Gemini is Insane (Master it in 15 Minutes)](https://www.youtube.com/watch?v=4U6uNznuO98): Jeff Su, Dec 7. How to use Google Gemini through Antigravity: which model to default to, built-in Skills like /grill-me and /btw, privacy settings to change, and known caveats.
- [How to Use Claude Code (Complete Beginner's Guide)](https://www.youtube.com/watch?v=ZMCwOIqCli8): Leon van Zyl, Dec 7. Complete beginner crash course on how to use Claude Code.
- [Build your dream app with Claude in six steps](https://www.youtube.com/watch?v=p8Z2UkQp0HA): I versus AI, Dec 6. Six-step Claude app-building method: start from what irritates you, plan what you want, let Claude build with subagents, bug test, turn what it learned into skills, and iterate.
- [Cursor Engineer's Fastest Growing Tool Is The Best Claude Code System](https://www.youtube.com/watch?v=NAcXnV03r_w): AI LABS, Dec 6. How to use the 100x system of 13 Claude Code skills that check every part of an app, including picking builder and judge models.
- [Stop Giving AI Agents Full Access to Your PC](https://www.youtube.com/watch?v=-NpQm8EsyDE): David Bombal, Dec 6. Setup walkthrough for running Codex CLI inside Docker Sandboxes on Windows 11 or Ubuntu, then building and exposing a Node.js site and Express API.
- [Docker made a VM?? (Docker Sandboxes)](https://www.youtube.com/watch?v=lOqIh3iZy6U): NetworkChuck, Dec 5. Installs Docker Sandboxes and runs Claude Code inside its own microVM sandbox (Tech category, AI agent tooling).
- [This Is The Only Claude Code Tutorial You Ever Need](https://www.youtube.com/watch?v=Cm-aOd5qSyY): AI LABS, Dec 4. Beginner Claude Code tutorial from install to a live app, covering prompting, context, connectors, skills and subagents.
- [39 Essential Claude Code Tricks in Just 17 Minutes](https://www.youtube.com/watch?v=hdFfDdPXRVk): Nate Herk | AI Automation, Dec 4. 39 Claude Code tricks in four levels: fixing your setup, talking to it better, managing it like an employee, and scaling it, covering auto mode, effort, artifacts, review panels, background sessions, /goal and /advisor.
- [Turn Any Idea Into a Live App With Claude Code](https://www.youtube.com/watch?v=LqgvLRF5O4k): Leon van Zyl, Dec 4. Claude Code tutorial that builds and ships a web app with a database and Google sign-in using Git, GitHub issues and pull requests.
- [WHAT? These 6 Skills can turn Claude Code into AN ENGINEERING SYSTEM](https://www.youtube.com/watch?v=Tdpf7fKePpo): AICodeKing, Dec 4. How to install Matt Pocock's Claude Code skills repo (plugins or npx skills) and run its setup skill, with wayfinder and to-tickets for planning.
- [If I Had Claude Code, I'd Automate These 4 Things First](https://www.youtube.com/watch?v=Bfu4WyuaTq8): Julian Goldie SEO, Dec 4. Four Claude Code automations to set up first: a bug-bash swarm, goal mode, fan-out research, and build-review-verify.
- [Rethinking Claude Code Best Practices: Lydia Hallie, Anthropic](https://www.youtube.com/watch?v=vlfCjWuv4es): AI Engineer, Nov 11. Lydia Hallie of Anthropic explains which Claude Code best practices still help with the Claude 5.5 models, what is worth keeping, and what you no longer need to think about.

### Prompting, skills and usage optimization

- [Google's FREE AI Skills Are CRAZY!](https://www.youtube.com/watch?v=1ikhEyqt2wc): AISeeKing, Dec 25. How to use Google's three open-source Agent Skills outside Gemini, in Claude, Codex and open models, including the API key catch.
- [ChatGPT Full COURSE 5 HOURS (Build & Automate Anything)](https://www.youtube.com/watch?v=WAU90AimYSk): Julian Goldie SEO, Dec 25. Five-hour ChatGPT course covering persistent mode, GPT-6.3 Astra, voice features and building and automating.
- [Claude Found A New World Beyond Neptune](https://www.youtube.com/watch?v=N9Dak7PLULA): Better Stack, Dec 25. Breaks down the prompt and shift-and-stack method a PhD student used with Claude to find a dwarf planet candidate beyond Neptune.
- [NEW Claude Update is Absolutely INSANE!](https://www.youtube.com/watch?v=nDnY4oGkuZE): Julian Goldie SEO, Dec 24. Tour of a new Claude update covering 3D world building, code-generated videos and office automation, plus choosing Opus 5.6 vs Sonnet 5.6 and one prompt change.
- [Get the most out of GPT-6.3 Astra](https://www.youtube.com/watch?v=0R96QvzoPfI): OpenAI, Dec 24. OpenAI's five ways to get more out of GPT-6.3 Astra in ChatGPT, from talking through an idea to building an interactive website.
- [If you have a Claude sub, watch this](https://www.youtube.com/watch?v=vndWIXZtD1A): Theo - t3․gg, Dec 24. How to make the most of Claude's temporary 2x usage boost before it ends.
- [NEW Claude AI Builds Changes EVERYTHING!](https://www.youtube.com/watch?v=Vv8wKJ9bY9Q): Julian Goldie SEO, Dec 23. Shows six Claude builds made from one message, such as a 3D website, 30 thumbnails, ads and a lead dashboard, plus the skill-file setup behind them and what to check before publishing.
- [Stop Building Claude Skills. Run Skill Loops Instead.](https://www.youtube.com/watch?v=79WJ0YNDY6E): Nate Herk | AI Automation, Dec 23. Shows a Skill Loop that runs a Claude Code skill, finds wasted steps, fixes a copy and blind-compares outputs, cutting six skills from 92 minutes to 49.
- [FULL Gemini Skills Tutorial for Beginners! (Become a PRO!)](https://www.youtube.com/watch?v=wLNNc3BRp8g): AI Master, Dec 23. Beginner tutorial on Gemini Skills: save a long prompt once as a skill, build custom skills, test them, run two in one request and turn one into a SKILL.md file.
- [Claude Opus 5.6 + Sonnet 5.6: Build and Automate Anything!](https://www.youtube.com/watch?v=d_AF7ePBAS8): Julian Goldie SEO, Dec 23. Compares Claude Opus 5.6 and Sonnet 5.6 for building and automating, including turning plain words into 3D models, and how to pick the right model and effort level.
- [Claude Usage Limit? Do THIS Instead!](https://www.youtube.com/watch?v=7r3zA6gVkho): Julian Goldie SEO, Dec 22. Ten fixes to cut Claude token use and avoid usage limits, such as uploading data instead of pasting it, limiting giant command output, trimming tools, and shortening the rules file.
- [Claude Is INSANE When You Set Up This Folder Correctly](https://www.youtube.com/watch?v=DUjdAzf9DeU): Rick Mulready, Dec 22. Method for organizing Claude context into one business folder so instructions do not conflict or pile up.
- [I Tried 200+ Claude Plugins, These 14 Are The Best](https://www.youtube.com/watch?v=3nFkl33KZDw): Ben AI, Dec 22. Walks through 14 Claude plugins and skills chosen from 200+, covering gaps such as reading websites and pulling social data.
- [Claude Just Revealed How They ACTUALLY Use Opus 5.6](https://www.youtube.com/watch?v=4dgCIiKzS8Q): Nate Herk | AI Automation, Dec 21. Anthropic's prompting advice for Claude Opus 5.6, such as giving Claude a measurable goal and using screenshots, sketches and PDFs, plus a CLAUDE.md change to stop Claude rerunning tests that already passed.
- [NEW Claude Code Skill is WILD!](https://www.youtube.com/watch?v=x7aJF1wIlQk): Julian Goldie SEO, Dec 21. How Claude Code skills work (one folder with a skill.md, personal vs project folders, auto-pick or slash command) and 5 steps to build your first skill with guard rails.
- [NEW Mistral 5 Is CRAZY GOOD!](https://www.youtube.com/watch?v=LYxQRz6Xg2A): Julian Goldie SEO, Dec 20. Introduces Mistral 5 Nano and Flash and a Lane Switchboard page that routes each job to the right model to save tokens and avoid limits.
- [ICM Architect Setup is KINDA CRAZY!](https://www.youtube.com/watch?v=IVUW1noKT-4): AISeeKing and AICodeKing, Dec 20. Walks through the ICM Architect agent skill: its primitives, forms, five-layer hierarchy, modes, invariants and eight-question walk test, and runs its four Python helpers to show where they break.
- [Your AI Subscription Has Way More Room Than You Think. Here's How to Check.](https://www.youtube.com/watch?v=2KvZfVSrAaA): Matt Maher, Dec 20. Method for checking a paid AI subscription's remaining allowance against its reset clock and its 5-hour and weekly limits, plus the Agent Runway Mac menu bar app for tracking Claude, OpenAI and Gemini usage.
- [This ChatGPT 6.3 Astra hack feels illegal](https://www.youtube.com/watch?v=5k_-NL3LLDM): Alex Finn, Dec 19. Explains ChatGPT 6.3 Astra Persistent mode, how to set it up, and the prompt to use so it keeps working on long tasks.
- [AI Is About to Go Insane (6 Predictions for 2027)](https://www.youtube.com/watch?v=Uw8L2R6Mrbo): Riley Brown, Dec 19. Shares a reusable 'Show Your Work' skill for Codex or Claude Code that makes a one-page PDF and PNG showing what changed and why, and a comment-on-frames method for AI video editing with V2.
- [19 Tips to Level Up Your Claude Designs in 17 min](https://www.youtube.com/watch?v=UCf67jYLT1I): Ben AI, Dec 19. 19 tips for better Claude designs, from banning Claude's default generic styling to pro techniques for landing pages, app screens, slides and motion graphics.
- [Microsoft Freehand Cuts Claude Code Bills 49% (Full Setup)](https://www.youtube.com/watch?v=PwstX8nsZrA): Mervin Praison, Dec 19. Walks through Freehand installation, minimal tools and agent-managed memory.
- [Give me 15 Minutes, I’ll Make Your Claude Code 10X Better](https://www.youtube.com/watch?v=407v4oV1iNU): Nathan Sebhastian, Dec 19. Shows how to avoid redundant verification prompts and unnecessary subagent requests.
- [Something You Said Once Is Still Hijacking Your AI. Here's How to Find It.](https://www.youtube.com/watch?v=PygvyBR-dt4): Matt Maher, Dec 18. Finds saved instructions that still influence later tasks.
- [Claude Usage Limit? Do THIS Instead!](https://www.youtube.com/watch?v=cHitqg1uD8E): Julian Goldie SEO, Dec 15. Fixes for hitting Claude usage limits: avoid pasted data and large command output, trim tools and CLAUDE.md, use /clear and /compact, and find drains with /usage.
- [Delete Your Agent Scaffolding in 10 Minutes](https://www.youtube.com/watch?v=ew9lW8ckbgQ): Developers Digest, Dec 12. Optimization lesson from Anthropic, Microsoft Research and Hatchery: deleting bloated system prompts, tool wrappers and vector memory can make agents smarter and cheaper.
- [Claude Code Token Savers Don't Save Your Limit (Here's What Does)](https://www.youtube.com/watch?v=BWLfJhCxA78): Solo Swift Crafter, Dec 10. Explains what actually drains a Claude Code limit (busted prompt cache and oversized models) and the fixes that hold up.
- [Claude Just Released the New Rules of How to Prompt it](https://www.youtube.com/watch?v=QvQciQvf9Zo): Nate Herk | AI Automation, Dec 9. Walks through Claude's agent harness anti-patterns and runs the free prompt audit on a Claude Code setup to cut wasted cost.
- [Anthropic Engineers Just Fixed Claude and Nobody’s Talking About It](https://www.youtube.com/watch?v=ErWXbg3ac-Q): Austin Marchese, Dec 9. Four problems with Claude plugins and how to fix them: which connectors to turn off, how to save tokens, and how to build MCP tools right.
- [Take Back Your AI Subscription. $20 Used to Last Me a Week.](https://www.youtube.com/watch?v=PyQ3sI1Gv2k): Matt Maher, Dec 8. Explains what drains an AI subscription and how prompt caching saves tokens, plus the habits that throw the cache away.
- [Claude Skills Tutorial for Beginners](https://www.youtube.com/watch?v=mKqDoEfcEC4): Kevin Stratvert, Dec 7. Beginner tutorial on Claude Skills: try a skill, create and test a custom skill, update its rules, and connect Gmail to draft replies on a schedule.
- [How to Reduce GPT-6 Astra AI Tokens by 80% (FREE)](https://www.youtube.com/watch?v=Ae7lQsMbuZA): Julian Goldie SEO, Dec 6. Free ways to cut GPT-6 Astra token usage: Headroom to compress what agents read, RTK to filter command output, Caveman for shorter outputs, plus two habits.
- [SpaceX Engineer Explains: The New Rules of Building With AI](https://www.youtube.com/watch?v=M7DZS0WnrGA): Nate Herk | AI Automation, Dec 5. Five new rules for building with AI from a SpaceX engineer, including spending most tokens on proving the work is right, and how to use each rule.
- [Stop Hitting Your Claude Code Limit (5 Fixes That Work)](https://www.youtube.com/watch?v=K4TK4E7434w): Eric Tech, Dec 5. Five fixes from Anthropic's Claude Code docs to make usage last: check /usage, match the model to the job, cheaper models for subagents, /clear and /compact to keep the prompt cache warm.
- [Before You Upgrade Your Claude Plan, Watch This](https://www.youtube.com/watch?v=unpfg6GQScc): Julian Goldie SEO, Dec 5. Ten quick fixes to cut wasted Claude Code tokens before upgrading a plan: upload instead of paste, trim command output, cut unused tools, shorten CLAUDE.md.
- [Anthropic's NEW Rules for Prompting Claude in 2027](https://www.youtube.com/watch?v=PI9w5yc3oxc): Austin Marchese, Dec 4. Anthropic's new prompting rules applied in practice: fix CLAUDE.md, add deny rules, tune Claude Code auto mode, and stop babysitting Claude.
- [Claude Code Now Auto-Compacts at 400K. Don't Let It Pick the Cut](https://www.youtube.com/watch?v=fpda7OzGadY): Solo Swift Crafter, Dec 4. Technique for choosing where to compact Claude Code context yourself now that it auto-compacts near 400K, and why to check the agent's own summary.
- [Never Hit Claude Usage Limit Again (6 Tested Tips)](https://www.youtube.com/watch?v=_z3WDyDkP5o): Nathan Sebhastian, Dec 4. Six tested tips to avoid hitting Claude Code usage limits by optimizing how conversation history and tokens are used.

### Agents and automation workflows

- [NEW Grok Bot Mission Control Is WILD!](https://www.youtube.com/watch?v=qRlhEQjQkKM): Julian Goldie SEO, Dec 25. Explains Grok Bot Mission Control in three levels, with a critic, an approval gate, and four steps to try this week.
- [Grok Bot + Claude: The AI Combo Nobody Talks About](https://www.youtube.com/watch?v=YuD8F1CKUoU): Julian Goldie SEO, Dec 25. Setup of a Grok Bot plus Claude Code workflow, including Claude computer use, research and checker bots, and safety rules.
- [NEW OpenBot Update is SCARY GOOD!](https://www.youtube.com/watch?v=oqu3yy5ctOc): Julian Goldie SEO, Dec 25. Setup guide for the OpenBot update that joins Google Meet calls, takes notes, builds spreadsheets and automates meetings, including privacy settings.
- [Google Just Turned Gemini Notebook Into an AI Agent!](https://www.youtube.com/watch?v=TyVakJZVhyM): Julian Goldie SEO, Dec 25. Shows six Gemini Notebook agent setups in Agent OS and how to get started.
- [NEW Claude Opus 5.6 JARVIS is INSANE! 🤯](https://www.youtube.com/watch?v=YZdcLLq68iA): Julian Goldie SEO, Dec 25. Shows three levels of Claude Opus 5.6, from everyday admin to small tools to a voice JARVIS in Agent OS.
- [NVIDIA NOCA Said "Succeeded", But the File Was Missing](https://www.youtube.com/watch?v=LBSdnYCZyNw): Prompt Engineer 48, Dec 25. Install and test of NVIDIA NOCA, an open-source computer-use agent harness, covering sandbox, approvals and desktop control.
- [Google Antigravity Just Built Me an AI Agent Team for Work](https://www.youtube.com/watch?v=7biuovOF5b8): Grace Leung, Dec 25. How to build AI agents for real work in Google Antigravity without code, from one agent to a team that runs automatically.
- [NEW Meta Muse Update is CRAZY!](https://www.youtube.com/watch?v=Z3Nqn41TRCQ): Julian Goldie SEO, Dec 24. Walkthrough of the Meta Muse update for shared AI spaces and AI-to-AI collaboration, with examples like a content planner and mood board.
- [NEW Grok Bot Update is ABSURD!](https://www.youtube.com/watch?v=d-XVnpacOy8): Julian Goldie SEO, Dec 24. Setup guide for the new Grok Bot in Slack, including tagging teammates, follow-ups and multi-bot collaboration.
- [Hermes Agent + Happy Wan is INSANE! 🤯](https://www.youtube.com/watch?v=y5PKsermmB0): Julian Goldie SEO, Dec 24. Shows Hermes Agent planning and checking ads that Happy Wan then films, with the memory, bots, job board and approval steps around them.
- [Claude Agent OS is INSANE! 🤯](https://www.youtube.com/watch?v=8wQxx-A4KZg): Julian Goldie SEO, Dec 24. Walks one sample business through a launch in Claude Agent OS, room by room, including a self-judging build loop and a 3D room map.
- [NEW Hermes Agent 1.1 + Agent OS is INSANE! 🤯](https://www.youtube.com/watch?v=SfKB56YFiYI): Julian Goldie SEO, Dec 24. Tour of Agent OS on Hermes Agent 1.1, compared side by side with the previous version, including what changed and how to give Hermes a real job.
- [I Voice-Controlled My PC: 5/5 on a Form, 0/6 on Real Apps (Freefall)](https://www.youtube.com/watch?v=B8BE61BXQZI): Prompt Engineer 48, Dec 24. Test of Freefall, an open-source voice-controlled desktop agent run locally, showing what passed and failed on real apps.
- [NEW DeepSeek Super Agent Builds Are WILD! 🤯](https://www.youtube.com/watch?v=AnLRjOoagCk): Julian Goldie SEO, Dec 24. Demo of DeepSeek Super Agent builds, from website changes and SEO pages to fixing a bug report, plus the Observe vs Auto setting to check.
- [Grok Bot Just Turned Slack Bots Into Real Teammates!](https://www.youtube.com/watch?v=rvnsDGkvj3I): Julian Goldie SEO, Dec 24. Shows Grok Bot's Slack update, its Slack skills and ready-made routines, and the approval rule to set before a bot posts.
- [Regain Control of Your AI Agents. I'm Giving You the Free Tool I Use Every Day](https://www.youtube.com/watch?v=HWVKnIn2lNI): Matt Maher, Dec 24. Introduces Tinka, a free open-source visual board shared by you and your AI agent so agent output does not get lost in folders and chats.
- [How a $14B Founder Uses AI Agents | Mitchell Hashimoto](https://www.youtube.com/watch?v=Sip9ssqevTs): Eric Tech, Dec 24. Breaks down how Mitchell Hashimoto runs dozens of AI agents, with his setup and prompts and how to copy them in Claude Code.
- [NEW Grok Bot Update is CRAZY GOOD! 🤯](https://www.youtube.com/watch?v=GS3S_gVRSQ4): Julian Goldie SEO, Dec 24. Shows Grok Bot handing work between bots in a fleet where one goal is split across many roles, with a checker and an approval step.
- [NEW Claude Opus 5.6 JARVIS is INSANE! 🤯](https://www.youtube.com/watch?v=jlyuTRDgn7E): Julian Goldie SEO, Dec 24. Demo of a voice-driven Claude Opus 5.6 JARVIS system that builds ads, pages and videos, and how to set it up.
- [YouTube Automation with AI Agents: How to Start a Faceless YouTube Channel](https://www.youtube.com/watch?v=O4lGgKxgZHQ): AI Master, Dec 24. Sets up a faceless YouTube channel with five AI agents in Naive, from template and niche through the first Short, captions, publishing queue and budget limits.
- [This NEW Hermes Agent Update Is Absolutely WILD!](https://www.youtube.com/watch?v=WHm9Yj0WPLs): Julian Goldie SEO, Dec 23. Walkthrough of a new Hermes Agent update with faster runs, allow, ask and deny permission rules, sandboxes and a new approval command.
- [Grok Bot just got 10X better](https://www.youtube.com/watch?v=ywgu76QD_gg): Julian Goldie SEO, Dec 23. Three levels of using Grok Bot: one bot doing one job, a personal assistant running the rest, then a full Agent OS, with the new web app building and publishing.
- [Get dangerously good at AI Agents in 2027 (Claude, Codex, Gemini)](https://www.youtube.com/watch?v=UWYktifEeEc): Greg Isenberg, Dec 23. Solo masterclass on using AI agents (Claude, Codex, Gemini), from writing the first brief to memory, skills, evals and a loop that improves your setup overnight.
- [Building an AI Teammate with LangSmith Managed Agents](https://www.youtube.com/watch?v=j4viXafrtXQ): LangChain, Dec 23. How to build an AI teammate for a company with LangSmith Managed Agents, covering tool access, shared memory governance and monitoring what the agent does.
- [NEW Hermes Agent Computer Use Is ABSURD!](https://www.youtube.com/watch?v=10W5900hszk): Julian Goldie SEO, Dec 23. How Hermes Agent computer use works in the background without taking over your cursor, including safety settings, permission modes, and setup on Mac, Windows and Linux.
- [How to Use Claude Duet for Beginners](https://www.youtube.com/watch?v=MWdV_fCWYQc): Kevin Stratvert, Dec 23. Beginner tutorial on Claude Duet: set it up, connect email and calendar, teach it your priorities, give it background jobs, adjust the morning brief and check plan usage.
- [Hermes Agent Just Got 3X FASTER! 🤯](https://www.youtube.com/watch?v=oJ1MOw2Mxao): Julian Goldie SEO, Dec 23. Explains how Hermes Agent got about 3x faster without a model change, and walks through the new safety controls and approval modes.
- [OpenBot Just DESTROYED Claude and ChatGPT!](https://www.youtube.com/watch?v=bSqiuuLcWs8): Julian Goldie SEO, Dec 23. How to set up an OpenBot team of AI co-workers to automate business workflows, with a look at its model harness, AGUI and MCP.
- [This Claude Agent Team is CRAZY GOOD!](https://www.youtube.com/watch?v=8g9O7J0GUn4): Julian Goldie SEO, Dec 23. Demo of a Claude agent team dashboard where six Claude agents turn one brief into a carousel, short video, ads, cover art, a website and a guide, with approval for each piece.
- [Perplexity Computer Just Got a HUGE GPU Upgrade! 🤯](https://www.youtube.com/watch?v=RIjmtxVBtmE): Julian Goldie SEO, Dec 23. How to add a cloud GPU mid-task in Perplexity Computer for training models, 3D rendering and game prototypes, plus the plan requirements and credit costs to check first.
- [Gemini Notebook Mission Control is INSANE!](https://www.youtube.com/watch?v=nijlzO0RMw8): Julian Goldie SEO, Dec 22. Shows how to connect Gemini Notebook to AgentOS through an MCP connector so agents can automate research, podcasts, presentations, and feedback analysis.
- [Grok Bot now builds self running businesses](https://www.youtube.com/watch?v=MeaWfjXJyiI): Alex Finn, Dec 22. Prompt sequence for using Grok Bot to generate a business idea, build an autonomous site, and deploy it on Vercel.
- [How to Build Persistent Agents with LangSmith](https://www.youtube.com/watch?v=NA2RAuZ3rZU): LangChain, Dec 22. Shows how to build persistent agents with LangSmith, covering four pillars and building up from the Deep Agents harness through evals and governance.
- [I Built a Free Grok Bot That's Better Than the Real One](https://www.youtube.com/watch?v=9HF6EUspiHg): Sharbel A., Dec 22. Setup walkthrough for a free Grok Bot-style agent: install it, pick the model, give bots one job, and run a team from a phone.
- [Claude Duet Finally Clicked When I Learned This](https://www.youtube.com/watch?v=KIZbmH_1LY8): Paul J Lipsky, Dec 22. Shows how to use Claude Duet as a task-based assistant through the Everything tab, channels as roles, and the Tasks view.
- [Claude 5.6, FREE Google & NVIDIA 30B: 12 New AI Tools](https://www.youtube.com/watch?v=YGrxwCuQ9eY): Mervin Praison, Dec 22. Roundup of new AI tools you can use, including Claude 5.6, Google Antigravity mobile agents, and local models, with copy-paste commands.
- [ChatGPT Can Now Use Your Computer For You](https://www.youtube.com/watch?v=sOmt7S5DoSA): Leon van Zyl, Dec 22. Walks through setting up ChatGPT Skydive computer use on Windows, then using it with Blender, Unreal Engine, Claude Code, and Codex.
- [Claude Duet Chief of Staff Is Absolutely INSANE! 🤯](https://www.youtube.com/watch?v=XpxgPopBgOk): Julian Goldie SEO, Dec 22. Setup for using Claude Duet as a chief of staff: six skills, a standing rules sheet, a weekly rhythm, and a dashboard.
- [AI Employee Tutorial: How to Set Up Viktor for Your Business](https://www.youtube.com/watch?v=Oyo1YNMqZ70): AI Master, Dec 22. Shows how to set up Viktor, an AI employee in Slack, and hand it team jobs such as video research, sponsor pitches, channel monitoring, and contract review.
- [Gemini in Chrome Is WILD! (5 New Features)](https://www.youtube.com/watch?v=EdZCHfdN0Qw): Julian Goldie SEO, Dec 22. Shows how to use five Gemini in Chrome features: select from screen, image editing, custom prompt skills, interactive quizzes, and auto browse.
- [Grok Bot’s New Marketing Factory Is CRAZY GOOD! 🤯](https://www.youtube.com/watch?v=EZxEEkO3lE0): Julian Goldie SEO, Dec 22. Shows how a Grok Bot marketing factory turns one sentence into marketing drafts, with an inspector bot and an approval gate before anything goes out, plus a copy-paste prompt.
- [Grok Bot + Claude: Automate ANYTHING! 🤯](https://www.youtube.com/watch?v=eNjSMfAttnU): Julian Goldie SEO, Dec 22. Method for pairing Grok Bot with Claude Code around one business file: ask for a spoken briefing, then hand the build to Claude Code.
- [NEW FREE DeepSeek Super Agent Is WILD! 🤯](https://www.youtube.com/watch?v=cqiA5y3_f_E): Julian Goldie SEO, Dec 22. Shows how to use DeepSeek's free Super Agent, including 8 skills for ads, landing pages, and content, and the rule to follow before starting.
- [Claude Code Agent OS Is WILD!](https://www.youtube.com/watch?v=qvHB-vKo-Yw): Julian Goldie SEO, Dec 21. How to set up Agent OS, a shared-memory dashboard on top of Claude Code, with its 3D memory galaxy, self-checking video system, ad studio and morning briefing, in 7 setup steps.
- [Researchers Are Using Gemini for Wild Things Now (And It Still Hallucinates)](https://www.youtube.com/watch?v=86Aa8KxxnAY): Andy Stapleton, Dec 21. How researchers use Gemini in Antigravity with science plugins such as Citation Checker to audit references and fact-check claims, plus Google's 16-line deep research skill that sends sub-agents to research several angles in parallel and returns a cited report.
- [How I Made Grok Bot My Go-To AI Assistant](https://www.youtube.com/watch?v=j7gueZdGtIQ): The AI Advantage, Dec 21. How to set up Grok Bot as an AI assistant: download and setup, connecting apps, automating an inbox, daily routines, meeting prep and creating bots from templates.
- [NEW Hermes Super Kanban Agent is Absolutely INSANE!](https://www.youtube.com/watch?v=uCO3opky9uo): Julian Goldie SEO, Dec 21. How the Hermes Super Kanban Agent in Agent OS takes one idea, plans it, builds it and ships it, with human-in-the-loop checkpoints.
- [These NEW Grok Bot Builds Are INSANE! 🤯](https://www.youtube.com/watch?v=eKBWS5vh3Xs): Julian Goldie SEO, Dec 21. Six Grok Bot builds inside Agent OS (debating boardroom, voice clone, self-upgrading dashboard and more), with the exact message to send to build each one.
- [What's new in Grok Bot - Dec 21, 2026](https://www.youtube.com/watch?v=XvNEYA0SkZk): Matt Palmer, Dec 21. What's new in Grok Bot: Code Mode, where Grok Bot writes small scripts to run routines about twice as fast with 30% fewer tokens (ask Grok Bot to upgrade your routines), plus building and deploying apps.
- [How Matt Pocock Builds Claude Agent Teams Better Than 99% of People](https://www.youtube.com/watch?v=yPPsXlVRdKM): Austin Marchese, Dec 21. Matt Pocock's 5-step playbook for building Claude agent teams: setting up lead agents and subagents, using a single home folder, and adding an AI manager in Claude.
- [NEW Skydive Update is INSANE!](https://www.youtube.com/watch?v=Kxp0bu6HNIY): Julian Goldie SEO, Dec 21. How to turn on ChatGPT Skydive on Windows so it can see your screen, click and type in your apps, plus its usage limit and safety feature.
- [I Built an AI Agent in Under 1 Hour Without Coding | monday.com AI Automation Tutorial](https://www.youtube.com/watch?v=ddRccgLV0do): The Metaverse Guy, Dec 21. How to build an AI agent in monday.com without coding, from a live build at monday.com Elevate.
- [Grok Bot Just Got 10X Better!](https://www.youtube.com/watch?v=wn7B8cPVvB8): Julian Goldie SEO, Dec 21. How to use Grok Bot's Point and Chat to ask about anything on screen, plus 4 steps to get better results and the Mac vs Windows catch.
- [9 WILD Things I Built With Claude! 🤯](https://www.youtube.com/watch?v=WMzd0eU7Wxg): Julian Goldie SEO, Dec 21. Nine tools wired into one Agent OS dashboard (Claude Skills, Hermes Agent, Gemma 4, Ollama, Obsidian), ending with the 3 things to set up first for a private AI worker.
- [Gemini Notebook + Agent OS Changes Everything](https://www.youtube.com/watch?v=mbbnIvjyJEQ): Julian Goldie SEO, Dec 20. Workflow connecting Gemini Notebook, including its web search switch, to Agent OS to automate research, reports and video creation.
- [New Google's Gemini Agent is WILD! 🔥](https://www.youtube.com/watch?v=Vaiuwp4XRt0): Julian Goldie SEO, Dec 20. How to set up and use Google's new Gemini agent for morning rundowns, email, calendar, shopping and phone calls, with advanced prompts and safety controls.
- [Hermes Agent v1.0.7 Just Changed EVERYTHING!](https://www.youtube.com/watch?v=Cev9Oo6HRRI): Julian Goldie SEO, Dec 20. What changed in Hermes Agent v1.0.7 (ghost-text prompts, named SSH machines, local model option), how to update, and a night-shift board that runs four jobs overnight.
- [Grok Bot Super Bots are INSANE! 🤯](https://www.youtube.com/watch?v=OroWWJEd1Dc): Julian Goldie SEO, Dec 20. Sets up six Grok Bot 'superbots' in Agent OS that share one Obsidian memory (video, memory, lead, social, team doctor, daily chief of staff), each with one plain-English message and no code.
- [6 Grok Bot Builds Are INSANE! 🤯](https://www.youtube.com/watch?v=R8wb0DYgRco): Julian Goldie SEO, Dec 19. Six Grok Bot builds with plain-English prompts to copy, including an AI boardroom that challenges your plans, a digital twin that answers in your voice, and a self-upgrading dashboard.
- [NEW Hermes Agent Update is INSANE! 🤯](https://www.youtube.com/watch?v=QJuFtfqq0bU): Julian Goldie SEO, Dec 19. How to install the free Panoptes plugin for Hermes Agent to see tool calls, memory use and failures on a live map, plus the Watchtower view in Agent OS.
- [This Lets You Run ChatGPT Skydive With ANY Model](https://www.youtube.com/watch?v=nuDQ-xR0nLY): Mark Kashef, Dec 19. How Hover was built from open-source ChatGPT Skydive repos, a Jarvis assistant and Google's Decision 2 model, so Skydive-style control runs on any model and existing subscriptions.
- [Grok Bot Pixel Office Is WILD! 🤯](https://www.youtube.com/watch?v=TjQZETnI9XY): Julian Goldie SEO, Dec 19. Shows the exact messages used to have one Grok Bot build a pixel-art office dashboard of your bots, and how the live version reads each bot's latest activity.
- [I'm Begging You To Start Using Claude's New Projects](https://www.youtube.com/watch?v=9WxDKVf3DWY): Nate Herk | AI Automation, Dec 19. Demonstrates local and cloud project setup, settings and when to use Duet.
- [20 NEW Hermes Skills That Make AI Agents INSANE! 🤯](https://www.youtube.com/watch?v=34EPB_oyg0c): Julian Goldie SEO, Dec 19. Shows 20 new Hermes Agent skills (voice control, Design OS, ad studio, SEO agent, website generator and more) and how skills automate whole jobs.
- [Gemini Tasks Tutorial: How to Use Google’s FREE AI Agent (Beginner to Pro)](https://www.youtube.com/watch?v=U2GyAwVtpfM): AI Master, Dec 19. Beginner-to-pro Gemini Tasks tutorial in four levels, with copyable prompts: pulling bookings from Gmail into a Sheet and Calendar, building a weekly content-plan skill, scheduling a morning brief, and running parallel tasks.
- [Why I Tell My Smartest Model to Do Almost Nothing](https://www.youtube.com/watch?v=kYSnHpafdVg): Matt Maher, Dec 19. Explains AI orchestration vs subagents and shares the instructions given to a main agent so it can split work, pick cheaper or smarter models, and assign checking.
- [This AI Agent OS Makes Building & Automation INSANE! 🤯](https://www.youtube.com/watch?v=SI8fsXo226M): Julian Goldie SEO, Dec 19. Tour of the 70-section Agent OS (mission control, multi-model mastermind, agent kanban, shared memory) and how to start using it.
- [Agent OS Just Changed AI Sales FOREVER! 😱](https://www.youtube.com/watch?v=aHC76ssmbdQ): Julian Goldie SEO, Dec 19. Agent OS sales workflows: rescuing stalled deals, prepping personalized call briefs, scoring sales calls, drafting proposals, and picking which leads to follow up.
- [NEW Grok Bot Upgrades Are WILD! 🤯](https://www.youtube.com/watch?v=uY9_q1aHOF0): Julian Goldie SEO, Dec 19. Walks through new Grok Bot upgrades by building four things: a launch page, a bot mission control screen, a pricing page rebuild and a live client portal.
- [Gemini's NEW FREE 24/7 AI Agent is CRAZY GOOD!](https://www.youtube.com/watch?v=3aOE-Bv5-XM): Julian Goldie SEO, Dec 19. Gives five standing orders, with the exact words to type, for Google's free 24/7 Gemini background agent, plus the habit that keeps you in control.
- [ChatGPT Just Got a MASSIVE Desktop Upgrade!](https://www.youtube.com/watch?v=0VcgAghLVCo): Julian Goldie SEO, Dec 19. Explains ChatGPT Skydive on Mac, what you can ask it to do, who has access and how to set it up, plus safety and privacy points.
- [Grok Bot is scary good at marketing](https://www.youtube.com/watch?v=d-M1mV0rUmc): Greg Isenberg, Dec 18. Shows how to turn Grok Bot into a marketing team with Treg (one key to marketing and sales APIs via OAuth), about 20 specialist sub-agents, a live ad spy, and eval-based loops.
- [Grok Bot Business Team Is INSANE! 🤯](https://www.youtube.com/watch?v=GgWtamGS3us): Julian Goldie SEO, Dec 18. How to set up six Grok Bots as a business team with one job each, a shared morning brief, and every outgoing message kept as a draft until approved.
- [How to Build an AI Trading Bot with Claude + Grokbot (Full Guide)](https://www.youtube.com/watch?v=oIo1IzEBFeU): Eric Tech, Dec 18. Full guide to building an AI trading bot with Claude Code, an Alpaca paper trading account and Zapier MCP, adding a moving average strategy, with Grok Bot running the buy/sell/hold check in the cloud.
- [Orca Bots Is WILD (FREE!) 🤯](https://www.youtube.com/watch?v=OgNRWfhZKIs): Julian Goldie SEO, Dec 18. How to set up free Orca Bots that run on Claude Code or OpenCode in one group chat, hand work from bot to bot, and choose which agent does each job.
- [Opensky Skydive Alternative Is WILD (FREE!)](https://www.youtube.com/watch?v=3xaTbAl383Q): Julian Goldie SEO, Dec 18. Tests Opensky, a free open-source Skydive alternative for Mac and Windows that runs an on-device model with no account, and covers the safety rule for letting it control your computer.
- [I Finally Understand Why Claude Duet Exists (My Full Setup)](https://www.youtube.com/watch?v=SXv12o3RJsc): Grace Leung, Dec 18. Walks through accessing and setting up Claude Duet, Anthropic's proactive agent: proactive check-ins, shared memory across channels, pairing with Projects, running Claude Code from a phone, and keeping usage low.
- [Grok Bot Local Business Team Is WILD! 🤯](https://www.youtube.com/watch?v=cDzj9s1weU8): Julian Goldie SEO, Dec 18. Sets up a six-bot Grok Bot team for local businesses (scout, website preview builder, outreach drafter, missed-call desk, content writer, coordinator), with messages staying drafts until approved.
- [Hermes Memory Fix: Why Your Agent Forgets (and Ways to Fix It)](https://www.youtube.com/watch?v=KZ3o4liwFCc): Percy Kintu | AI Made Simple, Dec 18. Tests recall to diagnose why Hermes misses saved information.
- [Hermes Agent Oracle is INSANE!](https://www.youtube.com/watch?v=Mnj4ISQvT28): Julian Goldie SEO, Dec 18. Shows the Hermes Oracle sweep, rank, angle and ship flow for finding AI news on X and drafting posts, plus setup tips such as a login check.
- [Tailscale Just Made Agent OS WAY Easier to Access!](https://www.youtube.com/watch?v=jiUbUI99iTA): Julian Goldie SEO, Dec 18. A 10-minute Tailscale setup that puts an Agent OS dashboard on your phone over a private HTTPS address, including the phone switch needed to connect.
- [Paperclip + Hermes Automation Changes EVERYTHING!](https://www.youtube.com/watch?v=xQxrINBEB3M): Julian Goldie SEO, Dec 18. How to build a multi-agent SEO team with Paperclip and Hermes inside Agent OS, starting with just two agents.
- [Someone Rebuilt OpenAI's Skydive in Rust](https://www.youtube.com/watch?v=dC2XuPzVEAg): Chase AI, Dec 17. Shows DeskDive, an open-source Rust alternative to OpenAI Skydive for voice desktop control, with a Claude Code prompt that installs and configures it.
- [Gemini Notebook is Now a POWERFUL AI Agent!](https://www.youtube.com/watch?v=HOuBgoiF0xY): Julian Goldie SEO, Dec 17. Six systems for turning Gemini Notebook into an AI agent team for code, spreadsheets, marketing and research.
- [NEW OpenBot Update is ABSURD!](https://www.youtube.com/watch?v=LDFsN5f0v0E): Julian Goldie SEO, Dec 17. How to use the OpenBot update to have AI agents build, auto-refresh and publish live dashboards, including the step most people miss.
- [GPT-6 Astra + Meta Ads Automation Changes EVERYTHING!](https://www.youtube.com/watch?v=XF9Qik_qqQA): Julian Goldie SEO, Dec 17. How to use GPT-6 Astra inside Agent OS to build a Meta Ads control room that monitors campaigns and drafts creatives and copy.
- [Open Source ChatGPT Skydive Alternative Is INSANE (FREE!) 🤯](https://www.youtube.com/watch?v=_erJy5D-wmA): Julian Goldie SEO, Dec 17. How to set up Freefall, a free open-source voice and screen agent for Mac, and its four modes.
- [NEW Hermes Mobile App is INSANE! 🤯](https://www.youtube.com/watch?v=sIUKDdK8mWw): Julian Goldie SEO, Dec 17. How to connect the Hermes Agent mobile app to Hermes on your own computer and use routines, live voice and approvals.
- [Hermes Agent Mobile Is Finally Here: Full Setup Guide](https://www.youtube.com/watch?v=E_e4nm6QwME): Sharbel A., Dec 17. Step-by-step Hermes Agent phone setup: get the real app, choose cloud or your own computer, connect it, and what to set up first.
- [Anthropic's New Rules for Building 24/7 AI Agents](https://www.youtube.com/watch?v=0GFJIq8QNbY): Nate Herk | AI Automation, Dec 17. Breaks down Anthropic's playbook for always-on AI agents into five parts (event inbox, timers, memory, outbox, permissions) and when a simple automation is the better choice.
- [Google Gemini Agent Tutorial (FREE)](https://www.youtube.com/watch?v=9lP8adok1t0): Kevin Stratvert, Dec 17. Step-by-step tutorial for Google Gemini Agent: connect Gmail, Calendar and Drive, draft replies, set price alerts and continue on your phone.
- [Hermes App: Best Features (Hermes Agent Mobile Apple + Android)](https://www.youtube.com/watch?v=fOV909IpMQw): Percy Kintu | AI Made Simple, Dec 17. Walkthrough of downloading the official Hermes Agent mobile app, connecting it to your own Hermes agent, and setting up routines and model switching.
- [NEW Gemini Chrome Features Change EVERYTHING! 😱](https://www.youtube.com/watch?v=jIzrLkG5OGI): Julian Goldie SEO, Dec 17. How to use new Gemini in Chrome features: Gemini Skills, custom skills from your own files, Auto Browse for multi-step tasks, and connecting Gmail and Calendar.
- [NEW Hermes Agent OS Is CRAZY! 🤯](https://www.youtube.com/watch?v=fykNOoJqmYk): Julian Goldie SEO, Dec 17. How to set up Hermes Agent OS and add tools by pasting a GitHub link, with checks before installing.
- [The ONLY ChatGPT Skydive Tutorial You Need: How To Use OpenAI Skydive For Beginners](https://www.youtube.com/watch?v=YmWBegZZRic): Charlie Chang, Dec 16. Beginner tutorial on turning on ChatGPT Skydive, the settings to change right away, and tasks like controlling apps, email, texts, calendar, building a website and shopping.
- [Think Twice Before Giving Skydive Control of Your Computer](https://www.youtube.com/watch?v=PHURcA-M8a8): Mark Kashef, Dec 16. How to test ChatGPT Skydive's approval behavior safely with test playgrounds, exact prompts, and a Mac request history check.
- [ChatGPT Skydive - Use Your Mac Just by Talking to It](https://www.youtube.com/watch?v=UAQsyKIem7w): Skill Leap AI, Dec 16. How ChatGPT Skydive works, who gets it, and six things done with it by voice.
- [Learn 95% of Grok Bot in 15 Minutes](https://www.youtube.com/watch?v=mVKUWa68IdA): Sharbel A., Dec 16. Grok Bot tutorial from beginner to advanced, including how to teach Grok Bot a task of your own.
- [ChatGPT Skydive Is Truly Insane (How I’m Using It)](https://www.youtube.com/watch?v=LWGo6K3vrM0): Paul J Lipsky, Dec 15. Tests ChatGPT Skydive across apps, starting with setup and settings, and covers limitations and cost.
- [Hermes Agent: 6 Levels Explained!](https://www.youtube.com/watch?v=2yqZW2YOlI0): Julian Goldie SEO, Dec 14. Six levels of Hermes Agent, including reusable skills, voice control and Kanban agent teams.
- [Deepseek Computer is here! + V4.1 Flash 1417 beats Astra,Opus!](https://www.youtube.com/watch?v=8FAaFj1eXz0): AICodeKing, Dec 14. Sets up Computer Use in DeepSeek Harness on a Mac and shows how to test and verify its actions.
- [Script, automation or Claude? Pick in this order](https://www.youtube.com/watch?v=V_IhqFvVCLI): Mansel Scheffel, Dec 13. Decision order for choosing a script, automation, prompt, skill, chained skills, or agent for a task.
- [Give Me 15 Minutes and I'll Make You Disgustingly Good With Hermes Agent](https://www.youtube.com/watch?v=CGaI4WC-hZs): Sharbel A., Dec 13. Explains every Hermes Agent concept in plain English: gateways, SOUL.md, AGENTS.md, skills, plugins, hooks and subagents.
- [How to get the most out of Claude Duet](https://www.youtube.com/watch?v=GdhaI9s6Unc): Claude, Dec 12. Message-by-message walkthrough of one workday with Claude Duet, showing how to get the most out of it.
- [How to Make Multiple AI Agents Work Together](https://www.youtube.com/watch?v=J56Frm61VxY): Julian Goldie SEO, Dec 11. Six levels of AI agents, from chat to skills to agent teams and autonomous agents, with the move to reach each next level.
- [Make fast multimodal decisions with the Gemini Decisions API](https://www.youtube.com/watch?v=E02Hngge0zI): Google for Developers, Dec 11. Introduces the Gemini Decisions API and getting started with the Google GenAI SDK: yes/no, choice and score questions with calibrated confidence.
- [Master 97% of Claude Duet in Under 23 Minutes](https://www.youtube.com/watch?v=tDE2FVehUw4): Nate Herk | AI Automation, Dec 10. Walkthrough of every part of Claude Duet: Tasks, Make, channels, and the cloud browser.
- [Build decision workflows with Decisions API](https://www.youtube.com/watch?v=8Goad9DKtM0): OpenAI, Dec 9. Short how-to on using OpenAI's Decisions API to route support tickets and set a confidence threshold for human review.
- [Anthropic Just Dropped a NEW Playbook for Building AI Agents (copy this)](https://www.youtube.com/watch?v=cxQjxcMecFA): Mansel Scheffel, Dec 8. Walks through Anthropic's playbook for building AI agents in five phases: pick the job, write it down, build and prove it, go live, keep it working.
- [Fix Your Broken Automations Fast](https://www.youtube.com/watch?v=NCOgolWocKY): Matt Williams, Dec 7. Tests n8n self-healing workflows and shows the setup for running the n8n AI Assistant on a self-hosted instance.
- [Orca Bots: The Free, Open-Source Grok Bot Alternative](https://www.youtube.com/watch?v=n0OoyqI__Qg): lustoykov, Dec 7. Walkthrough of Orca Bots: creating a first bot, settings, permissions, schedules, memory, connecting to Slack, and templates.
- [Claude Managed Agents in 14 Minutes](https://www.youtube.com/watch?v=bpCoNCabjXI): Developers Digest, Dec 7. How to get a Claude Managed Agent running in TypeScript or a single markdown file with the ant CLI, plus how pricing works.
- [31 Life-Changing Ways To Use Hermes Agent In 2027](https://www.youtube.com/watch?v=a12Gpoowjfs): Sharbel A., Dec 6. 31 setups, prompts and workflows for using the open-source Hermes Agent at home, with family, money and business.
- [I Finally Understand ChatGPT Dots (It’s Scary Good)](https://www.youtube.com/watch?v=djB-2L5STiA): Riley Brown, Dec 4. Walkthrough of the ROCKETS framework for delegating ongoing jobs to a ChatGPT dot: what to hand off, what needs approval, and when to get updates.
- [Grok Bot Agents - Full Tutorial for Beginners](https://www.youtube.com/watch?v=7pb-RT4ADA8): Sabrina Ramonov 🍄, Dec 4. Beginner tutorial to set up a Grok Bot team (a chief of staff plus email, bills and marketing bots) with three simple prompts.
- [The New Hermes Desktop App Is Here (9 Features Worth Knowing)](https://www.youtube.com/watch?v=gmvmOC8bvGk): Percy Kintu | AI Made Simple, Dec 4. Hands-on tour of the Hermes 1.0.0 Desktop App: layouts, chatting with agents, connections and skills, settings, and where Hermes runs.
- [Getting started with dots](https://www.youtube.com/watch?v=HyOg_PdrvGg): OpenAI, Dec 4. How to set up and personalize a ChatGPT dot, connect email and calendar, and hand off a first task.
- [The Latency Budget - 3 Agent Patterns](https://www.youtube.com/watch?v=ggIiousIwMo): Sam Witteveen, Dec 4. Builds three agent patterns around an agent's latency budget, showing how faster inference changes what fits in that budget.
- [Give Me 11 Minutes, You'll Finally Understand AI Agents & Skills](https://www.youtube.com/watch?v=Pbn-i8GBU2E): Grace Leung, Dec 4. Explains AI agents and skills and shows how to build your first skill in 3 steps and when to add a custom agent, no coding required.
- [How I Automate Facebook Ads With Claude AI](https://www.youtube.com/watch?v=mQ0WB1lDc74): Julian Goldie SEO, Dec 4. How to automate Facebook ads with Claude via the official Meta connector: connector setup, safety approvals, pixel and conversion tracking, and ad copy.

### MCP and tools

- [MCP Events in 4 Minutes](https://www.youtube.com/watch?v=7EHMfmz3dUs): Developers Digest, Dec 24. Explains MCP Events, which let a server wake an AI agent when something happens, how to turn it on in Claude Code, and the security catch.
- [I Gave Claude Code the Live Web (It Was Guessing)](https://www.youtube.com/watch?v=hPV5e8K2f0k): Creator Magic, Dec 23. How to give Claude Code live web search and scraping by connecting the Oxylabs Web API over MCP, with the agent skill setup and tests on listings and prices.
- [Claude Code + Blender: The Future of 3D Design? Real Construction Plans!](https://www.youtube.com/watch?v=duPfG8C9B-c): DIY Smart Code, Dec 12. How to connect Claude to Blender with the official Blender MCP server: install the add-on, connect with one setup prompt, and build 3D models.
- [Nano Banana 3 Is Insane: Layers, 8K, SVG, Fonts](https://www.youtube.com/watch?v=KMWCwsnSCQ0): Creator Magic, Dec 9. Builds a Nano Banana 3 workflow through the Zapier MCP in Claude that splits a picture into layers and runs precise edits.
- [You’re Only Using 10% of Your Gemini Plan](https://www.youtube.com/watch?v=p8z7mUx4uck): Mark Kashef, Dec 8. Connects Google Colab MCP inside T3 Code and walks through six cloud GPU workflows with timings, prompts and compute costs.
- [Here’s How I Use Higgsfield MCP Inside GPT-6 Astra](https://www.youtube.com/watch?v=1Zq4axKcuKQ): Julian Goldie SEO, Dec 4. How to connect Higgsfield MCP inside GPT-6 Astra in four setup steps so the agent directs video generation.
- [This Is the BEST Feature in Your Gemini Plan](https://www.youtube.com/watch?v=nOk4XbwZvwE): Mark Kashef, Dec 4. How to use the Google Colab Compute Units bundled with paid Gemini plans by connecting the Colab MCP to an AI desktop app to offload heavy jobs from chat.

### Local models and fine-tuning

- [A Laptop Model Drove a Robot Arm, Until I Reworded One Sentence (Datum-4B)](https://www.youtube.com/watch?v=TqS80mQzRaU): Prompt Engineer 48, Dec 25. Setup and test of Datum-4B, a small robot-control model, on a laptop GPU in simulation.
- [Neutrino-2 4.8GB: I Tested FREE Local Setup - Worth It?](https://www.youtube.com/watch?v=kpCbyQ9paB4): Mervin Praison, Dec 25. Offline local setup and test of Neutrino-2 on a Mac, including the coding agent, benchmarks and catches.
- [Google MedGemma 2 Just Got Better! 😱](https://www.youtube.com/watch?v=-69q7MC_LZU): Julian Goldie SEO, Dec 24. Walkthrough of Google MedGemma 2: what is new, which size fits your hardware, running it on a phone or laptop, and how to try it safely.
- [NVIDIA Dory 2.0 4B: I Tested Local Setup (1 Catch)](https://www.youtube.com/watch?v=Dehb3FJO26g): Mervin Praison, Dec 24. Local setup test of NVIDIA Nemotron Dory 2.0 4B, with the speed catch and memory, quantization and license fixes.
- [Recurva Made My Local AI Do Something CRAZY (49% to 82%)](https://www.youtube.com/watch?v=7M56WICOKoY): Prompt Engineer 48, Dec 23. Hands-on test of Recurva, a Python framework for nested self-improvement loops, run locally with a 4-bit Gemma model and scored on fresh questions.
- [Google's Tiny Medical AI Understands Images and Clinical Text - Completely Offline!](https://www.youtube.com/watch?v=n8TlR5bZ51U): Prompt Engineer 48, Dec 21. How to build a local multimodal medical search app with EmbeddingGemma for Biomedicine, FastAPI and FAISS, running offline on an 8 GB laptop GPU.
- [You Can Run a 250GB AI Model on a 24GB GPU (Magnitude & llama.cpp)](https://www.youtube.com/watch?v=yZVJL5sxkXk): Better Stack, Dec 21. How to run local AI models too big for RAM by streaming from SSD with Magnitude and llama.cpp, tested with a 250 GB model on one RTX 4090 and a 70 GB model on an old Dell with no GPU.
- [Run 180B Local AI + Claude Code FREE Off SSD (Setup)](https://www.youtube.com/watch?v=NUwvGA90UdQ): Mervin Praison, Dec 21. Configure Magnitude SSD streaming, memory limits and local Claude Code inference on an NVIDIA DGX Spark.
- [NVIDIA SceneFields: Tiny 12M AI Gives Robots Depth Vision](https://www.youtube.com/watch?v=HZWW0HgQp3o): Prompt Engineer 48, Dec 21. Run stereo depth estimation in WSL2 on an RTX 4060 and compare results with OpenCV.
- [Cohere Transcribe 2](https://www.youtube.com/watch?v=xS8Ff7uLJTE): Sam Witteveen, Dec 20. How to run Cohere Transcribe 2 Nano (450M) locally on a Mac with MLX Audio, when to use the bigger 2B model on a GPU, and where both trail other transcription models.
- [Antigravity Agent OS is 100% Offline + Local!](https://www.youtube.com/watch?v=Rha0oEFuZv4): Julian Goldie SEO, Dec 20. How to run AI agents locally and offline with Google Antigravity, Ollama and Gemma 4, with approval gates, an offline voice assistant, a kill switch, the RAM catch and setup steps.
- [NVIDIA Nemotron 3.5 Decision Ollama Setup: Free Local AI vs Google?](https://www.youtube.com/watch?v=orw_feTb_Yo): Mervin Praison, Dec 17. Step-by-step Ollama setup for NVIDIA Nemotron 3.5 Decision 8B: pull, run from the terminal, and call the local API.
- [Loyal 6GB Setup: FREE Local AI - Stop Paying Cloud?](https://www.youtube.com/watch?v=Kuahg9h0DK4): Mervin Praison, Dec 17. Step-by-step local setup of the Loyal 6GB compressed model in 3 commands, with catches to check before installing.
- [How I Fine-Tune Open-Weight Models (My full workflow)](https://www.youtube.com/watch?v=NcqrqO_AvHs): Ras Mic, Dec 16. Full workflow for fine-tuning open-weight models.
- [Your Google Plan Let's You Run Uncensored AI, Here's How (FREE GPUs)](https://www.youtube.com/watch?v=gWvH8c5mAkU): lustoykov, Dec 15. Where to find the free Google Colab GPUs included in Google AI plans and how to use them.
- [I Built a Free Local AI for Data Analysis](https://www.youtube.com/watch?v=dyuctqKqy74): Thu Vu, Dec 13. How to use local AI for data analysis with Qwen 4, Ollama and OpenCode.
- [FREE Ollama AI Website Chatbot: It Got This Wrong](https://www.youtube.com/watch?v=3MEyfCN0rmA): Mervin Praison, Dec 12. Full setup for a free website chatbot with Ollama and LangBot: install, pull a model, teach it business facts, and embed it.
- [How to Build a Local AI Data Analyst (Ollama + Qwen4 + OpenCode)](https://www.youtube.com/watch?v=LszVq4fnXSA): Thu Vu, Dec 11. How to build a local AI data analyst with Ollama, Qwen 4 and OpenCode so sensitive data stays offline.
- [Ollama + Qwen 4 Is a Really Good AI You Can Run for Free](https://www.youtube.com/watch?v=7zcfc0TbCj8): Leon van Zyl, Dec 10. Beginner Ollama tutorial for running Qwen 4 locally: hardware, setup, and speed tips like context length, a custom Modelfile and reasoning effort.
- [My New Default Local Coder (Opus+Qwen4-35B-A3B) is CRAZY!](https://www.youtube.com/watch?v=82fUvn4OwKY): AICodeKing, Dec 10. Sets up the open-weight Qwen4-35B-A3B locally with Ollama in PandaCode's Local Models feature and walks through the sandbox and composer.
- [Local AI: 32 Concepts That Put You Ahead of 95% of People](https://www.youtube.com/watch?v=EFBZtInCA-A): lustoykov, Dec 9. Explains 32 local AI concepts across the model, quantization, hardware, software, inference and fine-tuning.
- [Msty Nexus Training | Fine-Tune Your Local Models](https://www.youtube.com/watch?v=KBrPhje0poU): Msty AI, Dec 9. Walkthrough of fine-tuning a local model in Msty Nexus: add a dataset, run the fine-tune, and compare with the original model.
- [How to Fine-Tune Qwen 4 Step by Step (Nvidia B300): Real Results](https://www.youtube.com/watch?v=VC47BpF_GM4): Mervin Praison, Dec 8. Step-by-step fine-tuning of Qwen 4 on an NVIDIA B300, with real GPU-hour costs and results.
- [Local AI In 19 Minutes](https://www.youtube.com/watch?v=evmxl4KGqbY): Tina Huang, Dec 7. Step-by-step guide to running and building with local AI models.
- [Local AI Memory (build with me)](https://www.youtube.com/watch?v=nPeqb7so9L4): Tina Huang, Dec 5. Build-along for a local AI memory system running on a Raspberry Pi.

### App builders

- [Gemini Helium: Build & Automate Anything](https://www.youtube.com/watch?v=dr5WYs3FFxM): Julian Goldie SEO, Dec 25. Three Gemini Helium build prompts, how to stress-test the results, and two tips to avoid redos.
- [I FINALLY Tried Spawn With GPT-6.3 Astra... Here's What I Learnt](https://www.youtube.com/watch?v=_uQxSZP6bRs): Chong-U - AI Oriented Dev, Dec 25. Shows a 5-step workflow for building games in Spawn with GPT-6.3 Astra, from premise and mockups through greybox, tech art, sound and multiplayer.
- [Google AI Studio Just Got WILD Updates! 🔥](https://www.youtube.com/watch?v=3v5newsBK1Y): Julian Goldie SEO, Dec 25. How to use Gemini Helium in Google AI Studio, including the thinking level setting and API tips.
- [10 Free GitHub Repos That Turn Claude Opus 5.6 Into an AI Game Developer](https://www.youtube.com/watch?v=jhTZsISyda8): ManuAGI - AutoGPT Tutorials, Dec 25. Step-by-step build of a 3D racing game with Claude Code and Claude Opus 5.6 using 10 free GitHub repos.
- [NEW Claude Opus 5.6 Games Are INSANE! 🤯](https://www.youtube.com/watch?v=J_Wv0Pe47uE): Julian Goldie SEO, Dec 24. Shows Claude Opus 5.6 building a 3D browser game from a short prompt, with the prompt shared to copy.
- [Google AI Studio Just Got New Updates!](https://www.youtube.com/watch?v=Mbd4RsDqYZs): Julian Goldie SEO, Dec 23. Tour of new Google AI Studio updates: publishing up to 10 free apps, the built-in Firestore database viewer and published app analytics.
- [You Won't Believe the Games ChatGPT Can Make Now](https://www.youtube.com/watch?v=8DG_aIUcSoU): Skill Leap AI, Dec 23. Full tutorial on making games with ChatGPT, showing 11 games built with GPT 6.3 Astra in ChatGPT Codex, the prompts used and how long each build took.
- [Claude Opus 5.6 Built An EPIC Sword-Fighting RPG Game With Unreal Engine 5.9](https://www.youtube.com/watch?v=iQa8v1BJ8q8): Chong-U - AI Oriented Dev, Dec 23. Step-by-step build of a sword-fighting RPG in Unreal Engine 5.9 with Claude Opus 5.6 and Claude Code, from premise and mockups through Higgsfield MCP assets, greybox, vertical slice and tech art.
- [Opus 5.6 Is the New King of Gaming](https://www.youtube.com/watch?v=YNuOOYPGtAg): Ray Fernando, Dec 23. How to prompt Opus 5.6 in Claude Code to build a game from a full idea, including effort and Ultra mode settings, asset connectors and cost.
- [Claude Website Agent is WILD! 🔥](https://www.youtube.com/watch?v=uzb9pr2j3cc): Julian Goldie SEO, Dec 23. Shows a Claude website agent, run through Claude Code, that turns business details into a walkable 3D website, with the exact prompts to copy.
- [Build Your Own Business Booking System](https://www.youtube.com/watch?v=0AAU96RcXNA): Lovable, Dec 22. Lovable tutorial for building a business booking system: write the business plan first, then build staff check-in and booking flows.
- [How i Built a 3-Agent Business App in Minutes with EnterPro](https://www.youtube.com/watch?v=LQkC1YUd5GY): The Metaverse Guy, Dec 22. Walks through building a small business app in EnterPro with three agents for customer inquiries, lead qualification, and task management.
- [I Built & Shipped a Full Game in 12 Hours With Gemini Helium](https://www.youtube.com/watch?v=ii_gprQCp2c): Chong-U - AI Oriented Dev, Dec 21. Step-by-step workflow for building and shipping a game with Gemini Helium: premise, mockups, character and scene assets with Meshy and Blender, remixing mechanics, music, and shipping to web, PC, Mac, iOS and Android.
- [Google Dropped ABSOLUTE Game Changing Updates! 🤯](https://www.youtube.com/watch?v=FlTOHQMZibo): Julian Goldie SEO, Dec 21. How business owners can use Google's Stitch for web design, Gemini Agent for automated workflows and Stitch Loop for continuous improvement.
- [NEW Google AI Studio Update is ABSURD!](https://www.youtube.com/watch?v=yPNUGy_q8bw): Julian Goldie SEO, Dec 18. Walks through new Google AI Studio features (built-in analytics, live database viewer, publishing up to 10 live apps) by building a simple lead tracker app.
- [NEW Gemini Canvas Update is CRAZY!](https://www.youtube.com/watch?v=Ryyb47fsA7U): Julian Goldie SEO, Dec 18. Step-by-step use of the Gemini Canvas update to turn Google Sheets into interactive apps, dashboards and trackers with plain prompts.
- [GPT-6.3 Astra Persistent Mode Is A Game Changer For Building Unreal Games](https://www.youtube.com/watch?v=EUYag9gOvFU): Chong-U - AI Oriented Dev, Dec 18. Shows GPT-6.3 Astra Persistent mode for iterative game building: giving short feedback on what feels wrong rather than step-by-step orders, and letting it keep working across rounds.
- [NEW Stitch Update is CRAZY GOOD!](https://www.youtube.com/watch?v=AXddqo6h3x8): Julian Goldie SEO, Dec 17. Step-by-step look at Google Stitch: build multi-screen apps from one prompt, edit single components without breaking layouts, and rebrand a project.
- [GPT-6.3 Astra + Codex = Full SEMrush Clone In 10 Mins ($0.04)](https://www.youtube.com/watch?v=5WygZY275GE): Income stream surfers, Dec 17. How to build a local SEMrush/Ahrefs-style rank tracker with GPT-6.3 Astra in Codex connected to the DataForSEO API.
- [GPT-6.3 ASTRA Built My UNREAL Mech Game in 2 Days (Full Workflow)](https://www.youtube.com/watch?v=BjvgKNxYkUo): Chong-U - AI Oriented Dev, Dec 16. Full workflow for building an Unreal mech game with GPT-6.3 Astra using four prompt templates.
- [Decide What to Build Next With Bolt.new Using Your Customer Feedback](https://www.youtube.com/watch?v=pB__uAWqmLI): Bolt․new, Dec 12. Bolt.new tutorial on deciding what to build next from customer feedback: gather feedback, count people not messages, and find the blocking problem.
- [Migrate ANY Project to Replit](https://www.youtube.com/watch?v=Qv-dJO0n3YM): Replit, Dec 11. Repeatable playbook for migrating existing projects into Replit: ZIP, GitHub, secrets, integrations, security scans, domains and publishing.
- [How to Use Replit Missions: Turn Ambitious Goals into Outcomes](https://www.youtube.com/watch?v=wI-sYSBQP1k): Replit, Dec 11. How to set up and run a Replit Mission: define the outcome, agree the contract, track progress, and verify the result.
- [Build a Sale Page and a Week of Emails in Bolt.new That Sound Like Your Brand](https://www.youtube.com/watch?v=BD_ms-LDTRI): Bolt․new, Dec 11. Bolt.new workshop that builds a sale page, reservation form and a week of brand-voice emails and posts.
- [I Built & Shipped (ANOTHER) Unreal Game Using Gemini 4 Neon in 3 Days...](https://www.youtube.com/watch?v=3K_fHL6gmEU): Chong-U - AI Oriented Dev, Dec 10. Workflow for building an Unreal Engine game with Gemini 4 Neon using five prompt commands, from idea to release.
- [How to Build an AI App with ChatGPT (Vibe Coding Tutorial)](https://www.youtube.com/watch?v=5KWimZU7qVg): AI Master, Dec 10. Vibe coding tutorial that builds a meeting transcription app with ChatGPT and a transcription API without writing code.
- [Turn the Work You Do by Hand Into Software With Bolt.new](https://www.youtube.com/watch?v=GW7DfWKWMz0): Bolt․new, Dec 9. Bolt.new tutorial on turning manual business work into simple software (Tech category, AI app builder).
- [Find Out If Your App Is Working With Bolt.new by Tracking the Five Numbers That Matter](https://www.youtube.com/watch?v=j08n55D6H2o): Bolt․new, Dec 5. Bolt.new tutorial on tracking five key numbers from your app's data to see where users drop off.
- [Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](https://www.youtube.com/watch?v=tivikEpFTIY): OpenAI, Dec 4. Builds a first app with ChatGPT Sites, with the tip to ask ChatGPT for three layouts before it starts building.

### AI for productivity and Office

- [This NEW Google Workspace Update Is CRAZY!](https://www.youtube.com/watch?v=gjT2QYnp8co): Julian Goldie SEO, Dec 24. Explains Google's agentic Workspace update, Gemini Agent and Google minis, and how to automate work inside Google Chat and Docs.
- [Google Just Made Switching to Gemini WAY Easier!](https://www.youtube.com/watch?v=4puPwGW0buU): Julian Goldie SEO, Dec 24. Step-by-step guide to moving AI memory and chat history from ChatGPT or Claude into Gemini, including the privacy check before uploading.
- [New Gemini Updates are CRAZY! 🤯](https://www.youtube.com/watch?v=9POa9TIKZ3I): Julian Goldie SEO, Dec 24. How to import memory and old chat history into Gemini, with a privacy warning, plus the new Helium model and agents.
- [New in Claude](https://www.youtube.com/watch?v=qkh8nvU3LUw): The Next New Thing, Dec 23. Walkthrough of eight new Claude features, including phone widgets, voice dictation, artifacts, voice mode tasks and Claude Duet, with a shared prompt for a custom Gmail desktop app.
- [He runs Copilot at Microsoft. Here's how he actually uses it | Jacob Andreou (Microsoft)](https://www.youtube.com/watch?v=uXWFncEexBQ): How I AI, Dec 23. Microsoft's Copilot lead shows how he actually uses Copilot, why context matters more than raw model power at work, and how Copilot Code brings AI coding to non-developers.
- [NEW Google Gemini Update is WILD!](https://www.youtube.com/watch?v=k949XbrUiu8): Julian Goldie SEO, Dec 23. Step-by-step guide to importing memories and chat history from ChatGPT or Claude into Google Gemini, with warnings about missing data and privacy.
- [How to Use Gemini Notebook in 7 Minutes](https://www.youtube.com/watch?v=08qAxcXDkAA): The AI Advantage, Dec 22. Shows how to use Gemini Notebook: set up a notebook, ask questions, check answers against sources, and turn research into podcasts and videos.
- [Stop Sending PDFs! Use Gemini to Build an Interactive Site](https://www.youtube.com/watch?v=9Uwh_yCH4E8): Simpletivity with Scott Friesen, Dec 22. Shows how to use Gemini Notebook to turn a source and a prompt into an interactive one-page site or quiz instead of sending a PDF.
- [NEW Claude Update is ABSURD! (FREE)](https://www.youtube.com/watch?v=cb4iibh0uOA): Julian Goldie SEO, Dec 22. Shows how to set up Claude Quick Write to dictate and generate text inside other apps.
- [Make f*ck you money with Claude Opus 5.6 + free GitHub repos](https://www.youtube.com/watch?v=HbR0VF11gMg): Corey Ganim, Dec 21. Method for using Claude Opus 5.6 to turn a free GitHub repo into a sellable offer in under an hour, with the exact prompts, costs, landing page, sample ads and outreach scripts.
- [I Passed the Claude Certified Architect Exam (Here's What You Need to Know)](https://www.youtube.com/watch?v=vmIRKqOxa2w): Mansel Scheffel, Dec 21. How to prepare for the Claude Certified Architect exam: eligibility, Architect vs Developer, reading the exam guides, the 5 principles of AI system design, and using Claude to turn exam guides into practice tests.
- [Gemini Notebook Just Got HUGE Upgrades!](https://www.youtube.com/watch?v=xdJhZYWtREY): Julian Goldie SEO, Dec 21. How to use Gemini Notebook (formerly NotebookLM) agentic chat and cloud computer to build Word, PDF, PowerPoint and Excel files from your sources, with 6 copy-ready setups.
- [ChatGPT Just Got a MASSIVE Upgrade! 🤯](https://www.youtube.com/watch?v=HMBaXFue3js): Julian Goldie SEO, Dec 21. How to use the ChatGPT update that merges chat and work: instant reasoning, the built-in browser and file creation.
- [This NEW Perplexity Computer Update is CRAZY! 🔥](https://www.youtube.com/watch?v=QMn6TouRN4Q): Julian Goldie SEO, Dec 20. How to edit AI-generated Word and Markdown documents directly in Google Docs with Perplexity Computer's new integration, sync changes and switch between saved drafts.
- [NEW OpenAI Updates are ABSURD! 😱](https://www.youtube.com/watch?v=tGEtJUhiGDA): Julian Goldie SEO, Dec 20. How to use ChatGPT's merged chat and work tab and thinking slider, with exact prompts for landing pages and slides, plus the shared usage limit catch.
- [ChatGPT Skydive Tutorial for Beginners](https://www.youtube.com/watch?v=n6xVNRmRofw): Kevin Stratvert, Dec 18. Demonstrates Excel charts, PowerPoint assistance and taking back control on Mac.
- [NEW Claude Jarvis Mode is WILD! 🤯](https://www.youtube.com/watch?v=gl5x4sCIV2g): Julian Goldie SEO, Dec 18. Explains Claude voice 'Jarvis mode', how to switch it on, and six small-business jobs to hand it, such as a morning brief, call recap and proposal.
- [Access your dot on Apple Watch](https://www.youtube.com/watch?v=c0lNaI0BaUM): OpenAI, Dec 17. How to reach your ChatGPT dot from Apple Watch by updating the iPhone app and adding a watch face shortcut.
- [NEW Claude Update is Absolutely WILD!](https://www.youtube.com/watch?v=uYCjavqJ6-E): Julian Goldie SEO, Dec 17. Step-by-step setup of Claude's widget update to build custom home screen widgets from text prompts and pull in app data.
- [How to Use Canva Cora AI - Tutorial for Beginners](https://www.youtube.com/watch?v=clO4rbIsl7Q): Kevin Stratvert, Dec 17. Beginner tutorial for Canva Cora AI: finding it, writing design prompts, and making presentations, social posts and quizzes.
- [How to Use ChatGPT Projects](https://www.youtube.com/watch?v=zRtpsKzt5mc): Kevin Stratvert, Dec 17. Beginner tutorial on ChatGPT Projects: create a project, add files and instructions, manage project memory and share it.
- [Claude's New Projects Upgrade in 3 Mins](https://www.youtube.com/watch?v=kURrLTACMzk): I versus AI, Dec 16. Sets up a new Claude Project and walks through the coordinator, cloud threads, shared memory, context tab and settings.
- [How to Manage Email with AI (Gmail, Outlook, Apple)](https://www.youtube.com/watch?v=WY6oZBOjsg8): Simpletivity with Scott Friesen, Dec 15. How to manage email with AI in Gmail, Outlook and Apple Mail using SaneBox AI features.
- [How to use the NEW Copilot Workspaces - Full Tutorial (Formerly Copilot Notebooks)](https://www.youtube.com/watch?v=UIlCHSW_ii8): Mike Tholfsen, Dec 14. Full tutorial on Microsoft Copilot Workspaces (formerly Copilot Notebooks).
- [15 Mind Blowing Ways to Use Claude in 2027](https://www.youtube.com/watch?v=8ccw0DznyRQ): Nate Herk | AI Automation, Dec 13. 15 real ways people use Claude, each with what they did and the exact prompt to try it.
- [Claude Can Help Run Your Business in 31 Ways!](https://www.youtube.com/watch?v=YkYr3hC7QO4): Julian Goldie SEO, Dec 11. 31 business jobs Claude can do, and how Claude skills turn each job into one line.
- [How to Use Gemini 4 Neon: Full Tutorial](https://www.youtube.com/watch?v=Ov1u-C2TuF4): Skill Leap AI, Dec 11. Step-by-step tutorial on using Gemini 4 Neon, including choosing it in the model picker, with every prompt used.
- [Claude Apps Tutorial: How to Build an App with Claude (No Code)](https://www.youtube.com/watch?v=7J8pd9QiiCA): AI Master, Dec 11. Tutorial on turning Claude artifacts into installable desktop apps with no code, building five examples.
- [3 Brand New Claude Features - Explore, Profiles, and Apps](https://www.youtube.com/watch?v=xOf5t-UPcmQ): Futurepedia, Dec 11. How to use Claude's Explore page for artifacts, Claude profiles, and installing an artifact as a desktop app.
- [Claude’s New Projects Will Truly Change How You Work](https://www.youtube.com/watch?v=7xobCdCPdlU): Ben AI, Dec 11. Explains and sets up the new Claude Projects, where one manager agent runs chats, remembers feedback and runs scheduled tasks.
- [Stop Watching Tutorials - Build These 5 Projects to 10x Your Claude Setup](https://www.youtube.com/watch?v=OopVmTQMh_s): Austin Marchese, Dec 11. Five Claude Projects to build: your own feed, a board of advisors, a searchable knowledge base, Ask Person, and a chief of staff.
- [How to Lock Copilot Chat to ONLY use the Study and Learn agent](https://www.youtube.com/watch?v=DkzzrEtHmDc): Mike Tholfsen, Dec 10. Step-by-step tutorial for IT admins to lock Microsoft Copilot Chat to the Study and Learn agent for students.
- [Anthropic Just Dropped 6 MASSIVE Features (Master them in 20 minutes)](https://www.youtube.com/watch?v=s5QNBNHzFEw): Ben AI, Dec 9. How to use six new Claude features: turning artifacts into AI-powered apps, editing instructions and memory from the side panel, running a project through one manager agent, skills inside connectors, and themes.
- [How to Build a 1 Person Business with Antigravity + Gemini 4 Neon](https://www.youtube.com/watch?v=WZnqMpdHEL0): Sabrina Ramonov 🍄, Dec 8. How to use Antigravity with Gemini 4 Neon to write scripts, design carousels, and caption shorts for a week of content.
- [I Let AI Plan My Week From My 400-Task Backlog](https://www.youtube.com/watch?v=inS3Cp6jHQM): Simpletivity with Scott Friesen, Dec 8. How to use Amplenote's AI Plan Builder to prioritize projects and schedule tasks from a large backlog.
- [How I Actually Use Copilot to Do Real Work](https://www.youtube.com/watch?v=PxXEfwIa73Y): Lisa Crosbie, Dec 7. Shows a real Copilot workflow end to end: notes from a keynote, organizing screenshots, and producing a finished summary.
- [Claude Artifacts Tutorial: How to Use Claude Artifacts (Beginner to Pro)](https://www.youtube.com/watch?v=Bn8KTbHqeXY): AI Master, Dec 6. Beginner-to-pro tutorial on Claude Artifacts for turning answers into tools, boards, sheets, dashboards and docs.
- [Claude Projects 2.0 Just Changed Again (Master It in 19 Minutes)](https://www.youtube.com/watch?v=zG8LaUrgQHY): Mansel Scheffel, Dec 4. Sets up Claude Projects 2.0 from scratch: one project per business area, context, instructions and memory, coordinator threads, thread commands, and scheduled tasks.
- [How to Use Microsoft Copilot in Outlook - 2027 Tutorial for Beginners](https://www.youtube.com/watch?v=_TPnQwieQfE): Kevin Stratvert, Dec 4. Step-by-step beginner tutorial for Microsoft 365 Copilot in Outlook, including how Work IQ uses context from email, meetings, Teams and documents.

### Image, video, voice and 3D

- [NEW Claude Code Video Automation is INSANE! 🤯](https://www.youtube.com/watch?v=ZlYgOMaNgdY): Julian Goldie SEO, Dec 25. Step-by-step Claude Code video automation, from research and script through voice, scenes, rendering and thumbnails.
- [I Turned My Story Into an Anime With ChatGPT and Kling 4.5](https://www.youtube.com/watch?v=M1sN1LaIzY8): Prompt Engineer 48, Dec 25. Step-by-step method to turn a story into an anime with ChatGPT and Kling 4.5, with the exact prompts and character sheets.
- [Claude 3D Builds: From One Prompt to a File You Can Print](https://www.youtube.com/watch?v=I6IxX7OKfP0): Eric Tech, Dec 25. How to use Claude 3D Builds to turn a description into a printable 3D design, including changing parts and reading the stress test.
- [ChatGPT vs Claude: The Best AI Model for 2027 (Tested)](https://www.youtube.com/watch?v=iIEtcGn3NZU): Prompt Engineer 48, Dec 25. Compares ChatGPT and Claude on creative builds and shows how to add Higgsfield in each.
- [Cinetic v3 Is CRAZY: One-Line Brief to Launch Film With an AI Coding Agent](https://www.youtube.com/watch?v=FNEiD5c4Nlw): Prompt Engineer 48, Dec 24. Demo of Cinetic v3, an open-source motion graphics skill for AI coding agents, turning a one-line brief into a launch film.
- [Claude + Instagram Automation Changes EVERYTHING!](https://www.youtube.com/watch?v=eZw2rCcf_lA): Julian Goldie SEO, Dec 24. Eight-step workflow for turning one idea into an Instagram carousel with Claude Code and Blotato, plus hook rules and setup.
- [Sculta is WILD: Claude Turns Words Into Real 3D Models (No GPU)](https://www.youtube.com/watch?v=GbaO75a-FDQ): Prompt Engineer 48, Dec 24. Hands-on test of Sculta, which lets Claude Code build checked 3D CAD models from a short script without a GPU.
- [Local AI video generation with Minimax-H3](https://www.youtube.com/watch?v=WwUz2R89wIk): No place like localhost, Dec 24. Walkthrough of local AI video generation with Minimax-H3, from downloading the model through iterated clips.
- [Ultimate Nano Banana 3 Tutorial: How to Use Gemini’s AI Image Generator](https://www.youtube.com/watch?v=Sah3evnmet0): AI Master, Dec 24. Step-by-step tutorial on Nano Banana 3, Gemini's AI image editor, including custom styles, exact colors and fonts, transparent backgrounds, layers and upscaling.
- [HY World 3 Is WILD, But You Can't Run It Yet (So I Built a 3D World)](https://www.youtube.com/watch?v=motQ5cuDEc4): Prompt Engineer 48, Dec 24. Checks what of Tencent HY World 3 is actually available, then builds a walkable 3D world from one panorama on an 8 GB laptop GPU.
- [Claude Video Agent Makes Faceless Videos From One Line! 🤯](https://www.youtube.com/watch?v=w_XBcqNUfys): Julian Goldie SEO, Dec 23. Shows a Claude Video Agent that turns one line of text into faceless videos, covering scene planning, voice, pictures, caption timing, quality checks and single-scene edits.
- [I Gave Claude 10 GitHub Repos - Now It Animates Like a Pro](https://www.youtube.com/watch?v=7mKad3CVXTk): ManuAGI - AutoGPT Tutorials, Dec 23. Tutorial for making a full AI anime movie with code using 10 free open-source tools and Claude Code or Google Antigravity.
- [I Made Vox-Style Motion Graphics With Claude](https://www.youtube.com/watch?v=dqzHH32acDM): Sharbel A., Dec 23. Step-by-step workflow for making Vox-style motion graphics with Claude and Higgsfield: connect the tools, pick a topic, write the script first and let it build.
- [KIMODO QWEN: "Success" But My 3D Knight Was FROZEN?! INSANE Fix (8GB Laptop Test)](https://www.youtube.com/watch?v=7dGNP-nEDfI): Prompt Engineer 48, Dec 23. Diagnoses why a Kimodo Qwen text-to-motion run reported success while the 3D knight stayed frozen (bone names) and shows the bone map fix on an 8 GB laptop.
- [How to Create AI Videos From Start to Finish with Dreamina AI using Seedance 2.6, Nano Banana 3](https://www.youtube.com/watch?v=QS_yKY70KHs): The Metaverse Guy, Dec 23. Start-to-finish workflow for creating AI videos in Dreamina AI with Seedance 2.6 and Nano Banana 3, from images and visual references to cinematic videos.
- [Claude Video Agent is SCARY GOOD! 😱](https://www.youtube.com/watch?v=0ZAvLoJQeuE): Julian Goldie SEO, Dec 23. Demo of a Claude Video Agent that turns one line into a finished video: Claude Opus 5.6 writes the script and scenes as code, five crew agents handle each step, and HyperFrames renders the file.
- [Tencent’s Hy World 3 Lets You Build Your OWN 3D Worlds!](https://www.youtube.com/watch?v=BNoODbx9pzY): Julian Goldie SEO, Dec 23. How to use Tencent's Hy World 3 to turn text or an image into an editable 3D world, including moving single objects and what to check on a first test.
- [NEW Claude 3D Builds is INSANE! 🤯](https://www.youtube.com/watch?v=s-Ngc3qFT4o): Julian Goldie SEO, Dec 23. Shows Claude 3D Builds turning a plain message into exportable 3D designs, and a step-by-step 3D showroom built with Claude Code.
- [Claude Ad Agent is SCARY GOOD! 😱](https://www.youtube.com/watch?v=tT5-oK5pc7Q): Julian Goldie SEO, Dec 23. Demo of a Claude Ad Agent that turns one product photo into three ads (star, story and offer), with a checker that turns bad ads down and edit, resize and export steps.
- [How to Make AI UGC Ads from Product Photos (Video Ad Maker by Photoroom)](https://www.youtube.com/watch?v=zdvpLbbMGwU): AI Master, Dec 22. Shows how to make short AI UGC ads from product photos in Photoroom Video Ad Maker, including preset characters, virtual try-on, and Photoroom MCP in Claude.
- [Make Realistic AI Movies Starring YOU (Step by Step)](https://www.youtube.com/watch?v=eak2YSmsyX4): AI Andy, Dec 22. Step-by-step workflow to star in an AI movie: build a character and voice from your photos, turn a rough idea into a shot list in ChatGPT, generate scenes in Muse Video 2 on Higgsfield, match the character across scenes, and edit the best takes.
- [Google Antigravity Voice Studio Is Absolutely INSANE! 🤯](https://www.youtube.com/watch?v=F2wbIz8bAYM): Julian Goldie SEO, Dec 22. Steps to build a Voice Studio and Content Studio in Antigravity voice mode so one idea becomes a carousel, short, post, ads, and voiceover.
- [Opus 5.6 Made a Real AI Commercial (Full Workflow)](https://www.youtube.com/watch?v=wH5YwjGf090): Prompt Engineer 48, Dec 22. Full workflow where Claude Opus 5.6 plans, prompts, checks, and edits a commercial and Muse Video 2 generates the shots, including Higgsfield MCP setup.
- [Google Antigravity 3D Shorts Are Absolutely INSANE! 🤯](https://www.youtube.com/watch?v=xgwqfL95rHU): Julian Goldie SEO, Dec 22. Shows how to make 3D vertical shorts in Google Antigravity on the free plan, including the render setup and a safe-zone check.
- [Grok Bot Just Got HUGE Voice Upgrades! 🔥](https://www.youtube.com/watch?v=3-3NW0udf9c): Julian Goldie SEO, Dec 22. Four-step setup for having Grok Bot and Claude Code turn agent reports into spoken briefings with character voices.
- [Google GNM Is CRAZY Good at 3D Faces... Then I Gave It a Cat](https://www.youtube.com/watch?v=7G7f4Sc4A7g): Prompt Engineer 48, Dec 21. How to run Google's open-source GNM 3D face model locally to turn a photo into an animatable 3D head, using Google's demos and example scripts.
- [Claude Code + VoiceStudio Sounds Scary GOOD!](https://www.youtube.com/watch?v=GXQarHbFd9k): Julian Goldie SEO, Dec 21. Setup of Voice Studio with Claude Code over MCP to clone a voice from 20 seconds of audio, turn a blog post into an audiobook and dub videos into other languages locally.
- [Hermes Agent + Kimi K3.1 Is WILD! 🤯](https://www.youtube.com/watch?v=56SEgp7dTAo): Julian Goldie SEO, Dec 21. Three Hermes Agent skills inside Agent OS for making animated ads: a cartoon studio, a consistent mascot, and a robot that posts a new reel every morning.
- [New Gemini Notebook Update is a GAME CHANGER!](https://www.youtube.com/watch?v=mtX7plvZr3Y): Julian Goldie SEO, Dec 21. How to use Gemini Notebook's immersive audio update to turn notes and docs into multi-host radio shows, briefings and podcasts, with prompts and strategies.
- [Gemini Omni 1.2 Flash + Claude Is ABSURD!](https://www.youtube.com/watch?v=eCX0G5VJbR0): Julian Goldie SEO, Dec 21. How to make a 15-second ad with music, voices and brand name from one typed paragraph using Gemini Omni 1.2 Flash and Claude, and edit an ad by typing one sentence.
- [THIS Google Flow Update Is INSANE!](https://www.youtube.com/watch?v=cvTnP3kjf7o): Julian Goldie SEO, Dec 21. Step-by-step setup for turning one photo and one prompt into a 60-second AI movie with Google Flow's Omni Flash 1.2, with three systems: founder film, product trailer and customer story.
- [Meta Muse Video 2 Just Dropped. Here's How to Make Money With It | Percy Kintu](https://www.youtube.com/watch?v=Z8VE8hZVdSU): Percy Kintu | AI Made Simple, Dec 20. Step-by-step use of Meta's Muse Video 2 with the Muse agent Remy to find local businesses and make five kinds of videos (mascot, real estate walkthrough, animated dish, UGC character, foreign-language ad), showing the prompts and follow-up changes.
- [Gemini Notebook Just Got NEW Updates!](https://www.youtube.com/watch?v=Xe7jBMJ7vHc): Julian Goldie SEO, Dec 20. How to use Gemini Notebook's immersive audio overviews to turn notes into shows with music and sound effects, with three copy-paste prompts and the beta catch.
- [Antigravity + Blender Is Absolutely WILD! 🔥](https://www.youtube.com/watch?v=o_KICNkIDA0): Julian Goldie SEO, Dec 20. How to have Google's Antigravity agent drive Blender to make 3D cinematic videos without learning Blender, with example builds like product spins, logo intros and fly-throughs.
- [I Fully Automated My Video Editing Using Claude AI (Full Walkthrough)](https://www.youtube.com/watch?v=Wx1-rpAErzc): AI Master, Dec 20. Full walkthrough of connecting Claude to Riverside over MCP and editing a raw talking-head recording by chat: cutting filler words, pauses and retakes, cleaning audio, adding hook, captions, branding and b-roll, then making and scheduling vertical clips.
- [This Is The Best Claude Video Editing Workflow (STEAL IT)](https://www.youtube.com/watch?v=euDzOjfTXKI): Sharbel A., Dec 20. Step-by-step build of a Claude Code video editing skill, how Claude edits a video, and the habit that makes the workflow work.
- [How to Automate AI Avatar Videos](https://www.youtube.com/watch?v=AZfThlO-oPE): Julian Goldie SEO, Dec 20. Three levels of automating AI avatar videos: default and digital-twin avatars, hooks and b-roll with AI editing in Remotion, and one-click videos through the HeyGen API and Agent OS.
- [Claude OS + Blotato = Social Media Automation](https://www.youtube.com/watch?v=yW-Lv1EIf08): Julian Goldie SEO, Dec 20. Workflow where Agent OS with Opus 5.5 and Blotato writes scripts, edits, posts to 9 platforms and tracks short videos, plus a comment-to-DM trick to turn views into leads.
- [I Made an AI Film From Grey Boxes (GPT 6.3 Astra + Seedance 2.6)](https://www.youtube.com/watch?v=zgj1w6870AU): Prompt Engineer 48, Dec 20. Method for planning a 15-second AI film as grey-box scenes in C++ with a coding agent (Codex on GPT 6.3 Astra), then rendering it with Seedance 2.6 through Higgsfield MCP.
- [This NEW Google Flow Update IS Crazy! 🤯](https://www.youtube.com/watch?v=PWkzzSVBcJ0): Julian Goldie SEO, Dec 19. How to use the Google Flow AI video agent to plan, generate, narrate and edit videos in one chat, keep scenes consistent, and edit single shots.
- [NEW Gemini 4 Helium Is INSANE! 🤯](https://www.youtube.com/watch?v=M1w7xsGn5t0): Julian Goldie SEO, Dec 19. Builds a Helium Studio on the Gemini 4 Helium API that turns one idea into a video script with storyboard, ads in three sizes with a claims check, and a 7-slide carousel.
- [NEW GPT-Live Update is WILD! 🤯](https://www.youtube.com/watch?v=RYCwDDIrJt4): Julian Goldie SEO, Dec 19. Wires GPT-Live 1.2 voice to a Jarvis-style dashboard so it can build a store page and ad scripts from voice, covering the wiring, limits and ten jobs to point it at.
- [NEW Open Source AI Video Studio Is INSANE! 🤯](https://www.youtube.com/watch?v=l2-ZplvaBAk): Julian Goldie SEO, Dec 18. Shows OrkasVideoStudio, a free open-source AI video studio run through a coding agent, from brief to finished videos, with a five-question check before publishing.
- [I Built a Faceless Channel That Edits Itself With Claude (Muse Video 2)](https://www.youtube.com/watch?v=GxenUklt84k): Prompt Engineer 48, Dec 17. Workflow for a faceless channel video using Muse Video 2 with Claude through the Higgsfield MCP connector, including a beginner prompt and fixing a failed scene.
- [GPT-6.3 Astra FINALLY Solved Video Editing...](https://www.youtube.com/watch?v=uKhoC9S5zMs): Riley Brown, Dec 17. How to edit videos with GPT-6.3 Astra in Codex: prompts, using old videos as templates, and having Astra review and fix its own edits.
- [ChatGPT Makes Videos Now?](https://www.youtube.com/watch?v=pK4otouZWrI): Skill Leap AI, Dec 17. How to make 3D animated videos with GPT-6.3 Astra in ChatGPT or Codex: required plan and settings, prompts, voiceover, and using Blender in the background.
- [How to make better 3D apps with Gemini and Nano Banana](https://www.youtube.com/watch?v=Qk0JZ5ca6oU): Google for Developers, Dec 17. Three ways to use Nano Banana with Gemini for 3D apps: draft a scene image first, generate custom textures, and feed improved screenshots back as a visual target.
- [Okay, GPT-6.3 Astra + Blender is Insane (Full Tutorial)](https://www.youtube.com/watch?v=G3bYKnQhsHY): Futurepedia, Dec 17. Full tutorial on making 3D animation with GPT-6.3 Astra in Codex driving Blender, including setup, time-saving tips and faster or cloud rendering.
- [AI Clipping Tutorial: How to Turn Long Videos Into Shorts with AI](https://www.youtube.com/watch?v=wb7XRRjLYnw): AI Master, Dec 17. How to turn a long video into Shorts with Klap: upload, review AI clips and virality scores, fix clips in the editor, then dubbing and auto-posting.
- [How To Start Making Cinematic AI Commercials In 2027 (FULL Guide)](https://www.youtube.com/watch?v=uzipPXd0Tug): Pat Simmons, Dec 16. Full guide to making cinematic AI commercials, with every prompt step by step and a shot library for references.
- [Build a Real-Time AI Avatar with Gemini 4 + LiveKit](https://www.youtube.com/watch?v=-bL153t2U1M): Prompt Engineering, Dec 16. How to build a real-time AI avatar with Gemini 4 Live and LiveKit: architecture, avatar tools, and deployment.
- [How to Make AI Videos with Claude (Step-by-Step Tutorial)](https://www.youtube.com/watch?v=nLa604CHPWo): Kevin Stratvert, Dec 16. Step-by-step beginner tutorial on making AI videos with Claude, including connecting Claude to Higgsfield.
- [How to Build Anything in Minecraft with Claude AI](https://www.youtube.com/watch?v=3XYXhCtIHtU): Kevin Stratvert, Dec 15. How to turn a text prompt or photo into a Minecraft Bedrock build with Claude AI and load it with a Structure Block (Tech category, AI tool).
- [How This AI Influencer Made $213k in 90 Days](https://www.youtube.com/watch?v=OBdj83WWOvM): Sabrina Ramonov 🍄, Dec 13. Step-by-step build of an AI influencer avatar with HeyGen, ChatGPT and Blotato using the MONKS method.
- [7 Claude Code Video Edits to Try in Blotato ContentSkills](https://www.youtube.com/watch?v=9moAOBeuWRk): Sabrina Ramonov 🍄, Dec 13. Seven Claude Code video edit styles in Blotato ContentSkills, each with the /edit command to run it.
- [Claude Makes Faceless Shorts Now (Forget Seedance)](https://www.youtube.com/watch?v=r0stDyNyM2E): AI Andy, Dec 13. Step-by-step method for making faceless videos with Claude writing the film in code: consistent characters, a style library, and custom styles.
- [MAGI-2 Tutorial: How to Make AI Videos for FREE (Seedance Alternative)](https://www.youtube.com/watch?v=3Gev0WsDcXo): AI Master, Dec 13. Tutorial on using the MAGI-2 video model from scratch, with exact prompts for six styles (anime, cinematic, product ad, social, VFX, 3D).
- [I Built a FREE AI Video Editor with Claude Code](https://www.youtube.com/watch?v=zRfuG9NG55Y): Sabrina Ramonov 🍄, Dec 11. Tutorial on editing videos with Claude Code and ContentSkills: faceless videos, raw footage to shorts, and copying a viral video's style.
- [New FREE local "Nanobanana" is here. 4K + precise editing](https://www.youtube.com/watch?v=UceVAUQfJmU): AI Search, Dec 10. Review and tutorial on installing and using Ideogram 4.6 in ComfyUI for free local image generation and editing.
- [How to Use Nano Banana 3](https://www.youtube.com/watch?v=RUnmuAvYsqM): Kevin Stratvert, Dec 9. Step-by-step guide to creating and editing images with Nano Banana 3 in Gemini: recolor objects, change text, remove objects, transparent images.
- [Forget Blender. ThreeJS + Claude Is The NEW AI Video Meta](https://www.youtube.com/watch?v=a23gfI0mVqw): Chase AI, Dec 9. Five-step workflow for directing AI video with Claude Code, Three.js and Higgsfield: shot list, grey box, references, prompt, render and fix.
- [Nano Banana 3 Just Changed Claude Web Design Forever](https://www.youtube.com/watch?v=7DuqiSJj5kA): Nate Herk | AI Automation, Dec 8. How to pair Nano Banana 3 with Claude Code and a Scrollcraft skill to build layered scroll websites, including connecting a Google AI Studio API key.
- [How I Turn My Articles Into Videos With AI (No Recording, No Editing)](https://www.youtube.com/watch?v=6da5serOgWs): Eduards Ruzga, Dec 7. Method for turning an article into a video with an AI agent: HTML/CSS page recreation, virtual camera, ElevenLabs narration, Playwright frame rendering and FFmpeg assembly.
- [The #1 Claude Video Editing Workflow Just Dropped](https://www.youtube.com/watch?v=EYzW3slyG24): Chase AI, Dec 7. Six-step workflow for editing videos with Claude Code: setup, rough cut, storyboard, edit and notes, sound design, final render.
- [Blender AI Modeling: How to Make 3D Models with AI (Full Tutorial)](https://www.youtube.com/watch?v=Y8z-wGKZL1k): AI Master, Dec 7. Full tutorial using Varco 3D's AI agent to generate separate props, refine geometry and materials, and bring the assets into Blender for a final scene.
- [FULL Higgsfield AI Course for Beginners in 2027! (Become a PRO!)](https://www.youtube.com/watch?v=0MJ-IJ7CZrE): AI Master, Dec 5. Full beginner course on Higgsfield AI, from a single image to a finished ad across its image, video and audio models.
- [AI Video Editing 1 Hour Course (+ how to make money with it)](https://www.youtube.com/watch?v=5C_l4yBFeq8): Nick Saraev, Dec 5. One-hour course on AI video editing, plus how to make money with it.
- [The Secret Workflow That Makes Claude a 3D Genius](https://www.youtube.com/watch?v=H5YzNSF2j0U): Chase AI, Dec 4. Six-step workflow for 3D work with Claude: concept gallery, parts file of real numbers, section-by-section Blender build by agents, blind checking agents, rented GPU render farm, web port.
- [How to Use Claude AI to Automate Content Creation (Step-by-Step Guide)](https://www.youtube.com/watch?v=Pv6fZ6Xc1tQ): AI Master, Dec 4. Step-by-step method to automate video content creation in Claude: a channel-aware project plus six stages from idea to publishing.

### Evals, verification and security

- [Hill Climbing in 5 Minutes](https://www.youtube.com/watch?v=5L4ZGiNUqcI): Developers Digest, Dec 25. Explains hill climbing, a loop where a script scores each change and keeps improvements, how to try it on your own project, and when the score misleads.
- [These Claude Skills Are Secretly Malware - Delete Them Now!](https://www.youtube.com/watch?v=eIv7XgyZaEc): Sharbel A., Dec 24. Explains malicious AI agent skills found on skills.sh and how to check Claude skills before using them.
- [THIS Is What Separates Great AI Agents From Bad Ones (Agent Experience)](https://www.youtube.com/watch?v=LUknbl8bMIQ): Cole Medin, Dec 21. How to evaluate AI agents on the whole conversation (agent experience) instead of single turns, using a skill you can give Claude Code or any agent.
- [Is Privacy Dead? (ChatGPT 6.3)](https://www.youtube.com/watch?v=_5TgDA_U_mg): Sabrina Ramonov 🍄, Dec 20. Tests viral claims about what GPT 6.3 Astra can infer from photos and audio, then walks through a 3-Step Privacy Shield you can set up in 2 minutes.
- [Gemini Neon Made Gemma 7x Faster on Its Own](https://www.youtube.com/watch?v=N5BlCkiw7HQ): Prompt Engineering, Dec 20. How a hill-climbing optimization loop differs from standard coding agent loops, shown with Gemini 4 Neon making local Gemma 4 inference over 7x faster, and when it helps (RAG, SQL, extraction, local LLM inference).
- [You're not getting it.. Rattle is an OS to make sure your AI writes good code!](https://www.youtube.com/watch?v=3zoYeQTMYRA): AICodeKing, Dec 20. Linux setup and walkthrough of Anthropic's Rattle language, where an AI agent must prove its code meets its contract: writing a function with its proof, why bad code gets rejected, and how a sloppy contract can let wrong behavior pass.
- [NEW Claude Code Eval Builder Changes EVERYTHING!](https://www.youtube.com/watch?v=BtytJ0IREmw): Julian Goldie SEO, Dec 19. How to use Claude Code's /eval-builder to turn old pull requests into a test of what /code-review catches and misses, read recall vs noise, and improve results with REVIEW.md.
- [What Is An Agent Benchmark?](https://www.youtube.com/watch?v=uAgMfRIM4Wg): LangChain, Dec 18. Explains how to build an agent benchmark task in Harbor, the open source harness behind Terminal-Bench, with a test that checks the final state of the environment.
- [Hill climbing with Claude Code](https://www.youtube.com/watch?v=rjI-Xieb9v8): Claude, Dec 15. How to use evals and hill climbing with Claude Code, and how to fix five common problems that make an eval score misleading.
- [AI Evals Explained: Traces, Error Analysis & LLM Judges](https://www.youtube.com/watch?v=WlCz8NFnyM4): Prompt Engineering, Dec 14. Explains AI evals: traces, error analysis, synthetic data, automated evals, and LLM-as-a-judge with checks that the judge can be trusted.
- [AI Evals Explained: Learn How to Test AI Agents in 30 Minutes](https://www.youtube.com/watch?v=bAw-UlDoL3A): Nathan Sebhastian, Dec 11. Explains AI evals and walks through building evals for an agent, including the three ways to grade an AI output.
- [My AI Is Wrong Half the Time. My Code Isn't.](https://www.youtube.com/watch?v=eDqttd_kCG0): Eric Tech, Dec 11. Six-stage process for reviewing AI-written code so the agent that wrote it does not get the final say, including TDD and browser tests.
- [Why Your AI Agent Fails (And How to Fix It)](https://www.youtube.com/watch?v=xwr8C8KlCmw): VinciBits, Dec 9. Long tutorial on agent evals: writing cases in YAML, code graders that check the ledger, a 20-line eval runner, and reading failures.
- [Can You Really Trust an LLM Judge? Agent Eval Questions, Answered](https://www.youtube.com/watch?v=ft1asCiFVGM): LangChain, Dec 7. Answers ten agent eval questions, including where to start and when a check belongs in code versus an LLM judge, using LangSmith.
- [AI Vendor Risk Assessment: How to Evaluate AI Vendors](https://www.youtube.com/watch?v=pTrTOqs4RJs): StormWind Studios, Dec 6. Step-by-step AI vendor risk assessment: write verifiable security requirements, document intended use, compare vendors and license tiers against the same evidence, and hold deployment until gaps close.
- [Formal verification for coding agents: a complete guide](https://www.youtube.com/watch?v=V549brOY5ow): Warp, Dec 4. Guide to three levels of formal verification for coding agents: property-based testing with fast-check, TLA+ sequence model checking, and proofs with Bend and Lean.

### Workshops and talks

- [What's new in Grok Bot #4](https://www.youtube.com/watch?v=xl8e_5ukUZc): Grok, Dec 23. Grok Bot workshop on new capabilities: building and deploying live web apps, Apple Watch and CarPlay use, inline comments and live Pages, and event-driven routines.
- [Build a Personal Agent with Exa Search - Jakub Hojsan, Exa](https://www.youtube.com/watch?v=ENfIOhcxbWg): AI Engineer, Dec 17. Workshop that builds a personal agent with OpenRouter, Exa search, a Kernel browser and Mem0 memory, then connects messaging and webhooks.
- [Hands-on Gitar: An AI Code Verification Agent for Your CI - Taylor Luttrell-Williams, Sonar](https://www.youtube.com/watch?v=d9EXwn1Eshs): AI Engineer, Dec 16. Hands-on workshop on Gitar, an AI code verification agent for CI: review rules, automated fixes, failure diagnosis and merge controls.
- [Build Your First Kiro Crew App - Arundeep Nagaraj & Dan Kiuna, AWS](https://www.youtube.com/watch?v=5jxA7FRxFso): AI Engineer, Dec 16. Workshop building a Kiro Crew app that turns a backlog into a board for triage, fixes and review with parallel agents.
- [Agentic Code Review with Omnigent - Elise Gonzales & Bradford Chang, Databricks](https://www.youtube.com/watch?v=TqWEJhxcWzk): AI Engineer, Dec 13. Workshop on agentic pull request review with Omnigent, GitHub Actions and review policies, including bounded automated repairs.
- [AFK Engineering (Part 2): Gemini Managed Agents - Philipp Schmid, Google DeepMind](https://www.youtube.com/watch?v=8y9S9nh60zQ): AI Engineer, Dec 9. Workshop building a GitHub pull request reviewer with Gemini Managed Agents, skills and remote MCP, keeping credentials outside the sandbox.
- [Build Your Own Agent Harness with eve and Vercel - Owen Kephart, Vercel](https://www.youtube.com/watch?v=8ySD9XA19_Y): AI Engineer, Dec 8. Workshop on building an agent harness with eve and Vercel: tools, skills, approval policies, permissions, durable execution, sandboxes and evaluations.
- [One Rule, One Throwaway Skill: Agent Migrations with ast-grep - Justin Poehnelt, Helen’s Foundry](https://www.youtube.com/watch?v=BLXKd0IUqM8): AI Engineer, Dec 7. Technique for agent-driven code migrations using ast-grep static analysis rules, shrinking ignore lists, and one-rule throwaway skills.

## Ojo

Things to keep an eye on.

- **[OJO]** [Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/) (Thinking Machines, [Mira Murati post](https://x.com/i/status/2133650714086056393)): AI collaborator that perceives continuously, communicates judiciously, and takes action when needed; available to try in the US (added 2026-12-17)

> Keep this repository **private**. Single-page tracker of everything I use; update this file as tools change.

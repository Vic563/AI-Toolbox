# Victor's Sites & Tools

Single-page tracker of the sites, tools, repos and resources I use. Last updated 2026-12-17.

## Private backups on this account

| Repo | What it is |
| --- | --- |
| [Claude_Code_Skills](https://github.com/Vic563/Claude_Code_Skills) | Complete mirror of `~/.claude/skills` from the work Mac (158 skills) |
| [Codex_Skills](https://github.com/Vic563/Codex_Skills) | Backup of Codex skills |
| [Agents_Skills](https://github.com/Vic563/Agents_Skills) | Backup of the shared agent skills folder (`~/.agents/skills`) |
| [Claude_Code_Docs](https://github.com/Vic563/Claude_Code_Docs) | Saved Claude Code docs: eval-builder, Claude Ship, Code Review (managed), PR Steward, `/ship` & `/steward`, `/code-review` (local) |

## Mirrored repos (private, not forks)

| Repo | Upstream | What it does |
| --- | --- | --- |
| [100x-engineer-skill](https://github.com/Vic563/100x-engineer-skill) | [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | Turns prompts into formally verified, production-ready code (former Cursor engineer) |
| [macuse](https://github.com/Vic563/macuse) | [fitchmultz/macuse](https://github.com/fitchmultz/macuse) | Native macOS desktop automation for coding agents without moving the cursor |
| [freefall](https://github.com/Vic563/freefall) | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Voice + screen agent for macOS, OpenAI Skydive alternative |
| [glide](https://github.com/Vic563/glide) | [kendrekaran/glide](https://github.com/kendrekaran/glide) | **The Freefall from the AI LABS video** (repo was renamed from kendrekaran/freefall). Real-time Mac control by voice or text; works with Claude Code, OpenAI, Gemini, Ollama and more |
| [mdarena](https://github.com/Vic563/mdarena) | [HudsonGri/mdarena](https://github.com/HudsonGri/mdarena) | Benchmark your CLAUDE.md against your own PRs |
| [skylight](https://github.com/Vic563/skylight) | [kidGodzilla/skylight](https://github.com/kidGodzilla/skylight) | Talk to your Mac and it does the work; lives in the notch |

## AI models

- [Qwen4-35B-A3B-Uncensored-Heretic-v3 (GGUF)](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF) — uncensored Heretic v3 GGUF quant of Qwen4 35B (A3B MoE)
- [all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) (by @0xCodila, MIT; source: [DataChaz post](https://x.com/DataChaz/status/2133502524955283811), added 2026-12-17): one command (`uai`) checks your GPU, RAM and free disk, picks the strongest local uncensored model that fits from hundreds of ranked models, then installs and tunes it in Ollama as `my-ai` with an 8K to 64K context; works offline after setup. Supports macOS (Apple Silicon uses 75% of RAM as the model budget), Linux and Windows. macOS/Linux install: `curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash`. Also has `uai list`, `uai test`, `uai compare`, `uai code claude|codex|opencode` and `uai phone`

## Ojo

- **[OJO]** [Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/) (Thinking Machines, [Mira Murati post](https://x.com/i/status/2133650714086056393)): AI collaborator that perceives continuously, communicates judiciously, and takes action when needed; available to try in the US (added 2026-12-17)

## Research & reading

- [How to run an agent research lab](https://www.attentionheads.ai/p/how-to-run-an-agent-research-lab) — Attention Heads
- [Claude Code Docs](https://code.claude.com/docs) — index at `llms.txt`; site search API at `/.well-known/search?q={query}` for agents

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

## Other repos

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

## Trending AI repos (Dec 17, 2026)

Source: [@so_ainsight post](https://x.com/i/status/2133399295529464161), "10 AI repos that trended on GitHub this week" (descriptions translated from Japanese).

| # | Repo | What it does |
| --- | --- | --- |
| 1 | [orca](https://github.com/stablyai/orca) | Runs several AI agents in parallel on your existing Claude Code or Codex accounts; give instructions from Slack or GitHub and review the diff before merging the result |
| 2 | [hyperframes](https://github.com/heygen-com/hyperframes) | Open-source editor that exports animations built in HTML straight to MP4; edit your own footage or recreate videos with AI help |
| 3 | [hindsight](https://github.com/hindsightai/hindsight) | Long-term memory for AI agents that improves with use; cross-checks and organizes collected facts and builds up judgments used for decisions |
| 4 | [magnitude](https://github.com/magnitudedev/magnitude) | Runs large AI models on an ordinary Mac or PC by splitting them across GPU, RAM and SSD; works on Apple Silicon, NVIDIA, AMD, or CPU only |
| 5 | [ponytail](https://github.com/DietrichGebert/ponytail) | Makes an AI agent think like "the laziest senior developer" and skip code it doesn't need to write; checks existing features and standard tools first, then changes only what's needed |
| 6 | [context-mode](https://github.com/mksglu/context-mode) | Free local extension that keeps tool output from filling the AI's context window; stores large outputs on your computer and passes back only the needed parts via search |
| 7 | [LangBot](https://github.com/langbot-app/LangBot) | Open-source platform for adding AI assistants to chat apps like Discord, Slack, LINE and Telegram; supports auto-replies based on internal documents and plugins |
| 8 | [archify](https://github.com/tt-a1i/archify) | Skill that turns goals, plans and existing code into interactive diagrams; 10 diagram types including architecture and flow diagrams, also usable to find code problems |
| 9 | [worldmonitor](https://github.com/koala73/worldmonitor) | Dashboard that tracks world news, conflicts, shipping, markets and country risk in real time on one map; includes an interface AI can call directly |
| 10 | [sellbird](https://github.com/ethanplusai/sellbird) | Sales assistant that runs on your own Claude or ChatGPT plan; finds prospects and their contacts, verifies contact details, and drafts cold emails (sent only after your approval) |

## Agent evals & debugging

- [NVIDIA AutoFA](https://github.com/NVIDIA/AutoFA) (source: [@RoundtableSpace post](https://x.com/i/status/2133498687863111832), added 2026-12-17). Automated failure analysis for models and agent harnesses, research preview, Apache-2.0 / CC-BY-4.0. Reads completed evaluation runs (local NeMo Gym / Harbor folders, remote EvalRDL, or existing AutoFA Parquet / trajectory JSONL) and explains why rollouts failed: an optional preflight cheating screen, bottom-up failure discovery where Claude Code or Codex writes reusable Python detectors (`detect(item) -> bool`) with coverage and evidence, top-down taxonomy classification (`autofa classify`), efficiency metrics, and rubric detectors (`autofa detect`). Analysis is driven by a signed-in Claude Code or Codex; LLM detectors use any OpenAI-compatible endpoint, including local vLLM / SGLang. Install: `uv sync --python 3.12 --inexact`, then `uv run --no-sync autofa`. Saved detectors live in `library.json` and can seed a later analysis with **Continue from library**. Note: raw Claude Code (`~/.claude/projects`), Codex and Pi session JSONL files are not accepted directly (tested: "unsupported rollout schema"); convert each session into one JSONL record with `steps` (or `response`) plus `is_correct` or `reward`, or run the agents under Harbor.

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

> Keep this repository **private**. Single-page tracker of everything I use; update this file as tools change.

# AgentRelay

**One task. Four AI agents. A visible relay of planning, coding, review, and delivery.**

Built for ForgeHacks December 2026 (Open Innovation track).

## The problem

AI coding tools are powerful but opaque. A single model writes code in one shot, and the user cannot see how the task was decomposed, what was handed off, or whether anyone checked the result. Bugs that a second pair of eyes would catch ship straight to the user. Meanwhile, multi-agent systems exist in research papers and frameworks, but beginners rarely get to *see* one work end to end.

## The solution

AgentRelay makes multi-agent collaboration visible and interactive. Type a task — "Build a study planner web app", "Make a mini game", "Analyze sales data" — and watch four specialized agents run a relay:

1. **Planner** decomposes the task into steps, picks a stack, and defines what "done" means.
2. **Coder** builds the first working version and hands over the artifact.
3. **Reviewer** runs edge-case checks, catches a real bug, and sends the work back with a bug report.
4. **Coder (fix loop)** patches the issue and verifies the fix.
5. **Summarizer** packages the delivery: what shipped, how it was built, what's next.

Every handoff is shown in a live log and is **clickable**: the artifact inspector opens the full plan, build notes, or bug report behind each handoff. When the Reviewer catches a bug, the agents **debate** — Coder defends, Reviewer rebuts with evidence, Planner arbitrates — before the fix loop runs. The delivery panel ends with a **before/after diff** (red removed line, green added line) showing exactly what review changed. Each agent card lights up while it works, and an impact panel counts agents collaborated, artifact handoffs, issues caught in review, and estimated time saved.

## How it works

- **Single-file web app** (`index.html`) — open it in any browser, no install, no API key, no cost.
- **Rule engine** classifies the task (game / data analysis / website / app) and generates a realistic plan, build, review finding, and fix for that domain.
- **Relay protocol**: agents communicate only through named artifacts (`plan.md`, `build v1`, `bug report`, `build v2`), exactly like a real orchestration layer. Swapping the rule engine for real LLM API calls per agent card turns the demo into a production pipeline without changing the protocol.

## Tech

- Vanilla HTML, CSS, and JavaScript — zero dependencies.
- CSS grid/flex layout, animated agent states, streaming log rendering.
- Works offline; your task text never leaves the browser.

## Impact

AgentRelay teaches the core idea behind modern AI engineering — decomposition, specialization, adversarial review, and iteration — in a 60-second interactive demo. Students who understand the relay can design their own agent teams for homework, hackathons, and real products, instead of treating AI as a single magic box.

## Run it

Open `index.html` in a browser and press **Run the relay**. Try the preset tasks or type your own.

# Claude Code Agent Teams: Master Guide

Complete guide to using Claude Code Agent Teams (introduced with Opus 4.6) with insights on GitHub Copilot CLI compatibility.

**Source:** [Master Claude Code Agent Teams](https://youtu.be/cSkoaCCmq0w) (YouTube video transcript)

---

## Table of Contents

1. [Three Modes of Claude Code](#three-modes-of-claude-code)
2. [When to Use Each Mode](#when-to-use-each-mode)
3. [Setup & Configuration](#setup--configuration)
4. [Agent Teams Architecture](#agent-teams-architecture)
5. [Session Management](#session-management)
6. [Team Coordination & Communication](#team-coordination--communication)
7. [Skills for Team Management](#skills-for-team-management)
8. [Cost Management](#cost-management)
9. [GitHub Copilot CLI Comparison](#github-copilot-cli-comparison)

---

## Three Modes of Claude Code

Claude Code now has **three different modes** of operation:

| Mode | Sessions | Use Case | Best For |
|------|----------|----------|----------|
| **Default Mode** | 1 session | Single-agent conversations | System admin, setup, planning |
| **Sub-Agent Mode** | 1 main + sub-agents | Delegated isolated tasks | Specific features, debugging single components |
| **Agent Teams Mode** | 1 per agent | Multi-agent collaboration | Large codebases, complex projects, research |

---

## When to Use Each Mode

### Default Mode
**Use for:** System administration and planning
- Choose your model
- Set up skills
- Configure project settings
- Decide what sub-agents/teams you'll need
- **Think of it as your control panel**

**Limitation:** Token context fills up quickly on large codebases, causing tunnel vision (agent gravitates toward one specific area)

### Sub-Agent Mode
**Use for:** Isolated, specific tasks that you want summarized
- Add a specific feature (e.g., "Add Google Sign-In to our email/password auth")
- Debug a specific component
- Refactor a module

**How it works:**
- Main session sends agent away with specific task
- Agent does the work (all intermediate steps hidden)
- Agent returns with summary: "Completed" or "Blocked, here's why"
- **Token conservation:** Intermediate steps don't clutter main context

**Metaphor:** Security guard in control room sends agent to floor 5, room 3 to investigate. Agent goes, fixes issue, returns to control room with summary only.

### Agent Teams Mode
**Use for:** Complex, multi-faceted projects requiring 360-degree view
- Large codebase investigation
- Multi-module refactoring
- Research from multiple angles
- Building features with dependencies across multiple areas

**How it works:**
- Team leader understands assignment
- Delegates work to specialized agents (each gets own session)
- Agents can communicate via walkie-talkie (inter-agent messaging)
- Each agent has independent context window

**Metaphor:** Security team secures entire 10-floor building. Team leader delegates floors to different agents. Agents communicate: "Floor 6 has issue, person coming down to Floor 4, be ready."

**Advantage:** Each agent gravitates toward one area (normal LLM behavior), but since you have multiple agents, you get comprehensive coverage without tunnel vision.

---

## Setup & Configuration

### 1. Update Claude Code
```bash
claude update
```

### 2. Install tmux (for split panes)
**Mac:**
```bash
brew install tmux
```

**Why tmux?**
- Creates separate terminal "rooms" for each agent
- Without tmux: all agents speak in one terminal (chaos)
- With tmux: each agent has own pane (organized)

**Note:** tmux doesn't work in VS Code or Cursor terminals. Must use core terminal (Terminal.app, iTerm2, etc.)

### 3. Configure Agent Teams
**Edit `~/.claude/settings.json`:**
```json
{
  "claudeCode.experimentalAgents": 1,
  "tmux.splitPanes": true
}
```

**Or via command:**
```bash
# This sets global configuration for all Claude sessions
cat << 'EOF' >> ~/.claude/settings.json
{
  "claudeCode.experimentalAgents": 1,
  "tmux.splitPanes": true
}
EOF
```

### 4. Start a tmux Session (Before Launching Claude)
```bash
tmux new -s claude-team
```

**Important:** Always start tmux BEFORE launching Claude Code.

### 5. Launch Claude Code
```bash
claude --dangerously-skip-permissions
```

---

## Agent Teams Architecture

### Team Leader Role
The team leader:
1. **Receives your request**
2. **Decomposes into tasks** (what needs to be done?)
3. **Creates prompts** for each agent (specific instructions + context)
4. **Spools up agents** (creates separate sessions)
5. **Coordinates work** (manages task assignment, communication)
6. **Shuts down team** when work is complete

### Agent Sessions
**Critical:** Each agent has its own **independent session**.

**What agents DON'T get:**
- Full conversation history from default mode
- Context from before team was created

**What agents DO get:**
- Specific instructions from team leader
- Access to shared memory files (if you create them)
- Ability to read MD files for context

**Best practice:** Before creating agent team, use default mode to create an MD file with full context. Team leader can then instruct agents to "read context.md for background."

### Task Assignment
**Race condition prevention:** Anthropic has built-in checks
- If Agent A claims Task 3 at 10:00:01.001
- And Agent B tries to claim Task 3 at 10:00:01.002
- Task 3 is already locked — Agent B cannot claim it
- **No duplicate work, no wasted tokens**

---

## Session Management

### Creating an Agent Team
**You MUST explicitly request a team:**
```
Create an agent team to [task]
```

**Examples:**
```
Create an agent team to refactor the authentication module
```

```
Create an agent team with 3 members:
- Frontend specialist
- Backend specialist
- QA specialist
```

```
Create an agent team using Sonnet 4.6 to research why Bitcoin is dropping
```

### Model Selection Per Agent
You can specify which model each agent uses:
```
Create an agent team using Sonnet 4.6 for all agents to investigate X
```

**Token-saving strategy:** Use cheaper models (Haiku, Sonnet) for simpler tasks, reserve Opus for complex reasoning.

### Shutting Down Individual Agents
**Save tokens** by closing agents you don't need anymore:
```
Can you please shut down [agent name]?
```

Team leader sends shutdown request to agent. Agent can:
- **Accept** — gracefully shut down
- **Reject** — if working on something mission-critical, explains why

### Shutting Down the Team
**Two scenarios:**

**1. Research/Simple Tasks:**
Team leader automatically shuts down all agents when work is complete.

**2. Coding/Complex Tasks:**
Team leader **keeps agents idling** until you confirm:
```
Team, please shut down
```

**Why keep agents idling?**
- You might need to test the code
- You might find bugs and need specific agent to fix
- Agent maintains context of what they worked on (all issues, attempts, solutions)

**Example:**
```
QA agent, please recheck the login flow — still seeing an issue
```
```
Backend agent, fix the API endpoint for user deletion
```

---

## Team Coordination & Communication

### Inter-Agent Communication
Agents can send messages to each other (walkie-talkie style):
```json
{
  "from": "frontend-agent",
  "to": "backend-agent",
  "message": "I need the /api/users endpoint to return user roles. Can you add that field?"
}
```

**Benefits:**
- Agents coordinate dependencies
- Alert each other to issues
- Request help when blocked

### Shared Memory Files
**Best practice:** Create a shared memory.md file for cross-agent context
```markdown
# Shared Memory

## Issues Encountered
- [Agent: frontend] Login button not responding → Fixed by adding event listener
- [Agent: backend] Database connection timeout → Increased pool size to 20

## Decisions Made
- Use JWT for auth (not session-based)
- Use bcrypt for password hashing (not argon2)
```

**Why this helps:**
- If you shut down team and create new one, new agents can read memory.md
- Persistent memory across different sessions
- Agents log issues/fixes for future reference

---

## Skills for Team Management

### Creating Skills from Agent Team Sessions
**Workflow:**
1. Complete a research/coding task with an agent team
2. Iterate until you have the perfect process
3. Tell Claude: "Turn what we just did into a skill"

**Example:**
```
Turn our research process into a skill with these variables:
- topic (the research subject)
- model (which Claude model to use for agents)
```

Claude creates a skill file in `~/.claude/skills/research.md`

**Using the skill:**
```
/research Why is Bitcoin dropping?
```

**With model override:**
```
/research Why is Bitcoin dropping? using haiku
```

### Updating Skills
After running a skill, if you want to modify the process:
```
Update the research skill to use 4 agents instead of 5
```

```
Update the research skill to send results via Slack instead of email
```

Claude updates the skill file automatically.

---

## Cost Management

### Viewing Session Cost
After agent team shuts down:
```
/cost
```

**Displays:**
- Total cost for session
- API duration (may show compounded time if multiple agents ran in parallel)
- Token usage (input/output)

**Example from video:**
- 5 agents researching for ~5 minutes each
- Total cost: $1.15
- **Note:** Video noted API duration display might not be 100% accurate (showed 4 min instead of expected ~25 min for 5 agents × 5 min)

### Token-Saving Strategies
1. **Use cheaper models for simpler agents**
   - Haiku for basic tasks
   - Sonnet for moderate complexity
   - Opus only for complex reasoning

2. **Shut down agents when not needed**
   ```
   Shut down the QA agent — we're done testing
   ```

3. **Use Opus effort levels**
   - **Low:** Most efficient, some capability reduction
   - **Medium:** Balanced, moderate token savings
   - **High:** Best for complex reasoning
   - **Absolute maximum:** Opus 4.6 only, unlimited capability

4. **Start low, scale up as needed**
   - Begin with Opus 4.6 on Low effort
   - Hit speed bumps? Increase to Medium
   - Still struggling? Go to High
   - Need maximum power? Use absolute maximum

---

## GitHub Copilot CLI Comparison

### Does GitHub Copilot CLI Support Agent Teams?

**Yes!** GitHub Copilot CLI introduced multi-agent capabilities in 2026:

#### `/fleet` Command
Introduced April 1, 2026 — GitHub Copilot CLI's biggest release in months.

**What it does:**
- Runs multiple subagents **in parallel**
- Behind-the-scenes orchestrator plans and breaks objectives into independent work items
- Dispatches agents to execute simultaneously
- Converges on one decision-ready result

**Example:**
```bash
gh copilot fleet "refactor authentication module"
```

Copilot CLI:
1. Plans refactoring
2. Breaks into independent tasks (frontend, backend, tests, docs)
3. Spins up 4 subagents in parallel
4. Agents work simultaneously
5. Results converge into cohesive refactoring

#### Specialized Agents
GitHub Copilot CLI includes built-in specialized agents:
- **Explore:** Fast codebase analysis
- **Task:** Run commands (tests, builds)

Copilot delegates to these agents automatically and can run multiple in parallel.

#### Teams Integration
- Assign tasks from **Slack** or **Microsoft Teams**
- Mention `@GitHub` in Teams thread → entire thread captured as context

#### General Availability
As of March 2, 2026, GitHub Copilot CLI reached GA for all paid Copilot subscribers with:
- Agentic workflows
- Multiple AI model support
- Specialized agents for terminal-based development

---

## Claude Agent Teams vs GitHub Copilot CLI `/fleet`

| Feature | Claude Code Agent Teams | GitHub Copilot CLI `/fleet` |
|---------|-------------------------|------------------------------|
| **Release** | Opus 4.6 (2026) | April 1, 2026 |
| **Parallel Execution** | ✅ Yes (separate tmux panes) | ✅ Yes (behind-the-scenes orchestrator) |
| **Custom Agent Roles** | ✅ Yes (you define in prompt) | ⚠️ Limited (built-in: Explore, Task) |
| **Inter-Agent Communication** | ✅ Yes (walkie-talkie style) | ⚠️ Unknown |
| **Session Persistence** | ✅ Yes (agents can stay idling) | ⚠️ Unknown |
| **Model Selection** | ✅ Per-agent model choice | ✅ Multiple AI model support |
| **tmux Integration** | ✅ Required for split panes | ❌ Not mentioned |
| **Skill System** | ✅ Create reusable skills | ❌ Not mentioned |
| **Visual Management** | ✅ Split panes (tmux) | ❌ Unknown |
| **Cost Visibility** | ✅ `/cost` command | ❌ Unknown |
| **Shutdown Control** | ✅ Granular (per-agent or whole team) | ⚠️ Unknown |
| **Shared Memory** | ✅ Manual (MD files) | ⚠️ Unknown |

### Key Differences

**Claude Code Advantages:**
- More granular control over individual agents
- Visual split-pane management (tmux)
- Explicit inter-agent communication
- Reusable skill system
- Cost visibility

**GitHub Copilot CLI Advantages:**
- Built-in specialized agents (Explore, Task)
- Teams/Slack integration
- Behind-the-scenes orchestration (less setup needed)
- Possibly simpler for quick parallel tasks

---

## Practical Use Cases

### Research Tasks
**Prompt:**
```
Create an agent team to research why Bitcoin is dropping.

Agents:
- Evidence Gatherer: Collect data from news, social media, on-chain metrics
- Bull Case Analyst: Find positive arguments
- Bear Case Analyst: Find negative arguments

Use Sonnet 4.6 for all agents.
```

**Result:** 360-degree view of Bitcoin price movement with balanced perspectives.

### Codebase Refactoring
**Prompt:**
```
Create an agent team to refactor the authentication module.

Agents:
- Backend Specialist: Refactor API endpoints
- Frontend Specialist: Update UI components
- QA Specialist: Write comprehensive tests
- Documentation Specialist: Update docs

Use Opus 4.6 Low effort for all agents.
```

**Result:** Coordinated refactoring across all layers with tests and docs.

### Feature Addition
**Prompt:**
```
Create an agent team to add dark mode to our React app.

Agents:
- CSS Specialist: Create dark mode styles
- React Specialist: Implement theme toggle logic
- State Management Specialist: Add theme persistence
- Accessibility Specialist: Ensure WCAG compliance

Use Sonnet 4.6 for CSS, React, State Management. Use Opus 4.6 Medium for Accessibility.
```

**Result:** Complete dark mode implementation with accessibility baked in.

---

## Best Practices

### 1. **Start with Default Mode for Planning**
- Choose model
- Set up context (create MD files)
- Decide team composition
- **Then** switch to Agent Teams Mode

### 2. **Use MD Files for Context**
Before creating team:
```
Create a context.md file with:
- Project overview
- Current architecture
- Coding standards
- Known issues
```

Then tell team leader:
```
Create an agent team. All agents should read context.md before starting work.
```

### 3. **Be Explicit About Team Composition**
Don't just say "Create an agent team"

Say:
```
Create an agent team with:
- Frontend Developer (React + TypeScript)
- Backend Developer (Node.js + Express)
- Database Specialist (PostgreSQL)
- QA Engineer (Jest + Playwright)
```

### 4. **Choose Models Strategically**
- **Haiku:** Simple, repetitive tasks (updating docs, formatting code)
- **Sonnet:** Moderate complexity (feature implementation, debugging)
- **Opus Low:** Complex tasks with token savings
- **Opus Medium:** Difficult reasoning, architecture decisions
- **Opus High:** Maximum capability for hardest problems

### 5. **Keep Agents Idling for Coding Tasks**
Don't immediately shut down team after initial work:
```
Team, please stay idling while I test the changes
```

Then:
```
QA agent, I found a bug in the login flow. Please investigate and fix.
```

### 6. **Create Shared Memory Files**
```
Create a shared-memory.md file where all agents log:
- Issues encountered
- Solutions tried
- Decisions made
```

### 7. **Turn Repeated Workflows into Skills**
After running a successful agent team workflow 2-3 times:
```
Turn this workflow into a skill with variables for [topic/feature/module]
```

---

## Troubleshooting

### tmux Not Working
**Problem:** Agents all speak in one terminal (chaos)

**Solution:**
1. Ensure tmux is installed: `brew install tmux` (Mac) or `apt-get install tmux` (Linux)
2. Start tmux session BEFORE launching Claude: `tmux new -s claude-team`
3. Check `~/.claude/settings.json` has `"tmux.splitPanes": true`

### Agents Not Getting Context
**Problem:** Agents don't know what they're supposed to do

**Solution:**
- Create `context.md` in default mode BEFORE creating team
- Tell team leader: "All agents should read context.md first"
- Include project overview, architecture, standards in context.md

### Agents Working on Same Task
**Problem:** Two agents claim the same task (shouldn't happen, but if it does...)

**Solution:**
- This is handled by Anthropic's race condition check
- If it happens, report as bug
- Workaround: Be more explicit in task assignment ("Agent A: do X, Agent B: do Y")

### Can't Shut Down Agent
**Problem:** Agent refuses to shut down

**Solution:**
- Agent might be working on mission-critical task
- Ask team leader: "Why is [agent name] refusing to shut down?"
- Either wait for agent to finish or force shutdown: "Force shut down [agent name]"

### High Costs
**Problem:** Agent team session costs more than expected

**Solution:**
1. Check `/cost` after each session
2. Use cheaper models (Haiku/Sonnet) for simpler agents
3. Shut down agents when not needed
4. Start with low effort, scale up only if needed
5. Be more specific in prompts (less trial-and-error = fewer tokens)

---

## Conclusion

**Claude Code Agent Teams** is a powerful feature for:
- Large codebases
- Complex projects requiring multiple perspectives
- Research tasks needing 360-degree view
- Coordinated work across multiple modules/layers

**Key Advantages:**
- Each agent has independent context (no tunnel vision)
- Agents communicate and coordinate
- Parallel execution (faster results)
- Flexible model selection (cost optimization)
- Visual split-pane management (tmux)

**GitHub Copilot CLI `/fleet`** offers similar multi-agent capabilities with:
- Simpler setup (behind-the-scenes orchestration)
- Built-in specialized agents
- Teams/Slack integration

**Both tools** represent the evolution from single-agent to multi-agent coding workflows — the future of AI-assisted development.

---

## Sources

- [Master Claude Code Agent Teams](https://youtu.be/cSkoaCCmq0w) — YouTube video (full transcript)
- [Run multiple agents at once with /fleet in Copilot CLI](https://github.blog/ai-and-ml/github-copilot/run-multiple-agents-at-once-with-fleet-in-copilot-cli/) — GitHub Blog
- [GitHub Copilot · Agents on GitHub](https://github.com/features/copilot/agents) — GitHub Features
- [GitHub Copilot CLI Reaches General Availability](https://visualstudiomagazine.com/articles/2026/03/02/github-copilot-cli-reaches-general-availability-bringing-agentic-coding-to-the-terminal.aspx) — Visual Studio Magazine
- [Copilot CLI Weekly: /fleet Ships](https://htek.dev/articles/copilot-cli-weekly-2026-04-03/) — htek.dev

---

**Created by:** Ragnar Pitla
**Date:** April 2026
**License:** MIT

# Claude Code Agent Teams — Executive Summary

## What Are Agent Teams?

**Agent Teams** is a new mode in Claude Code (introduced with Opus 4.6) that allows you to create **multiple AI agents working in parallel**, each with their own independent session and context window.

**Problem it solves:** Single-agent workflows suffer from "tunnel vision" — the agent gravitates toward one specific area of a large codebase and struggles to see the bigger picture.

**Solution:** Deploy a team of specialized agents, each focusing on a different aspect, then coordinate their work to get a 360-degree view.

---

## Three Modes of Claude Code

| Mode | Sessions | Best For |
|------|----------|----------|
| **Default** | 1 session | Planning, setup, simple tasks |
| **Sub-Agent** | 1 main + isolated sub-agents | Specific features, summarized results |
| **Agent Teams** | 1 per agent | Complex projects, large codebases, research |

---

## Key Architecture

### Team Leader
- Receives your request
- Decomposes into tasks
- Creates specific prompts for each agent
- Spools up agents (each gets own session)
- Coordinates work and communication
- Shuts down team when done

### Individual Agents
- **Independent sessions** (separate context windows)
- Claim tasks from shared task list
- Communicate with each other ("walkie-talkie" style)
- Can use different models (Opus, Sonnet, Haiku)
- Report results back to team leader

### Critical: Context Management
**Agents do NOT get full conversation history.**

**What they DO get:**
- Specific instructions from team leader
- Access to shared files (if you create them)

**Best practice:** Create `context.md` file in default mode before creating team.

---

## Setup (5 Minutes)

```bash
# 1. Update Claude
claude update

# 2. Install tmux (Mac)
brew install tmux

# 3. Configure Agent Teams
echo '{"claudeCode.experimentalAgents": 1, "tmux.splitPanes": true}' >> ~/.claude/settings.json

# 4. Start tmux session
tmux new -s claude-team

# 5. Launch Claude
claude --dangerously-skip-permissions
```

---

## Creating an Agent Team

**You MUST explicitly request:**
```
Create an agent team to [task]
```

**Examples:**

**Research:**
```
Create an agent team to research why Bitcoin is dropping.

Agents:
- Evidence Gatherer
- Bull Case Analyst
- Bear Case Analyst

Use Sonnet 4.6 for all agents.
```

**Refactoring:**
```
Create an agent team to refactor the authentication module.

Agents:
- Backend Specialist
- Frontend Specialist
- QA Specialist
- Documentation Specialist

Use Opus 4.6 Low effort.
```

---

## Visual Split Panes (tmux)

Without tmux: All agents speak in one terminal (chaos)

With tmux: Each agent has own pane (organized)

**Example with 4 agents:**
```
┌─────────────┬─────────────┐
│ Agent 1     │ Agent 2     │
│ Backend     │ Frontend    │
├─────────────┼─────────────┤
│ Agent 3     │ Agent 4     │
│ QA          │ Docs        │
└─────────────┴─────────────┘
```

You can click into any pane and interact with that agent directly.

---

## Inter-Agent Communication

Agents can message each other:
```
Frontend Agent → Backend Agent:
"I need /api/users to return user roles. Can you add that field?"

Backend Agent → Frontend Agent:
"Added roles field. Updated in schema.json"
```

**Benefits:**
- Coordinate dependencies
- Alert to issues
- Request help when blocked

---

## Token Savings Strategies

1. **Use cheaper models for simpler agents**
   - Haiku: Simple tasks (docs, formatting)
   - Sonnet: Moderate (feature implementation)
   - Opus: Complex (architecture decisions)

2. **Shut down agents when not needed**
   ```
   Shut down the QA agent — testing complete
   ```

3. **Use Opus effort levels**
   - Low: Most efficient
   - Medium: Balanced
   - High: Complex reasoning
   - Absolute maximum: Unlimited capability (Opus 4.6 only)

4. **Start low, scale up**
   - Begin with Opus Low effort
   - Hit speed bumps? Go to Medium
   - Still struggling? Use High

---

## Skills for Reusable Workflows

After running a successful agent team workflow:
```
Turn this workflow into a skill with variables for [topic/feature/module]
```

**Using the skill:**
```
/research Why is Bitcoin dropping?
```

**With model override:**
```
/research Why is Bitcoin dropping? using haiku
```

---

## GitHub Copilot CLI `/fleet` Comparison

**Yes, GitHub Copilot CLI has multi-agent capabilities!**

### `/fleet` Command (April 1, 2026)
- Runs multiple subagents in parallel
- Behind-the-scenes orchestrator
- Breaks objectives into independent work items
- Converges results

**Example:**
```bash
gh copilot fleet "refactor authentication module"
```

### Comparison

| Feature | Claude Code | GitHub Copilot CLI |
|---------|-------------|---------------------|
| Parallel Execution | ✅ Yes (tmux panes) | ✅ Yes (orchestrator) |
| Custom Agent Roles | ✅ Yes (you define) | ⚠️ Limited (built-in) |
| Inter-Agent Comm | ✅ Yes (walkie-talkie) | ⚠️ Unknown |
| Model Selection | ✅ Per-agent | ✅ Multiple models |
| Visual Management | ✅ Split panes | ❌ Unknown |
| Skills System | ✅ Reusable skills | ❌ Unknown |
| Teams Integration | ❌ No | ✅ Slack/Teams |

**Claude Code Advantages:**
- Granular control
- Visual split-pane management
- Explicit agent communication
- Reusable skill system

**GitHub Copilot CLI Advantages:**
- Built-in specialized agents
- Teams/Slack integration
- Simpler setup

---

## Best Practices

1. **Start with Default Mode** — Create `context.md` before agent team
2. **Be Explicit** — Define agent roles clearly
3. **Choose Models Strategically** — Match model to task complexity
4. **Keep Agents Idling** — For coding tasks, test before shutting down
5. **Create Shared Memory** — `shared-memory.md` for cross-agent context
6. **Turn into Skills** — Reuse successful workflows

---

## When to Use Agent Teams

**✅ Use Agent Teams for:**
- Large codebases (>10K lines)
- Multi-module refactoring
- Research requiring multiple perspectives
- Features with dependencies across layers
- Complex debugging (frontend + backend + database)

**❌ Don't Use Agent Teams for:**
- Simple single-file edits
- Quick questions
- Small bug fixes
- Tasks that fit in single context window

---

## Example Costs

**Research Task (from video):**
- 5 agents
- ~5 minutes each
- Topic: "Why is Bitcoin dropping?"
- **Total cost: $1.15**

**Cost varies based on:**
- Number of agents
- Model choice (Opus > Sonnet > Haiku)
- Effort level (High > Medium > Low)
- Task duration
- Token usage

**Check costs:**
```
/cost
```

---

## Key Takeaways

1. **Agent Teams solves tunnel vision** — Each agent focuses on one area, team gets 360° view
2. **Parallel execution** — Agents work simultaneously (faster results)
3. **Independent sessions** — Each agent has own context window (no token overflow)
4. **Flexible model selection** — Match model cost to task complexity
5. **Visual management** — tmux split panes for organized oversight
6. **Works with GitHub Copilot CLI too** — `/fleet` command offers similar capabilities

---

## Future of AI-Assisted Development

**From:** Single-agent sequential workflows
**To:** Multi-agent parallel workflows

**Claude Code Agent Teams** and **GitHub Copilot CLI `/fleet`** represent this evolution — the future of building software with AI.

---

**Full Guide:** See `README.md` for complete documentation with setup, architecture, examples, and troubleshooting.

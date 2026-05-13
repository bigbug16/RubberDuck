# 🦆 RubberDuck Skill

> Reverse Rubber Duck Debugging skill for vibe coders.

The AI stops coding, explains the current logic in plain language, catches its own logical flaws while explaining, and keeps a simple log file in the project root.

---

## What It Does

1. **Explain** — Goes block by block through your code in plain human language
2. **Catch** — Spots logical issues *while* explaining (the real payoff)
3. **Log** — Appends a short session note to `.rubber-duck-notes.md` in your project root

---

## Installation

### OpenCode (Global — works in all projects)

```bash
mkdir -p ~/.config/opencode/skills/rubber-duck
curl -o ~/.config/opencode/skills/rubber-duck/SKILL.md \
  https://raw.githubusercontent.com/bigbug16/RubberDuck/main/rubber-duck/SKILL.md
```

Or clone and copy manually:

```bash
git clone https://github.com/bigbug16/RubberDuck.git
mkdir -p ~/.config/opencode/skills/rubber-duck
cp RubberDuck/rubber-duck/SKILL.md ~/.config/opencode/skills/rubber-duck/SKILL.md
```

### OpenCode (Project-level — only for one project)

```bash
mkdir -p .opencode/skills/rubber-duck
cp path/to/RubberDuck/rubber-duck/SKILL.md .opencode/skills/rubber-duck/SKILL.md
```

### Verify Installation

Open OpenCode and run:

```
/skills
```

You should see `rubber-duck` in the list.

---

## Usage

Once installed, trigger the skill by saying:

- `"rubber duck this function"`
- `"explain this file"`
- `"walk through this code"`

The AI will stop writing code and start explaining — block by block.

---

## Output

Each session appends a note to `.rubber-duck-notes.md` in your project root:

```markdown
---
## 13-05-2026 — recordingStore.ts
- **What:** Manages recording state and handles start/stop lifecycle.
- **Why:** Centralized store keeps UI components decoupled from recording logic.
- **Caught:** pausedAt could be null when resume() is called without a prior pause.
---
```

---

## Compatible With

| Tool | Support |
|------|---------|
| OpenCode | ✅ Global & project-level |
| Antigravity (Gemini) | ✅ Via skill system |
| Claude | ✅ Paste SKILL.md as system prompt |
| ChatGPT | ✅ Paste SKILL.md as custom instructions |

---

```
          .::.                
       .:::::::.              
      :.:=.---::.             
    -+++=====-::.             
    -+*#*++=---:              
        :-===-:::::..::.      
       :::----:::::::::.      
      ..::-----::::::::..     
      .::----------:::::.     
      :::-------=---::::.     
       :-----======----:      
       ..-=*%%#@#*=-:.        
```

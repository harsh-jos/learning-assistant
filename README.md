# Learning Assistant Skill

A personalized learning mentor for junior AI developers that researches technical topics and synthesizes them into aesthetic, progressive learning guides with an Apple-inspired minimalist design.

## Features

- **Progressive Disclosure:** 4-level learning framework (Mental Model -> 80/20 Rule -> Community Gotchas -> Worked Example).
- **Aesthetic HTML Output:** Generates beautiful, standalone HTML guides with modern typography and dark mode support.
- **Multi-Source Research:** Automatically pulls from official docs, Reddit, Twitter/X, and top dev tutorials.
- **Microlearning Protocol:** Filters out unnecessary jargon and history to focus on what matters.

## Installation

### For Gemini CLI

1. **Download the `.skill` file** (or clone this repo).
2. **Install the skill:**
   ```bash
   gemini skills install learning-assistant.skill --scope user
   ```
3. **Reload skills:**
   In your active `gemini` session, run:
   ```bash
   /skills reload
   ```
4. **Usage:**
   Simply say:
   - `learn PyTorch`
   - `teach me about ML Flow`
   - `I am curious about PageIndex`

---

### For Claude Code

To use this learning system within Claude Code, you can add it as a project-level instruction or a custom skill.

#### Option 1: As a Custom Skill (Recommended)
1. Create a directory for your skill:
   ```bash
   mkdir -p ~/.claude/skills/learning-assistant
   ```
2. Copy the `SKILL.md` from this repo to that directory:
   ```bash
   cp SKILL.md ~/.claude/skills/learning-assistant/
   ```
3. (Optional) Copy the `assets` folder as well so Claude can reference the template.

#### Option 2: As a Project Instruction
Add the contents of `SKILL.md` to your `CLAUDE.md` file in your workspace root. Claude will then follow the "Progressive Disclosure" and "Microlearning" protocols when you ask it to teach you something.

## Architecture

- `SKILL.md`: The core logic and instructions for the agent.
- `assets/template.html`: The HTML/CSS template used for generating guides.
- `learning-assistant.skill`: The packaged skill for Gemini CLI.

## Author

Created by a Junior AI Developer for everyone who loves to learn.

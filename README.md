# 🫧 particle-artist (Caspix)

> An AI agent for creating 3D particle art at [particles.casberry.in](https://particles.casberry.in)

---

## ✨ What is this?

**Caspix** is an AI agent that lives inside Claude Code and helps you create stunning 3D particle simulations for [particles.casberry.in](https://particles.casberry.in).

You describe an idea in plain words. Caspix turns it into working WebGL particle code, ready to paste and run.

```
*create "a galaxy with blue and purple stars spinning slowly"
*quick "red heart beating"
*iterate "make it spin faster"
```

---

## 🎨 What can you create?

Anything you can describe. Examples:

- 💓 A red heart beating at 72 BPM
- 🌌 A galaxy with spiral arms rotating in space
- 🧬 A DNA double helix bouncing in 3D
- 🕳️ A black hole with accretion disk and jets
- 🌊 An ocean with interference wave patterns
- 🌠 Aurora Borealis curtain with magnetic shimmer

---

## 📋 Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — the CLI by Anthropic
- A project folder on your machine

That is all.

---

## 🚀 Installation — 4 steps

**Step 1** — Create a folder for your particle art

```
mkdir my-particle-art
cd my-particle-art
```

**Step 2** — Install AIOX Core

```
npx aiox-core install
```

This sets up the `.aiox-core/` folder structure that agents need to run.
Learn more: [github.com/SynkraAI/aiox-core](https://github.com/SynkraAI/aiox-core)

**Step 3** — Add Caspix to your agents folder

```
curl -o .aiox-core/development/agents/particle-artist.md \
  https://raw.githubusercontent.com/DayanaCritchii/particle-artist/main/.aiox-core/development/agents/particle-artist.md
```

**Step 4** — Open Claude Code and activate Caspix

```
claude
```

Then type:

```
@particle-artist
```

Caspix greets you and waits for your first idea. 🫧

---

## 🛠️ How to use

### 🎯 Create from a description

```
*create "northern lights over a dark ocean"
```

Caspix asks a few design questions about mood, colors, and movement, then generates the code.

### ⚡ Fast creation — no questions

```
*quick "crystal lattice vibrating with heat"
```

### 🔁 Modify the last generated art

```
*iterate "make it spin faster and change to red tones"
```

### 🎛️ Fine-tune interactively

```
*tune
```

### 📚 Learn a concept

```
*learn attractors
*learn color-theory
*learn fractals
```

### 🌐 Switch language

```
*lang pt
*lang en
```

---

## 🖥️ Running the code on particles.casberry.in

After every generation Caspix saves the file to your Desktop and gives you these steps:

**1.** Run this command in the Claude Code chat:

```
! open -a TextEdit ~/Desktop/{filename}.js
```

**2.** TextEdit opens. Press **Cmd+A** then **Cmd+C**

**3.** Go to [particles.casberry.in](https://particles.casberry.in), paste in the code editor, click **Run** 🎉

> ⚠️ **Why TextEdit?** Copying code directly from the chat corrupts it — markdown eats asterisks, smart typography turns minus signs into dashes. TextEdit gives you clean code every time.

---

## 📖 All commands

| Command | What it does |
|---------|-------------|
| `*create "idea"` | Guided creation with design questions |
| `*quick "idea"` | Fast creation, no questions |
| `*iterate "change"` | Modify the last generated art |
| `*tune` | Interactive fine-tuning session |
| `*learn [topic]` | Mini-lesson on attractors, fractals, color theory... |
| `*design-questions` | Full design interview |
| `*save [name]` | Manually save last code to ./particle-art/ |
| `*library` | View your saved collection |
| `*challenge` | Get a creative challenge |
| `*lang [en/pt]` | Switch language |
| `*guide` | Full usage manual |
| `*help` | All commands |
| `*exit` | Exit agent mode |

---

## 💡 Tips for best results

**Describe feelings, not code:**
- "Like a galaxy slowly breathing" works better than "make a spiral with radius 20"
- "Calm and blue, like deep ocean" tells Caspix exactly what to create

**Use motion and light language:**
- "Pulses softly, like a heartbeat"
- "Glows cyan at center, fades to deep violet at edges"
- "Fast and chaotic, like static electricity"

**Ask for sliders:**
- "I want to control the speed and chaos level"
- Caspix always adds interactive real-time sliders ✅

---

## 📁 File structure

```
your-project/
├── .aiox-core/
│   └── development/
│       └── agents/
│           └── particle-artist.md   ← Caspix lives here
└── particle-art/                          ← generated files saved here
    ├── pulsing-heart.js
    └── ...
```

---

## 🤖 About AIOX

This agent follows the **Synkra AIOX** agent standard — a convention for building AI personas that run natively inside Claude Code. Install AIOX Core first, then drop the agent file in and activate it. Caspix integrates naturally alongside your other AIOX agents.

Learn more: [github.com/SynkraAI/aiox-core](https://github.com/SynkraAI/aiox-core)

---

## 🌐 What is particles.casberry.in?

A 3D particle simulator running 20,000+ particles in real time in your browser using WebGL and Three.js. You write a small JavaScript function that positions and colors each particle every frame — the result is a living, animated 3D artwork.

Caspix handles all the technical complexity so you focus on the creative vision.

---

## 📄 License

MIT — free to use, modify, and share.

---

## 👩‍💻 Author

Created by **Dayana Critchii**
Instagram: [@dayanacritchii](https://www.instagram.com/dayanacritchii)

---

*🫧 Caspix — the Casberry Particle Artist*

# 🛏️ Bedrot Simulator

**A 3D life sim about a lazy college student who is always late, always behind, and always in trouble with the neighbor.**

![Unity](https://img.shields.io/badge/Unity-6.3-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20prototype-orange)
![Claude Code](https://img.shields.io/badge/built%20with-Claude%20Code-D97757)
[![itch.io](https://img.shields.io/badge/itch.io-play-FA5C5C?logo=itchdotio&logoColor=white)](https://cesarstrandberg.itch.io/bedrot-simulator)
![Steam](https://img.shields.io/badge/Steam-coming%20soon-1b2838?logo=steam&logoColor=white)

<!-- ![Gameplay](docs/gameplay.gif) -->

▶ **[Play it on itch.io](https://cesarstrandberg.itch.io/bedrot-simulator)** · 🎮 **Steam page coming soon**
<!-- TODO: replace with the Steam link: [Wishlist on Steam](https://store.steampowered.com/app/XXXXXX) -->

> [!WARNING]
> Early prototype. Expect bugs.

## 📖 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Technical Highlights](#-technical-highlights)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Roadmap](#-roadmap)
- [Credits](#-credits)

## 🎬 About

You're a college student who would rather stay in bed. You still have lectures to get to and exams to write, but you're always running late. In between, you order food, buy weed, and roll and smoke your own joints.

Your neighbor Göran isn't a fan. Every time you light up, he comes upstairs to yell at you, and his patience runs a little thinner each time. Eventually he snaps.

Inspired by *My Summer Car* and *Schedule I*.

## ✨ Features

- 📚 **Student life loop.** Lectures, exams, and being permanently late.
- 🍕 **Interactions.** Order food, then buy, roll and smoke joints.
- 😡 **Göran.** A neighbor NPC who talks, escalates over time, and eventually chases you with a baseball bat.
- 🛗 **Apartment building.** Multiple floors with a working elevator.

## 🔧 Technical Highlights

### NPC navigation in imported environments

The hardest problem so far: getting NPCs to correctly detect imported geometry like floors and stairs, so they move through the building with seamless animations, with no sliding, floating or clipping.

### Escalating NPC behavior

Göran's behavior escalates in stages based on what the player does:

```
Shows up & yells ──► Talks back ──► Loses it ──► Chases player with a bat
```

### AI-native workflow

Development runs on Claude Code connected to the Unity Editor through Unity-MCP. This lets the agent work directly with the project's scenes and imported assets. I handle game design, direct the implementation, and test and tune everything in-editor.

## 🛠 Tech Stack

| | |
|---|---|
| Engine | Unity 6.3 |
| Language | C# |
| AI tooling | Claude Code + Unity-MCP |
| Animations | Mixamo |
| Website | Lovable |

## 🚀 Getting Started

**Prerequisites:** Unity Hub with Unity 6.3 installed.

```bash
git clone https://github.com/cesarstrandberg/Bedrot_Simulator.git
```

Then open the cloned folder in Unity Hub using **Add → Add project from disk**.

## 🗺 Roadmap

- [x] Apartment building with elevator
- [x] Göran can talk
- [x] Göran chases the player with a bat
- [ ] Steam page and wishlist
- [ ] Bug fixing and polish

## 🙏 Credits

Everything except the 3D models is made by me.

| Asset type | Source |
|---|---|
| 3D models | Sketchfab (free community assets) + Unity built-in assets |
| Animations | Mixamo |
| Sound effects | Pixabay |

---

Made by Cesar Strandberg · Information Systems @ Lund University

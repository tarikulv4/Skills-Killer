<div align="center">

# ⚡ Skills-Killer — Claude AI Video Editing Skills

### Turn Raw Talking-Head Footage into Viral 9:16 Reels Using Claude Code — Zero Manual Timeline Editing

[![GitHub Stars](https://img.shields.io/github/stars/tarikulv4/Skills-Killer?style=for-the-badge&logo=github&color=00E5FF)](https://github.com/tarikulv4/Skills-Killer/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/tarikulv4/Skills-Killer?style=for-the-badge&logo=github&color=FF4081)](https://github.com/tarikulv4/Skills-Killer/network/members)
[![Skills Included](https://img.shields.io/badge/Skills-2_Live-7C4DFF?style=for-the-badge)](skills/)
[![License: MIT](https://img.shields.io/badge/License-MIT-00C853?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill_Pack-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://claude.ai)
[![Bangla & English](https://img.shields.io/badge/Language-বাংলা_%2B_English-FF6D00?style=for-the-badge)](skills/)

**Clone any viral reel's editing style or auto-edit Bangla & English talking-head videos with kinetic captions, behind-the-head 3D boards, B-roll placement, zoom cuts, color grading, and beat-synced SFX — powered by Claude Code.**

[⭐ Star Skills-Killer if it saves you hours of editing!](https://github.com/tarikulv4/Skills-Killer)

</div>

---

## 🎥 Live Demos (Edited with Claude)

| 🇧🇩 Skill 01: Bangla Board Reel (Skill 10) | 🎯 Skill 02: ReelPilot v2 (Copy Any Style) |
| :---: | :---: |
| <img src="demo/bangla-board-reel.gif" alt="Bangla Board Reel Before vs After" width="280" /> | <img src="demo/reelpilot.gif" alt="ReelPilot v2 Style Cloning Demo" width="280" /> |
| **Dark Teal & Cyan 3D Board Style** — Slanted Bangla keywords, behind-the-head cutout icons, Pinterest 3D assets, noise cleanup & 45+ SFX | **Reference Style Cloner** — Drop ANY reference reel + your raw video + B-roll; Claude copies its captions, motion cards, zooms, grade & SFX |

---

## 📦 Included Skills Catalog

| # | Skill Name | What It Does | Engine | Languages | Guide |
| :---: | :--- | :--- | :---: | :---: | :---: |
| **01** | [`bangla-board-reel`](skills/bangla-board-reel/) | Fixed premium 9:16 dark teal & cyan smart-board reel: slanted Bangla keywords, `u2net` behind-head cutout, face-safe captions, Pinterest 3D elements, noise removal & 45+ WAV SFX | Remotion 4 + Node + Python | বাংলা & English | [বাংলা গাইড](skills/bangla-board-reel/GUIDE_BN.md) |
| **02** | [`reelpilot`](skills/reelpilot/) | **Copy any video editing style** from a single reference reel: bold 2-line animated subtitles, motion cards/rating pills/chat bubbles, zoom cuts, color grade, SFX & auto B-roll placement | Python + FFmpeg + ONNX | English & Multi | [User Guide PDF](skills/reelpilot/ReelPilot-Guide.pdf) |
| **03** | *Coming Soon* | *Drop your style request in [GitHub Issues](https://github.com/tarikulv4/Skills-Killer/issues)!* | — | বাংলা & English | 🔜 Planned |

> 💡 **Want a specific viral reel style turned into a Claude Skill?** [Open an Issue](https://github.com/tarikulv4/Skills-Killer/issues) with a reference link and upvote existing requests!

---

## ✨ Why Creators Star Skills-Killer

- **Zero Premiere / After Effects Needed**: Hand Claude your raw talking-head video and let it handle transcription, scene planning, motion graphics, sound effects, and rendering locally.
- **Two Powerful Workflows in One Hub**:
  - Use **`bangla-board-reel`** when you want an instant, ready-made viral Bangla/English smart-board reel style.
  - Use **`reelpilot`** when you want to **clone the exact editing style of any reference reel** from Instagram, TikTok, or YouTube Shorts.
- **100% Local Rendering**: Your footage stays on your Mac or Windows machine when running in Claude Code.
- **Growing Multi-Skill Library**: New skills are added regularly — **Star & Watch** this repo to get notified on every drop!

---

## 🚀 Quick Start

### Prerequisites
- **Claude Code CLI** (`claude.com/claude-code`) or **Claude Desktop App (Code tab)** *(recommended for full-length local rendering)*
- **Node.js 18+ LTS** *(for `bangla-board-reel`)* & **Python 3** + **FFmpeg** *(Claude helps install dependencies on first run)*
- **~5 GB free disk space**

### 1. Clone the Repository
```bash
git clone https://github.com/tarikulv4/Skills-Killer.git
cd Skills-Killer
```

### 2. Install the Skill You Want

#### Option A — Install `bangla-board-reel` (Bangla/English 3D Board Style)
1. Upload the `.claude-plugin` / `bangla-board-reel` package in **Claude Desktop App** (Plugins/Skills), or open the repo in **Claude Code**.
2. In Claude's **Code** tab, type:
   ```text
   এই ভিডিওটা board reel স্টাইলে এডিট করে দাও
   ```
3. Provide your raw video, captions/SRT *(optional)*, brand name *(optional)*, and one-time Pinterest login. Claude handles everything from cutout to final 1080×1920 render.

#### Option B — Install `reelpilot` (Copy Any Reference Reel Style)
1. Copy `skills/reelpilot` into your Claude skills directory:
   - **Mac:** `~/.claude/skills/reelpilot`
   - **Windows:** `C:\Users\<you>\.claude\skills\reelpilot`
2. Create a project folder with 3 subfolders:
   ```text
   my-reel/
   ├── raw/         # Your raw talking-head video
   ├── reference/   # ONE reference reel whose style you want to copy
   └── broll/       # (Optional) Your own B-roll clips (e.g., dashboard.mp4)
   ```
3. Open Claude Code inside `my-reel/` and type:
   ```text
   Edit my reel with ReelPilot. Raw footage is in raw/, the style reference is in reference/ and my B-roll is in broll/.
   ```
4. Review Claude's timestamped edit plan & preview sheet, reply `"looks good"`, and get `final_edit.mp4` + `EDIT_NOTES.md`.

---

## 🇧🇩 বাংলা ব্যবহারবিধি (Quick Start in Bangla)

- **নিজের বাংলা রিল বোর্ড স্টাইলে এডিট করতে (`bangla-board-reel`):**  
  `skills/bangla-board-reel` ইনস্টল করে Claude Desktop-এর **Code** ট্যাবে লিখুন:  
  > `"এই ভিডিওটা board reel স্টাইলে এডিট করে দাও"`  
  বিস্তারিত বাংলা গাইড: [`skills/bangla-board-reel/GUIDE_BN.md`](skills/bangla-board-reel/GUIDE_BN.md)

- **যেকোনো ভাইরাল ভিডিওর এডিটিং স্টাইল কপি করতে (`reelpilot`):**  
  `skills/reelpilot` ফোল্ডারটি আপনার `.claude/skills/reelpilot`-এ রাখুন। এরপর একটি প্রজেক্ট ফোল্ডারে `raw/` (আপনার ভিডিও), `reference/` (যে ভিডিওর স্টাইল কপি করবেন), ও `broll/` (ঐচ্ছিক) রেখে Claude Code-এ বলুন:  
  > `"Edit my reel with ReelPilot. Raw footage is in raw/, the style reference is in reference/ and my B-roll is in broll/."`  
  Claude রেফারেন্স ভিডিওর সাবটাইটেল, জুম, মোশন গ্রাফিক্স, কালার গ্রেড ও সাউন্ড ইফেক্ট কপি করে আপনার ভিডিও এডিট করে দেবে!

---

## 🛠️ Tech Stack Under the Hood

| Skill | Core Engine | Transcription & Vision | Audio & Typography |
| :--- | :--- | :--- | :--- |
| **`bangla-board-reel`** | Remotion 4 + React 19 + TypeScript | `faster-whisper`, `u2net` (`onnxruntime-node`), face tracking | Noise removal, 45+ WAV SFX, `Li Ador Noirrit`, `Hind Siliguri`, `Inter` |
| **`reelpilot`** | Python + FFmpeg motion pipeline | ONNX transcription (`transcribe_onnx.py`), reference style analysis | Auto voice loudness, whoosh/pop/hit SFX, `Inter`, `Unbounded` |

---

## 📂 Repository Structure

```text
Skills-Killer/
├── .claude-plugin/
│   └── plugin.json                  # Claude plugin manifest
├── demo/
│   ├── bangla-board-reel.gif        # Skill 01 Before/After preview
│   └── reelpilot.gif                # Skill 02 Style-cloner preview
├── skills/
│   ├── bangla-board-reel/           # Skill 01: Bangla Board Reel (Remotion)
│   │   ├── SKILL.md
│   │   ├── GUIDE_BN.md
│   │   ├── assets/                  # Fonts & 45+ WAV SFX
│   │   ├── examples/                # Complete 47s edit.example.json
│   │   ├── references/
│   │   ├── scripts/
│   │   └── template/
│   └── reelpilot/                   # Skill 02: ReelPilot v2 (Style Cloner)
│       ├── SKILL.md
│       ├── ReelPilot-Guide.pdf
│       ├── assets/                  # Inter & Unbounded fonts
│       ├── reference/               # Example edit notes
│       └── scripts/                 # Python/FFmpeg/ONNX pipeline
├── CONTRIBUTING.md                  # How to submit your own skill
├── LICENSE                          # MIT License
└── README.md
```

---

## 🤝 Contributing & Community

Built a new Claude Code video-editing skill? PRs are welcome! Check [`CONTRIBUTING.md`](CONTRIBUTING.md) to add your skill under `skills/<your-skill-name>/`.

---

## ⭐ Support & Connect

If **Skills-Killer** saves you hours of video editing:

1. **Give it a ⭐ Star** at the top right so more creators discover it!
2. **Fork** it to customize templates or add your own styles.
3. Follow [@tarikulv4](https://github.com/tarikulv4) on GitHub for upcoming skill drops!

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/tarikulv4">@tarikulv4</a> using Claude Code, Remotion & FFmpeg • MIT Licensed</sub>
</div>

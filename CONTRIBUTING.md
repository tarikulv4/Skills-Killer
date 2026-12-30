# Contributing a New Claude Video Editing Skill

Thank you for helping grow this open-source Claude AI Video Editing Skills library!

## How to Add a Skill

1. **Fork** this repository and create a feature branch:
   ```bash
   git checkout -b skill/your-skill-name
   ```
2. **Create your skill folder** under `skills/<your-skill-name>/`:
   - `SKILL.md` — Clear trigger description and step-by-step Claude workflow instructions.
   - `GUIDE_BN.md` (optional) — Bangla usage guide for Bangladeshi creators.
   - `scripts/` & `template/` — Automated scripts and Remotion/FFmpeg templates.
   - `assets/` — Only include open-licensed fonts/SFX (never commit copyrighted paid assets).
3. **Add a preview GIF** (under 5 MB) inside `demo/<your-skill-name>.gif`.
4. **Update `README.md`** by adding your skill as a new row in the **Included Skills Catalog** table.
5. **Open a Pull Request** with a short before/after preview and clear setup notes.

## Skill Quality Checklist
- [ ] Works cleanly in Claude Code / Claude Desktop Code tab
- [ ] No hardcoded API keys, passwords, or private local file paths
- [ ] Clean license attribution for bundled fonts and sound effects

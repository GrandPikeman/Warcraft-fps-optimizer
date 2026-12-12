<div align="center">

# World of Warcraft FPS Optimizer

**Stop fighting your hardware. Start winning raids.**

![Platform](https://img.shields.io/badge/platform-Windows-blue) ![Category](https://img.shields.io/badge/category-Optimizer-green) ![License](https://img.shields.io/badge/license-MIT-orange)

</div>

<img src="WorldWarcraft.png" width="100%" alt="World of Warcraft Performance Dashboard">

You know the feeling. The boss hits 10% health, spells fly everywhere, and your framerate drops to single digits. You miss the interrupt. The raid wipes. It’s not your skill—it’s your engine choking on default settings.

This tool strips away the bloat Blizzard leaves in your config files. It applies battle-tested tweaks that prioritize frame consistency over flashy but useless effects. **You get smoother gameplay when it matters most.**

## 🙋 Who it's for

*   **Raid Leaders** who need stable frames during heavy AoE phases.
*   **PvP Grinders** who can’t afford input lag or stutter during arena matches.
*   **Older Hardware Owners** who want to run Retail or Classic without melting their CPU.
*   **Streamers** looking to free up CPU cycles for OBS encoding.

## 💭 Why this exists

Blizzard’s default `Config.wtf` is built for compatibility, not performance. It enables shadows, reflections, and view distances that kill fps on mid-range rigs. I spent years manually tweaking these values for my own guild. This tool automates that process, applying the same "competitive" preset I use daily.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🎮 **Graphics Preset Injection** | Replaces heavy default settings with competitive-grade lows instantly. |
| 🧹 **Background Cleanup** | Kills non-essential Windows processes before launch to free up RAM. |
| ⚡ **CPU Affinity Lock** | Pins WoW to high-performance cores, reducing micro-stutter. |
| 📉 **View Distance Tuning** | Lowers render distance for players while keeping terrain sharp. |
| 💾 **Config Backup** | Saves your original file so you can revert with one click. |
| 🔌 **Addon Conflict Check** | Warns you if known heavy addons are active during optimization. |

## ⚙️ How it works

1.  **Close World of Warcraft.** The tool cannot modify config files while the game is running.
2.  **Run the Optimizer.** Select your installation path (usually auto-detected).
3.  **Choose Your Profile.** Pick "Raids" for maximum fps or "Balanced" for decent visuals.
4.  **Launch & Play.** The tool applies the tweaks and starts the game. Test it in a capital city first.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit). |
| **Permissions** | Standard user rights. No admin access needed for basic tweaks. |
| **Game Version** | Supports Retail, Classic, and Cataclysm Classic. |
| **Anti-Cheat** | Fully compliant. Reads/writes only local config files. No memory injection. |

## 💡 Tips & tricks

*   **Start Conservative.** Use the "Balanced" profile first. If fps is still low, switch to "Raids."
*   **Check Your Addons.** Even the best optimizer can’t fix a poorly coded addon. Disable unused UI elements.
*   **Windowed Mode.** For some systems, borderless windowed mode offers better alt-tab stability and similar fps to fullscreen.
*   **Regular Resets.** Clear your `Cache` folder occasionally. Old texture data can slow down loading times.

> ⚠️ **Note on Safety:** This tool modifies local configuration files only. It does not inject code into the game process. However, always keep your settings conservative and test on an account you can afford to lose. Game policies change; stay informed.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
No. This tool edits `Config.wtf` and system process priorities. It does not interact with game memory or automate gameplay. It is safe under Blizzard's ToS.
</details>

<details>
<summary>Does it work with Mac or Linux?</summary>
Currently, this tool is Windows-only. Mac users can manually apply the config changes listed in our documentation.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Yes. You can edit the `.ini` files in the `profiles` folder to customize specific cvars like `renderScale` or `shadowQuality`.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are saved in the `backups` folder within the tool's directory. Your live config remains in the WoW installation folder.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game crashes on launch** | Restore your backup from the `backups` folder. One of the cvars may be incompatible with your GPU. |
| **Textures look blurry** | Increase `renderScale` in the config file or switch to the "Balanced" profile. |
| **FPS didn't improve** | Ensure no other recording software (OBS, ShadowPlay) is conflicting. Check thermal throttling. |
| **Settings reset after update** | WoW patches often overwrite `Config.wtf`. Re-run the optimizer after every major patch. |

## 📥 Download

1.  Download the latest release archive.
2.  Extract it to a folder of your choice.
3.  Run `WowOptimizer.exe`.

👉 **[Get the latest build](https://wowfps.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Blizzard Entertainment.

<div align="center">

# TF2 FPS Optimizer

**Squeeze every frame out of Source Engine for smoother competitive play.**

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue)
![Category](https://img.shields.io/badge/category-Optimizer-green)
![License](https://img.shields.io/badge/license-MIT-yellow)
![Game](https://img.shields.io/badge/game-Team%20Fortress%202-orange)

</div>

<img src="tffpsboost.png" width="100%" alt="TF2 FPS Boost Dashboard">

Stuttering during intense payload pushes? Dropping frames when multiple pyros light up the screen? This tool strips away unnecessary Source Engine bloat, applying battle-tested launch options and console commands that prioritize raw performance over visual flair.

You get a stable framerate, lower input latency, and a cleaner competitive edge without touching your hardware.

## 🙋 Who it's for

*   **Competitive Players:** You need consistent frametimes for tracking and flick shots. Every millisecond counts.
*   **Low-End PC Owners:** Your laptop struggles to hit 60 FPS on default settings. This helps you reach playable standards.
*   **Old Hardware Revivers:** You’re running TF2 on integrated graphics or older CPUs and want to squeeze out extra life.
*   **Streamers:** You need headroom for OBS encoding without tanking your game performance.

## 💭 Why this exists

Team Fortress 2 runs on the ancient Source Engine. It’s single-threaded, poorly optimized for modern multi-core systems, and cluttered with legacy effects that nobody notices but everyone pays for in FPS. I built this after spending hours tweaking `autoexec.cfg` files and researching launch parameters that actually move the needle. This isn’t magic; it’s just removing the junk Valve left behind.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🚀 **Launch Option Presets** | Applies `-high`, `-threads`, and memory allocation flags automatically for instant CPU priority. |
| 📉 **Visual Clutter Removal** | Disables particle effects, blood decals, and dynamic shadows that kill FPS in chaotic fights. |
| ⚡ **Input Latency Reduction** | Tweaks mouse input and networking commands for snappier aim response. |
| 💾 **Config Backup & Restore** | Safely backs up your current `autoexec.cfg` so you can revert with one click if something feels off. |
| 🎮 **Resolution Scaling** | Optional 4:3 stretched resolution presets for wider player models and easier target acquisition. |
| 🧹 **Shader Cache Cleanup** | Clears outdated shader caches that cause stuttering after game updates. |
| 📊 **Before/After Comparison** | Simple overlay to monitor FPS and frametime stability during testing. |

## ⚙️ How it works

1.  **Download & Extract:** Get the latest build and unzip it to a folder of your choice.
2.  **Run as Admin:** Launch `TF2Optimizer.exe`. It needs admin rights to adjust process priority and write to the Steam directory.
3.  **Select Profile:** Choose "Competitive," "Max FPS," or "Balanced." Competitive keeps some visuals for situational awareness; Max FPS strips everything.
4.  **Apply & Launch:** Click "Apply Tweaks." The tool injects the launch options into your Steam shortcut and updates your `autoexec.cfg`.
5.  **Play:** Start TF2 through Steam. Check your FPS counter to see the improvement.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10/11 (64-bit) or Linux (Steam Deck compatible) |
| **Permissions** | Admin rights required for process priority and file writing |
| **Game** | Team Fortress 2 (installed via Steam) |
| **Anti-Cheat** | VAC compatible. These are client-side config changes, not external hacks. |

## 💡 Tips & tricks

*   **Start Conservative:** Begin with the "Balanced" profile. If you still have headroom, switch to "Max FPS."
*   **Customize `autoexec.cfg`:** The tool generates a clean config, but you can add personal binds afterward. It won’t overwrite custom lines unless you re-apply the full preset.
*   **Monitor Thermals:** Higher FPS means higher CPU usage. Ensure your cooling is adequate to prevent thermal throttling.
*   **Disable Steam Overlay:** For the absolute lowest latency, disable the Steam Overlay in Steam Settings > In-Game.
*   **Test in Idle:** Use `sv_cheats 1` and `bot_mimic 1` in a local server to test FPS stability without network variance.

> **⚠️ Anti-Cheat Note:** While these tweaks are generally safe and widely used in the community, Valve’s anti-cheat system evolves. Always test new configurations on an account you can afford to lose. This tool modifies local config files and launch parameters only; it does not inject code into the game process.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
No. This tool only modifies launch options and console commands (`autoexec.cfg`). It does not inject DLLs, read memory, or automate gameplay. These are standard optimizations used by many competitive players. However, always stay updated on VAC policies.
</details>

<details>
<summary>Does this work on Linux or Steam Deck?</summary>
Yes. The core logic applies to the Source Engine regardless of OS. The Windows executable handles Steam path detection automatically; on Linux, you may need to manually apply the launch options provided in the text output.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Currently, profiles are predefined. You can edit the generated `autoexec.cfg` manually after applying a tweak. Future updates may include a custom profile editor.
</details>

<details>
<summary>Does it cost FPS to run the optimizer?</summary>
No. The optimizer runs once to apply settings and then closes. It has zero runtime overhead while you play.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are stored in the `/backups` folder within the tool’s directory. Your live config is in your TF2 `cfg` folder, typically located at `Steam\steamapps\common\Team Fortress 2\tf\cfg`.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game won’t launch** | Revert to backup config. One of the launch options may conflict with your specific hardware. |
| **FPS didn’t improve** | Ensure you launched the game through Steam after applying tweaks. Check if V-Sync is still enabled in-game (disable it). |
| **Mouse feels weird** | The tool adjusts `m_customaccel` and raw input. Try the "Balanced" profile or reset mouse settings in TF2. |
| **Textures look broken** | Shader cache cleanup might have forced a rebuild. Let the game reload shaders; it will stutter briefly then stabilize. |

## 📥 Download

1.  Grab the latest release archive from the link below.
2.  Extract to a folder (e.g., `C:\Tools\TF2Optimizer`).
3.  Run `TF2Optimizer.exe` as Administrator.

👉 **[Get the latest build](https://tf2-fps-optimizer.goodapp.digital)**

## License

MIT License. See LICENSE file for details.

*Disclaimer: This is an unofficial independent project. It is not affiliated with, endorsed by, or connected to Valve Corporation or Team Fortress 2.*

<!-- ═══════════════════════════  HEADER  ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:5b2bd6,100:8c52ff&height=220&section=header&text=Matthias%20Peterlini&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=technical%20founder%20%C2%B7%20builder%20of%20weird%20and%20useful%20things&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=8C52FF&center=true&vCenter=true&width=620&lines=Building+my+own+OS+in+Rust+%F0%9F%A6%80;Designing+PCBs+in+KiCad+%E2%9A%A1;Shipping+AI+products+with+ticly+%F0%9F%A4%96;Making+a+horror+game+on+Roblox+%F0%9F%8E%A2;From+Rovereto%2C+Italy+%F0%9F%87%AE%F0%9F%87%B9" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://ticly.it"><img src="https://img.shields.io/badge/ticly.it-8c52ff?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://matthiaspeterlini.tech"><img src="https://img.shields.io/badge/matthiaspeterlini.tech-1a1a2e?style=for-the-badge&logo=firefoxbrowser&logoColor=8c52ff"/></a>
  <a href="mailto:matthias.peterlini@gmail.com"><img src="https://img.shields.io/badge/Email-1a1a2e?style=for-the-badge&logo=gmail&logoColor=8c52ff"/></a>
  <img src="https://komarev.com/ghpvc/?username=matthias-peterlini&style=for-the-badge&color=8c52ff&label=PROFILE+VIEWS"/>
</p>

<br>

<!-- ═══════════════════════════  ABOUT  ═══════════════════════════ -->
## `> whoami`

```rust
struct Matthias {
    location:   &'static str,
    studying:   &'static str,
    building:   Vec<&'static str>,
    hardware:   Vec<&'static str>,
    motto:      &'static str,
}

impl Matthias {
    fn new() -> Self {
        Self {
            location: "Rovereto, Trentino 🇮🇹",
            studying: "Automation @ Istituto Marconi",
            building: vec!["ticly", "justapps", "justOS", "Oxbeat", "Happyphobia"],
            hardware: vec!["ESP32", "KiCad PCBs", "mBot Ranger (RoboCup)"],
            motto:    "If it doesn't exist yet, build it.",
        }
    }
}
```

- 🟣 Founder of **[ticly](https://ticly.it)** — an ecosystem of products: **ticly AI**, **ticly maps**, **ticly OS** and a **ticly mini PC**
- 🧩 Building **[justapps](https://github.com/justapps-it)** — justOS, justUi, JustCode, JustShare, JustClip, JustConvert, JustChords and more
- 🦀 Writing operating systems and audio tools in **Rust**
- ⚡ Designing my own boards in **KiCad** — currently a stackable 4-PCB ESP32 Bluetooth speaker
- 🤖 Training for **RoboCup Junior**

<br>

<!-- ═══════════════════════════  PROJECTS  ═══════════════════════════ -->
## `> ls ~/projects`

<!-- ─────────────── justapps ─────────────── -->
<p align="center">
  <a href="https://www.justapps.it"><img src="https://www.justapps.it/favicon.svg?v=8" width="72"/></a>
</p>
<h2 align="center">justapps</h2>

<p align="center"><i>Simple, focused, open-source apps. No ads, no mandatory accounts. justOS is the home they all live in.</i></p>

<p align="center">
  <a href="https://www.justapps.it"><img src="https://img.shields.io/badge/justapps.it-FF5A1F?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://justos.dev"><img src="https://img.shields.io/badge/justos.dev-141414?style=for-the-badge&logo=rust&logoColor=FF5A1F"/></a>
  <a href="https://github.com/justapps-it"><img src="https://img.shields.io/badge/@justapps--it-141414?style=for-the-badge&logo=github&logoColor=FF5A1F"/></a>
</p>

<!-- ─────────────── justOS (inside justapps) ─────────────── -->
<h3 align="center"><img src="assets/logos/justos.png" width="28"/>&nbsp; justOS — the flagship</h3>

<p align="center">
  <a href="https://github.com/justapps-it/justOS"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/brand/justos-banner.png" width="100%"/></a>
</p>

<p align="center">
  <b>An x86-64 operating system written from scratch in Rust.</b><br>
  Own bootloader, kernel, file system, drivers and desktop. Firefox, Linux apps and Windows apps run on top.
</p>

<p align="center">
  <a href="https://github.com/justapps-it/justOS"><img src="https://img.shields.io/badge/View_on_GitHub-8c52ff?style=for-the-badge&logo=github&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/100%25-Rust-0d0d14?style=for-the-badge&logo=rust&logoColor=8c52ff"/>
  <img src="https://img.shields.io/badge/license-GPL--3.0-0d0d14?style=for-the-badge"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/scrivania.png" width="85%"/>
</p>

- 🧱 **Nothing borrowed.** No Linux, Unix or Windows code and no third-party crates: just Rust `core` and `alloc`
- 🚀 **JustBoot** loaders for BIOS and UEFI; one image boots from USB, disk or live CD
- 💾 Its own file system (**JustFS**) and pluggable drivers for NVMe, SATA, USB, network cards, HD Audio and ACPI
- 🏝️ A **dynamic bar** that morphs into the dock, app search, control center, lock screen, notifications and music player
- 🐧 **Linux compatibility** with an in-kernel Wayland compositor: Firefox ESR, GTK 3 and `.deb` installs work
- 🪟 **Windows apps** start with a double-click through Wine 10
- 🛒 App store with LibreOffice, GIMP, Blender and more, plus A/B updates, phone-style permissions and a ~60 MiB idle desktop
- 📱 **JustOS Connect** pairs your Android phone for file sharing, remote control and notifications

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/lanciatore.png" width="100%"/><br><sub>Launchpad</sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/centro-controllo.png" width="100%"/><br><sub>Control center</sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/programmi-windows.png" width="100%"/><br><sub>Windows programs</sub></td>
</tr>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/negozio.png" width="100%"/><br><sub>App store</sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/blender.png" width="100%"/><br><sub>Blender</sub></td>
<td width="33%"><img src="https://raw.githubusercontent.com/justapps-it/justOS/main/docs/screenshots/blocco.png" width="100%"/><br><sub>Lock screen</sub></td>
</tr>
</table>

### 🧩 The other apps

| | App | What it does |
|:-:|---|---|
| 📱 | **[justOS Link](https://link.justos.dev)** | Pairs your Android phone with justOS: files both ways, trackpad and keyboard, screen mirroring, notifications and clipboard, encrypted on your own network |
| <img src="assets/logos/justcode.png" width="44"/> | **[justCode](https://code.justapps.it)** | AI coding IDE for the terminal and desktop; an orchestrator hands tasks to parallel sub-agents |
| <img src="assets/logos/justconvert.png" width="44"/> | **[justConvert](https://convert.justapps.it)** | Converts any file to any format, right in the browser |
| <img src="assets/logos/justclip.png" width="44"/> | **[justClip](https://clip.justapps.it)** | Watches a Twitch or YouTube chat, finds the peaks and cuts subtitled horizontal and vertical clips |
| <img src="assets/logos/justshare.png" width="44"/> | **[justShare](https://share.justapps.it)** | End-to-end encrypted phone-to-phone sharing over Wi-Fi, with a code, or offline through the camera |
| <img src="assets/logos/justchords.png" width="44"/> | **[justChords](https://chords.justapps.it)** | Chord sheets made interactive: transpose, capo hints, diagrams, stage mode, tuner and metronome |
| 🎨 | **[justUi](https://ui.justapps.it)** | Glass-style UI components for React, SwiftUI and Jetpack Compose |
| ⛏️ | **[justSmp](https://justsmp.it)** | Minecraft Java survival server with economy, shops and player auctions |

**Open source**

<p align="center">
  <a href="https://github.com/justapps-it/JustCode"><img src="assets/cards/justapps-it-JustCode.svg" width="49%" /></a>
  <a href="https://github.com/justapps-it/JustConvert"><img src="assets/cards/justapps-it-JustConvert.svg" width="49%" /></a>
  <a href="https://github.com/justapps-it/JustClip"><img src="assets/cards/justapps-it-JustClip.svg" width="49%" /></a>
  <a href="https://github.com/justapps-it/JustShare"><img src="assets/cards/justapps-it-JustShare.svg" width="49%" /></a>
  <a href="https://github.com/justapps-it/JustChords"><img src="assets/cards/justapps-it-JustChords.svg" width="49%" /></a>
  <a href="https://github.com/justapps-it/justUi"><img src="assets/cards/justapps-it-justUi.svg" width="49%" /></a>
</p>

<br>

### 📦 More repos

<p align="center">
  <a href="https://github.com/matthias-peterlini/Oxbeat"><img src="assets/cards/matthias-peterlini-Oxbeat.svg" width="49%" /></a>
  <a href="https://github.com/matthias-peterlini/Oxbeat-beats"><img src="assets/cards/matthias-peterlini-Oxbeat-beats.svg" width="49%" /></a>
  <a href="https://github.com/matthias-peterlini/TVos"><img src="assets/cards/matthias-peterlini-TVos.svg" width="49%" /></a>
  <a href="https://github.com/matthias-peterlini/chordly"><img src="assets/cards/matthias-peterlini-chordly.svg" width="49%" /></a>
</p>

### 🧪 Other projects

| Project | What it is | Stack |
|---|---|---|
| **BeatBox FX v3** | ESP32 Bluetooth speaker on 4 stackable PCBs | ESP32 · KiCad |
| **Vento** | In-browser navigation app with Italian voice guidance | Google Maps JS API |
| **Happyphobia** | First-person horror game in a theme park gone wrong | Roblox · Luau |
| **Nexus MC** | Space/End-themed Minecraft network (co-owner) | Paper · Java plugins |

<br>

<!-- RECENT:START -->
### 🔭 Recently active

- [justapps-it/justOS](https://github.com/justapps-it/justOS) · updated 5 minutes ago
- [matthias-peterlini/Registro-Pro](https://github.com/matthias-peterlini/Registro-Pro) · updated 8 hours ago
- [justapps-it/justBrowse](https://github.com/justapps-it/justBrowse) · updated 1 day ago
- [matthias-peterlini/Shell-Cam](https://github.com/matthias-peterlini/Shell-Cam) · updated 1 day ago
- [ticly-it/TrentinoScuole](https://github.com/ticly-it/TrentinoScuole) · updated 3 days ago

<sub>Auto-updated on 2026-12-31</sub>
<!-- RECENT:END -->

<!-- ═══════════════════════════  STACK  ═══════════════════════════ -->
## `> cat stack.toml`

<p align="center">
  <b>Languages</b><br><br>
  <img src="https://skillicons.dev/icons?i=rust,js,ts,html,css,python,java,lua&theme=dark" />
</p>

<p align="center">
  <b>Systems & Tools</b><br><br>
  <img src="https://skillicons.dev/icons?i=arch,linux,tauri,nodejs,git,github,vscode,vercel&theme=dark" />
</p>

<p align="center">
  <b>Design & Hardware</b><br><br>
  <img src="https://skillicons.dev/icons?i=figma,blender,arduino,raspberrypi&theme=dark" />
  <br><br>
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hyprland-00A4CC?style=for-the-badge&logo=hyprland&logoColor=white"/>
  <img src="https://img.shields.io/badge/Roblox_Studio-00A2FF?style=for-the-badge&logo=robloxstudio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Makeblock-8c52ff?style=for-the-badge&logo=probot&logoColor=white"/>
</p>

<br>

<!-- ═══════════════════════════  STATS  ═══════════════════════════ -->
## `> git log --stats`

<p align="center">
  <img src="https://streak-stats.demolab.com?user=matthias-peterlini&theme=tokyonight&background=0d0d14&ring=8c52ff&fire=8c52ff&currStreakLabel=8c52ff&sideLabels=c9c9d9&dates=6b6b80&border=2a2240" />
</p>

<br>

<!-- ═══════════════════════════  ORGS  ═══════════════════════════ -->
## `> echo $ORGS`

<p align="center">
  <a href="https://github.com/ticly-it"><img src="https://img.shields.io/badge/@ticly--it-0d0d14?style=for-the-badge&logo=github&logoColor=8c52ff"/></a>
  <a href="https://github.com/justapps-it"><img src="https://img.shields.io/badge/@justapps--it-0d0d14?style=for-the-badge&logo=github&logoColor=8c52ff"/></a>
</p>

<br>

<p align="center">
  <i>"Building useful things and learning in public."</i>
</p>

<!-- ═══════════════════════════  FOOTER  ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8c52ff,50:5b2bd6,100:0d0d14&height=120&section=footer" width="100%"/>
</p>

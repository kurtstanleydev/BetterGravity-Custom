<div align="center">

<img src="docs/images/logo.png" alt="BetterGravity Custom Edition" width="112" />

<h1>BetterGravity &mdash; Custom Edition</h1>

<p><em>Day-one Antigravity 2.16 runtime fixes, Apple-fluid spring motion, crystal-clear HiDPI snipping, and an online cross-platform bootstrapper — built on top of upstream BetterGravity.</em></p>

<p>
  <a href="#why-this-custom-edition-exists">Why This Fork</a>
  &nbsp;&middot;&nbsp;
  <a href="#included-plugins--themes">Plugins &amp; Themes</a>
  &nbsp;&middot;&nbsp;
  <a href="#under-the-hood">How It Patches</a>
  &nbsp;&middot;&nbsp;
  <a href="#build--dev">Build &amp; Dev</a>
</p>

<br />

<img src="docs/images/home.png" alt="BetterGravity Custom Workspace inside Google Antigravity" width="660" />

</div>

---

> Built on top of the open-source [YashjitPal/BetterGravity](https://github.com/YashjitPal/BetterGravity) modification platform for the standalone **Google Antigravity 2.x** desktop app (`Antigravity.exe` / `Antigravity.app`).

## Why This Custom Edition Exists

When Antigravity `2.15` and `2.16` shipped, loopback frame separation and transient setup windows broke stock patches with blank startup screens, nested attachment bubbles, blurry snips, and scroll jitter. This **`v3.0.1`** edition fixes those issues at the runtime and CSS layers while adding tactile polish:

| Pain Point Solved | What Changed in Custom Edition |
| :--- | :--- |
| **Antigravity 2.15–2.16 Blank Startup** | Ignores `data:text/html` loading overlays, isolates transient `ideInstall/wizard` and WSL `provisionSplash` windows, and normalizes `127.0.0.1` / `localhost` / `[::1]` loopback origins |
| **Broken Patch After Auto-Updates** | Reliable `needs-repatch` state inspection + bundled `repair.cjs` auto-update recovery guardian |
| **Stale Offline Installers** | Native **Windows (WPF)**, **macOS (SwiftUI)**, **Linux (GTK4)**, and **Electron** installers dynamically fetch the latest runtime from GitHub with SHA-256 verification, local caching, offline fallback, and a live `SYNCING / LATEST / OFFLINE` pill |
| **Stiff Controls & Scroll Jitter** | Apple-style spring physics & tactile haptics on the thinking-effort slider, hover-intent tooltip delays, removal of `content-visibility` scroll stutter, and zero redundant Chat/Work tab tooltips |
| **Broken Bubbles & Blurry Snips** | Crystal-clear HiDPI screen snipping without blur artifacts, fixed double-nested attachment cards & chevron overlap across `gemini-app` and `cupertino-dark` |
| **Over-Eager YOLO Plugin** | Prevents `yolo` from auto-skipping interactive multiple-choice user questions |

## Included Plugins & Themes

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Workspace Redesign &amp; Custom Themes</h3>
      <p>Willow-inspired sidebar navigation (Chat, Work, Skills, Scheduled Tasks, Pets) plus hand-tuned CSS themes: <code>cupertino-dark.css</code>, <code>catppuccin-turbo.css</code>, and <code>midnight.css</code>.</p>
      <ul>
        <li><strong>gemini-api-key (BYOK)</strong> — Personal Gemini keys + raw thinking tokens</li>
        <li><strong>gemini-live</strong> — Watercolor shader orb &amp; audio cues</li>
        <li><strong>discord-rich-presence</strong> — Live status with zero code leakage</li>
        <li><strong>compact</strong> &amp; <strong>fork-chat</strong> — Context compaction &amp; chat branching</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>In-App Browser, Computer Use &amp; Pets</h3>
      <p>Embedded browser tools, autonomous Windows UI actions with approval gates, and animated desktop companion pets.</p>
      <img src="docs/images/browser-showcase.gif" alt="In-App Browser and Computer Use" width="100%" />
      <br /><br />
      <img src="docs/images/pets.gif" alt="Animated Companion Pet" width="220" />
    </td>
  </tr>
</table>

## Under the Hood

Antigravity serves its entire desktop UI over a local loopback HTTP server spawned by a thin `app.asar` launcher. BetterGravity preserves the stock bundle as `_app.asar`, injects a fault-tolerant runtime bootstrapper that loads enabled themes and plugins, and falls back to stock Antigravity if anything throws. Uninstalling restores `_app.asar` byte for byte.

## Build & Dev

Requires **Node.js 22+** and **pnpm 10+**.

```bash
git clone https://github.com/kurtstanleydev/BetterGravity-Custom.git
cd BetterGravity-Custom
pnpm install

pnpm dev                  # Safe preview of the installer UI (never touches Antigravity)
pnpm typecheck            # Type-check all workspace packages
pnpm test                 # Run Vitest suite
pnpm build                # Build runtime, patcher & installer bundles
pnpm patch                # Patch a local Antigravity installation
```

<details>
<summary><strong>Native Installer Build Targets &amp; Monorepo Map</strong></summary>

```bash
pnpm build:installer:win          # Portable Electron Windows installer
pnpm build:installer:native:win   # Native .NET 9 WPF Windows bootstrapper
pnpm build:installer:native:mac   # Native SwiftUI macOS bootstrapper
pnpm build:installer:native:linux # Native GTK4 Linux bootstrapper
```

```text
apps/        installer (Electron) · installer-windows (WPF) · installer-macos (SwiftUI) · installer-linux (GTK4)
packages/    patcher · runtime · plugin-api · theme-api · marketplace · shared
community/   themes & plugins (gemini-app, computer-use, in-built-browser, pets, gemini-live, yolo, etc.)
docs/        architecture, installation, theme & plugin guides
```

</details>

MIT License. Independent community project — not affiliated with or endorsed by Google.

<div align="center">

<img src="docs/images/logo.png" alt="BetterGravity Custom Edition Logo" width="120" />

<h1>BetterGravity — Custom Edition</h1>

<p><strong>Enhanced desktop runtime, Apple-fluid workspace UX, and Antigravity 2.16+ compatibility build.</strong></p>

<p>
  <a href="#whats-enhanced-in-this-custom-edition">Custom Enhancements</a>
  &nbsp;&middot;&nbsp;
  <a href="#included-plugins--themes">Plugins &amp; Themes</a>
  &nbsp;&middot;&nbsp;
  <a href="#how-it-works">How It Works</a>
  &nbsp;&middot;&nbsp;
  <a href="#development--building">Build &amp; Dev</a>
</p>

<br />

<img src="docs/images/home.png" alt="BetterGravity Custom Workspace inside Google Antigravity" width="800" />

</div>

---

> **Upstream Credit:** Built on top of the open-source [YashjitPal/BetterGravity](https://github.com/YashjitPal/BetterGravity) modification platform for the standalone **Google Antigravity 2.x** desktop application (`Antigravity.exe` / `Antigravity.app`). This custom edition (`v3.0.1`) ships day-one Antigravity `2.15–2.16` runtime fixes, cross-platform online bootstrapping, and deep tactile UI refinements.

## What's Enhanced in This Custom Edition

| Area | Custom Improvements (`v3.0.0` – `v3.0.1`) |
| :--- | :--- |
| **Antigravity 2.16.0 Lifecycle** | Hardened main-window tracking against transient setup wizards (`ideInstall/wizard`), WSL provisioning splashes (`provisionSplash`), and `data:text/html` loading overlays that previously caused blank-window crashes |
| **Loopback Origin Normalization** | Unified CSP relaxation and source interceptor matching across `127.0.0.1`, `localhost`, and `[::1]`, plus reliable `needs-repatch` detection and bundled `repair.cjs` auto-update recovery |
| **Online Bootstrapper Engine** | Native installers on **Windows (WPF)**, **macOS (SwiftUI)**, **Linux (GTK4)**, and **Electron** pull the latest patcher manifests from GitHub with SHA-256 verification, atomic local caching, offline fallback, and a live `SYNCING / LATEST / OFFLINE` status pill |
| **Apple-Fluid Workspace UX** | Tactile spring dynamics on the thinking-effort slider, frosted glass hover states, hover-intent tooltip delays, removal of `content-visibility` scroll jitter, and elimination of noisy tab hover tooltips |
| **HiDPI Screen Snipping** | Crystal-clear HiDPI capture with snipper blur removed, deduplicated collapse toggles, and cleaner compact conversation spacing |
| **Bubble & Attachment Layout** | Fixed double-card nesting, chevron overlap on short messages, and full-width stretching across `gemini-app` and `cupertino-dark` themes |
| **Safer YOLO Automation** | Prevents the `yolo` plugin from auto-skipping interactive multiple-choice user prompts |

## Included Plugins & Themes

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Revamped Gemini Workspace &amp; Themes</h3>
      <p>Willow-inspired sidebar navigation (Chat, Work, Skills, Scheduled Tasks, Pets) plus custom CSS themes including <code>cupertino-dark.css</code>, <code>catppuccin-turbo.css</code>, and <code>midnight.css</code>.</p>
    </td>
    <td width="50%" valign="top">
      <h3>In-App Browser &amp; Computer Use</h3>
      <p>Embedded browser tooling and autonomous Windows desktop action runners with approval gates and live cursor overlays.</p>
      <img src="docs/images/browser-showcase.gif" alt="In-App Browser and Computer Use" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Desktop Companion Pets</h3>
      <p>Animated sprite companions and a hatch-pet skill pipeline with sprite-atlas validation and preview rendering.</p>
      <img src="docs/images/pets.gif" alt="Animated Companion Pet" width="260" />
    </td>
    <td width="50%" valign="top">
      <h3>Power-User Plugins</h3>
      <ul>
        <li><strong>gemini-api-key (BYOK)</strong> — Use personal Gemini API keys and stream raw thinking tokens</li>
        <li><strong>gemini-live</strong> — Watercolor shader orb and voice session cues</li>
        <li><strong>discord-rich-presence</strong> — Live session status with zero code leakage</li>
        <li><strong>compact</strong> &amp; <strong>fork-chat</strong> — Context compaction and conversation branching</li>
      </ul>
    </td>
  </tr>
</table>

## How It Works

Google Antigravity serves its entire desktop UI over a local loopback HTTP server started by a thin `app.asar` launcher. BetterGravity backs up the original `app.asar` to `_app.asar`, injects a fault-tolerant bootstrapper that loads the runtime + enabled themes/plugins, and immediately falls back to stock Antigravity if anything throws. Uninstalling restores `_app.asar` byte for byte.

## Monorepo Layout

```text
apps/
├── installer/           # Cross-platform Electron installer UI (Vite + TS)
├── installer-windows/   # Native .NET 9 WPF Windows bootstrapper
├── installer-macos/     # Native SwiftUI macOS bootstrapper
└── installer-linux/     # Native Python/GTK4 Linux bootstrapper
packages/                # Core patcher, runtime, plugin-api, theme-api, marketplace, shared
community/               # Curated themes, plugins (gemini-app, computer-use, pets, etc.) & catalog
examples/                # Type-checked reference plugins (session-timer, ui-showcase)
docs/                    # Architecture, installation, theme & plugin authoring guides
```

## Development & Building

Requires **Node.js 22+** and **pnpm 10+**.

```bash
git clone https://github.com/kurtstanleydev/BetterGravity-Custom.git
cd BetterGravity-Custom
pnpm install

pnpm dev                  # Preview installer UI safely without touching Antigravity
pnpm test                 # Run Vitest suite across workspace packages
pnpm typecheck            # Type-check all workspace packages
pnpm build                # Build runtime, patcher, and installer bundles
```

### Platform Installer Builds

```bash
pnpm build:installer:win          # Portable Electron Windows installer
pnpm build:installer:native:win   # Native WPF Windows installer
pnpm build:installer:native:mac   # Native SwiftUI macOS installer
pnpm build:installer:native:linux # Native GTK4 Linux installer
```

### Patch Against a Local Antigravity Installation

```bash
pnpm patch
```

## License

Released under the [MIT License](LICENSE). BetterGravity is an independent community project and is not affiliated with or endorsed by Google.

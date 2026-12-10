# Piglett

**Piglett** is a cross-platform distributed Blender render farm desktop application built with **Electron**, **Vue 3**, and a native **Go Core** engine.

Turn idle macOS, Windows, and Linux machines on your local network into a coordinated Cycles CPU/GPU render pool without complex server setup.

## Key Features

- **Zero-Config LAN Discovery & Secure Pairing:** Automatically discovers active render pools on local Wi-Fi via UDP broadcast, or connects directly via fingerprinted HTTPS links with **pinned TLS** and pairing codes.
- **Native Hardware & Blender Probing:** Detects local Blender installations (including macOS `.app` bundle resolution), saves multiple Blender versions in `userData`, and probes available **Cycles CPU and GPU** render devices.
- **Durable Distributed Frame Scheduling:** Packages `.blend` project folders into transferable ZIP archives, validates Blender version compatibility across workers, distributes frames reliably, and collects finished renders into the host's output folder.
- **Hybrid Electron + Go Architecture:** Electron manages the desktop UI and Go Core binary lifecycle; all networking, TLS, archive packaging, and Blender process orchestration run natively in Go behind a token-protected localhost control API.

## Architecture

```text
Piglett/
  app/                 Electron + Vue 3 desktop UI, preload boundary, and Core supervisor
  Core/                Native Go engine (UDP discovery, pinned TLS, Blender probing, frame scheduler)
  tooling/             Root build and verification scripts
```

## Setup & Development

Requires **Node.js**, **npm**, and **Go 1.26+**.

```bash
cd app && npm install
cd ..
npm run check
npm run dev
```

- `npm run dev` compiles the native Go Core binary and launches Electron.
- `npm run build` compiles Core and bundles the Electron application.
- `npm run build:mac`, `npm run build:win`, and `npm run build:linux` create platform installers for the current OS and architecture.

## How It Works

1. **Configure Blender:** Open **Settings**, add one or more local Blender installations, and select an active Cycles CPU or GPU render device.
2. **Host a Pool:** Choose a project folder, select the main `.blend` file, pick an output folder and scheduler, and share the local link and pairing code.
3. **Connect Workers:** Other machines on the same Wi-Fi discover the pool automatically (or paste its fingerprinted link), verify a matching Blender version, enter the pairing code, and start rendering frames.

# Hi, I’m Sylvain 👋

I’m an IT professional based in Bordeaux, France, and above all a **problem solver**. A blank page, an unfamiliar technology or a system too complex to grasp at first sight: that’s exactly where I like to start digging.

I design, build and operate my own systems, from firmware on a microcontroller to the network, Linux servers and applications behind it. I enjoy working across those layers because a problem in one often makes more sense once you understand the others. And I love making things talk to each other: that’s how home automation became my favourite playground.

### 🧭 At a glance

- 🎯 **Product Owner mindset:** every need becomes a user story, every story a small, shippable step
- 🔐 **Security first:** Zero Trust, secrets management, encryption everywhere
- ☕ **Java developer at heart:** a fifteen-year-old platform that grew into a plugin framework
- 🐧 **Linux on every server:** from bare metal to containers and services
- 🔗 **Systems thinker:** code, services, machines and the house itself form one system. Every change is planned, because it ripples through all the others
- 📦 **Open source at the heart of my GitHub:** [Ubuntu for the ROCK 5B+](https://github.com/vant0m/ubuntu-rockchip-rock-5-b-plus), [Debian for the NanoPi Zero2](https://github.com/vant0m/nanopi-zero2-debian) and [Shy Safari](https://github.com/vant0m/shy-safari)

---

## 🚀 My main project: from one sentence to production

> 🚧 **Work in progress.** This is the project I’m putting most of my time into.

💍 **One toolchain to rule them all.** I’m building a chain of tools that takes an idea all the way to a running application. It stands on my Java framework and brings together the hybrid AI fleet and the provisioning plugins you’ll find further down.

It follows the way I approach any project: needs written down with acceptance criteria, split into increments small enough to finish, test and ship. **Small steps, but always forward.**

This pipeline puts that method on rails. I type a plain request such as *“I want an accounting application”*, and a chain of specialized AI agents turns it into a running, tested and secured application. The agents do the work. **I stay the Product Owner:** nothing gets built before I’ve approved the stories, and nothing reaches production without my go-ahead.

```mermaid
flowchart TB
    REQ["💬 I want an accounting application"] --> A1

    subgraph PLAN ["🧭 Plan"]
        A1["🔍 Analysis"] --> A2["✂️ User stories<br/>+ acceptance criteria"] --> A3{"👤 PO review"}
    end

    A3 -- "rework" --> A2
    A3 -- "approved, one story at a time" --> B1

    subgraph BUILD ["🏗️ Build: one story per loop"]
        B1["📐 Design<br/>+ threat model"] --> B2["🧪 Tests written from<br/>acceptance criteria"] --> B3["⌨️ Implementation"] --> B4{"🔎 Independent review<br/>code + security"}
    end

    B4 -- "changes needed" --> B3
    B4 -- "approved" --> C1

    subgraph DELIVER ["🚚 Deliver"]
        C1["🔧 CI: build once<br/>SAST, dependency and secret scans"] --> C2["🧱 Ephemeral integration env<br/>VM / container, FQDN, TLS, Vault"] --> C3["✅ Acceptance and security tests"] --> C4{"👤 Promotion gate"} --> C5["🎭 Pre-production"] --> C6["🌍 Production"]
    end

    C3 -- "fails" --> B3
    C6 --> OBS["📊 Monitoring"]
    OBS -. "feedback into the backlog" .-> A2
```

<details>
<summary><b>🔍 How it works, step by step</b></summary>

1. 🧭 **Plan.** Agents analyse the request and break it down into user stories, each with acceptance criteria. I review the backlog before anything is built.
2. 🏗️ **Build, one story at a time.** No big bang. For each story, agents design the change and model its threats, write the tests from the acceptance criteria *before* the code, then implement it. A separate agent reviews the code and its security, so the agent that wrote the code never grades its own work. A failed review sends the story back.
3. 🚚 **Deliver.** CI builds the artifact once and scans it (static analysis, vulnerable dependencies, leaked secrets). The pipeline then creates a short-lived integration environment: a VM or container with its own dynamic FQDN such as `accounting-1234.integ.example`, a TLS certificate from the internal PKI and secrets injected from Vault. Acceptance and security tests run against it, and the environment is torn down afterwards.
4. 🎚️ **Promote.** After my approval, the *same* artifact moves to pre-production, then production. Only the configuration changes between environments, and each step can be rolled back.
5. 📊 **Learn.** Monitoring in production feeds new stories back into the backlog, and the loop starts again.

</details>

🔜 **Stay tuned:** building blocks of this toolchain will find their way here, step by step.

---

## 🛡️ Security at the core

Security isn’t a layer I add at the end. It shapes how services are built, how they talk to each other and how I watch over them.

- 🔑 **Secrets management.** Credentials, tokens and certificates live in **Vault**, not in config files. Services fetch only what they need, when they need it.
- 🧱 **Zero Trust.** I segment networks, limit what each service is allowed to do and automate certificate renewal through an internal PKI.
- 🔒 **Encryption everywhere.** WireGuard secures remote access, and off-site backups follow a one-way rule: data is pushed out, nothing on the remote side can reach back in. Every machine’s disks are encrypted, whatever the operating system: Linux, macOS or Windows.
- 🚪 **No open doors** *(next step)*. My less critical services will be published through Cloudflare Tunnel and Cloudflare Access, automated with [DockFlare](https://github.com/ChrispyBacon-dev/DockFlare): no inbound port opened, and an identity check before anyone reaches a service.
- 👁️ **Detect, analyse, act** *(in progress)*. Today, monitoring and logs tell me when something behaves unexpectedly. Next comes a dedicated detection and response stack, fed by the indexed memory of everything my systems do, that correlates events across the network and reacts on its own.

---

## 📦 Open source: second lives and fresh starts

Two of my public repositories started as someone else’s work: one had been archived, the other was a hackathon prototype. Picking up code I didn’t write, understanding it and making it reliable is exactly the kind of challenge I enjoy. The third one I started from scratch: upstream support for a tiny board, turned into a complete Debian system.

### 🪨 [ubuntu-rockchip-rock-5-b-plus](https://github.com/vant0m/ubuntu-rockchip-rock-5-b-plus)
*Forked from [Joshua-Riek/ubuntu-rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip), archived in April 2026.*

Ready-to-flash Ubuntu images for the **Radxa ROCK 5B+** (Rockchip RK3588). The original project supported about thirty boards. I narrowed it down to the one I can test end to end, and kept it alive for the new Ubuntu releases.
- 🐧 Brought it to **Ubuntu 26.04 LTS and 26.10**, on Ubuntu’s own kernels (7.0, then 7.3) and **mainline U-Boot**
- 🧹 Added a slimmed-down “server diet” image and a hardware diagnostics script
- 💽 First-boot installer to eMMC, NVMe or another disk
- 🔐 No public login: the default password expires at first login, and once an SSH key is provided, SSH only accepts keys from the very first boot *(new in 1.2.0, not yet tested on hardware)*
- 🔧 CI and versioned releases, built by **GitHub Actions**
- **Stack:** mainline U-Boot • Ubuntu archive kernels and packages • dracut • cloud-init • QEMU • GitHub Actions

### 🐧 [nanopi-zero2-debian](https://github.com/vant0m/nanopi-zero2-debian)
*Written from scratch, on top of the board support that landed upstream in Linux and U-Boot in 2025.*

Debian 13 “trixie” for the **FriendlyElec NanoPi Zero2** (Rockchip RK3528A), a 45 × 45 mm headless board, on a **mainline Linux 7.3** kernel and **U-Boot v2026.10** instead of the vendor’s 6.1 kernel.
- 📦 The kernel ships as ordinary Debian packages and Debian’s own tools write the boot menu, so the board is updated like any other Debian machine
- 📌 Reproducible: every version pinned, every download checked (tag commits, SHA-256 of the Rockchip firmware blobs)
- ✅ First release, **v0.1.0**: boots from microSD and from eMMC, tested on two boards; Ethernet, Wi-Fi, USB (host and USB-C device mode) and the watchdog work
- 🔍 Brought up **without a serial console**, since my boards have no debug UART. I built a diagnostic image instead: each boot tries the next kernel variant, U-Boot records how far it got and, after a reset, recovers the stuck kernel’s log from RAM
- 🐛 **Fixed a mainline kernel crash.** That log showed the kernel dying in the Rockchip power-domain driver, which switched off RK3528 power domains that cannot actually be switched off. I tested both fixes discussed on the linux-rockchip mailing list on the board, and added one for a clock released without ever being taken
- 💾 **Fixed the microSD.** Some cards failed under load at full speed: the driver fell back on a sampling phase that doesn’t suit this board. After comparing four phases on the board, a one-line device tree fix lets the card read 1 GiB without a single error
- 🩹 Five kernel patches in all, PCIe for the M.2 slot included, tested on two boards and on their way upstream
- 🔧 CI on native arm64 runners, QEMU boot tests, ShellCheck and actionlint, GitHub Releases
- **Stack:** mainline Linux • U-Boot • Rockchip rkbin • Debian 13 • mmdebstrap • QEMU • Docker • GitHub Actions

### 🦁 [shy-safari](https://github.com/vant0m/shy-safari)
*Forked from [teacherdotdev/shy-safari](https://github.com/teacherdotdev/shy-safari), a 2026 EdTech-a-thon prototype by Duncan A. Johnson and Elliot Roe.*

A classroom noise monitor that rewards quiet: animals come out while the room stays calm and hide when it gets loud. I maintain it so that schools can rely on it over the long term.
- 🎄 New scenes and features, such as the Christmas village and its sleigh ride
- ✅ Typecheck, tests, lint and build on every change, Conventional Commits, versioned releases with a GitHub Release page for each
- ☁️ Optional sync between computers, built on a **Cloudflare Worker** and a **D1** database, with sign-in through **Cloudflare Access**
- 🔐 My own deployment runs on Cloudflare Workers, behind Cloudflare Access
- 🧪 Every new release deploys itself to a public demo, [demo.shy-safari.vant0m.dev](https://demo.shy-safari.vant0m.dev): its own Worker, one shared login, kept away from search engines
- **Stack:** Svelte 5 • SvelteKit • TypeScript • Bun • Vite • Tailwind CSS • Cloudflare Workers / D1 / Access

---

## 🗂️ More about me

<details>
<summary><b>☕ A Java platform, fifteen years in the making</b></summary>

I’ve modernized a Java codebase that started on Java 6, taking it through Java 17 and on to Java 21. Over time, it grew into a framework, a runtime that loads and schedules plugins, and a family of applications. They share services for authentication, database access, monitoring and messaging. Every message travels over standard protocols, MQTT or AMQP, so any component can talk to any other.

The platform grew out of things I wanted to do myself. One plugin builds containers and VMs on Proxmox automatically, through Terraform. Next, it will hook into Caddy and Traefik so that every new machine gets its own FQDN: the building block behind my integration environments. Another plugin manages energy as a whole, from electricity and heating to solar panels and batteries, shedding or adjusting loads to match actual needs as closely as possible. I also build the interfaces people use to work with these systems, including React and TypeScript applications for infrastructure monitoring and inventory.

</details>

<details>
<summary><b>🏗️ Infrastructure I run myself</b></summary>

My infrastructure spans several servers in different form factors, split into zones that each have their own role:

- 🏠 **Internal network.** A router and managed switches segment the network into VLANs. Behind them: Proxmox compute nodes, a ZFS-based NAS, dedicated CI runners, a mixed fleet of AI inference nodes and ARM single-board computers.
- 🌍 **Exposed zone.** Services reachable from the internet sit behind a second, separate router, on their own dedicated machines. They stay apart from the internal network.
- 🛡️ **Bastion.** A dedicated, hardened device is the only bridge between the two zones. When an exposed service needs heavier processing, such as image recognition for my photo library, it reaches the internal GPU node through the bastion and nowhere else.
- ☁️ **Off-site.** A remote server and cloud VPSs hold off-site backups and host what has to stay online even when home doesn’t.

I use Proxmox for virtualization, and Prometheus and Grafana to see how everything behaves over time. Services run on Podman with systemd Quadlet, and still partly on Docker: the goal is 100% Podman, whose rootless, daemon-free design removes a whole class of security risks.

</details>

<details>
<summary><b>🔄 Data that moves safely</b></summary>

Data in my infrastructure follows a defined path. It arrives on a service node, gets used there, is replicated to dedicated backup storage, and is then copied off-site, encrypted and checked at every step. Each transfer is automated, verified and recoverable.

The tools I build are the cogs in that machine: bidirectional cloud sync, version history and encrypted backups across local and off-site storage. The backup software authenticates the manifest and checks the contents during restore. For the sync engine, I test what happens when the process is killed halfway through an operation and has to recover on restart.

One of my favourite examples is a game-save synchronizer. If I play offline on two devices, it keeps both versions and lets me choose which one to continue. The newest timestamp alone can’t tell me which playthrough I care about.

</details>

<details>
<summary><b>🔌 Embedded systems, hybrid AI and a memory of everything</b></summary>

- 📟 **Embedded and ARM Linux.** I’m building a modular ESP32 firmware that will be the base for all my connected actuators. *System* modules handle communication, storage and the web interface. *User* modules plug in the actual hardware: relays, fans, sensors. Next in line, still at the design stage: the brain and the connections for a fully interactive setup around a gaming console. I also maintain [Ubuntu images for the ROCK 5B+](https://github.com/vant0m/ubuntu-rockchip-rock-5-b-plus) and [Debian images for the NanoPi Zero2](https://github.com/vant0m/nanopi-zero2-debian), two ARM single-board computers, working from the bootloader up to a running headless system. The NanoPi runs a mainline kernel I build and package myself, brought up without a serial console.
- 🧠 **Hybrid AI.** Local first, frontier models when needed. I’m building a mixed inference fleet: an orchestrator node, Apple Silicon workers running MLX, NVIDIA GPUs serving models through llama.cpp, and an AMD Ryzen AI Max node. When local models hit their limits, requests fall back to frontier models. A Java gateway brings every provider (Claude, Codex, Gemini and my local models) behind a single OpenAI-compatible endpoint and tracks quotas: a lightweight harness for everything that calls a model.
- 🗃️ **A memory of everything.** Whatever my systems create gets indexed: lasting content such as files and documents, but also requests and events, including the constant stream of home automation data. The goal is an encrypted, searchable memory of everything that happens in my infrastructure, built to handle data sets far larger than the RAM of the machine searching them. It will also feed my upcoming detection and response stack.

</details>

<details>
<summary><b>🛠️ Tech stack & tooling</b></summary>

- 🪟 **Operating systems:** Windows, macOS, Linux (Debian, Ubuntu)
- 💻 **Languages:** Java 21, TypeScript, JavaScript (Node), Python, Bash, C / C++ (embedded), SQL, HCL, PowerShell
- ☕ **Java:** Maven multi-module, Javalin / Jetty, Quartz, Micrometer, JDBI, Apache Tika, Bouncy Castle, virtual threads, plugin runtime (one classloader per plugin), Spring Boot
- 🧱 **Frontend:** React 19, Vite, React Router, Tailwind CSS, Express; SvelteKit (contributions)
- 🗄️ **Data & messaging:** PostgreSQL + pgvector, MariaDB / MySQL, SQLite (FTS5), RabbitMQ (MQTT and AMQP, vhosts, ACLs), MinIO / S3, REST / OpenAPI, WebSocket, SSE
- 🏡 **Home automation & IoT:** Home Assistant, Zigbee, Thread, Z-Wave, Shelly, ESP32, Linky TIC (French smart-meter data), NUT / UPS, wrappers for vendor cloud APIs
- 📟 **Embedded & ARM:** ESP32 (PlatformIO / Arduino, FreeRTOS, OTA, LVGL, BLE), ARMv6 to ARMv8 / AArch64, Rockchip RK3528 / RK3588, U-Boot, mainline Linux kernel builds and patches (Debian packages, device tree, drivers), Ubuntu and Debian (mmdebstrap) ARM image builds, qemu-aarch64
- 🖥️ **Infra & virtualization:** Proxmox, Terraform (bpg/proxmox), Podman rootless + systemd Quadlet (migrating from Docker), Buildah, Compose, cloud-init, Ansible, headless macOS provisioning
- 🌐 **Network & edge:** Traefik, Caddy, nginx, nftables, AdGuard Home, WireGuard, VLAN segmentation, Cloudflare (Workers, D1, Access), VPS
- 💾 **Storage & backup:** ZFS, btrfs / Snapper, MinIO, Samba, NFS, rclone, encrypted backups with GFS retention
- 🚚 **CI/CD & supply chain:** self-hosted GitLab CI (multi-project pipelines, package registry, Quadlet deploys), GitHub Actions (native arm64 runners), semantic-release, SBOM (CycloneDX), OWASP Dependency-Check, gitleaks, Trivy
- 🛡️ **Security:** HashiCorp Vault PKI, OpenBao Transit (envelope encryption), Argon2id, AES-GCM / SIV, Ed25519 signatures, HMAC-signed commands, Linux hardening (SSH, nftables, fail2ban, AppArmor), LUKS + Clevis / Tang network-bound unlock (first servers)
- 🧪 **Testing & quality:** JUnit 5, Testcontainers, Mockito, AssertJ, Playwright, Vitest, Unity (C, embedded), JaCoCo gates, SpotBugs, Checkstyle, differential and mutation testing
- 📊 **Observability:** Micrometer → Prometheus, Grafana, node_exporter, journald, health checks
- 🧠 **AI:** Anthropic API, OpenAI-compatible APIs (OpenRouter, llama.cpp), Claude Code / Codex / Gemini CLIs, MCP server, tool-using agent loop, embeddings + pgvector, MLX on Apple Silicon, multi-agent workflows (git worktrees)
- 📋 **Product & planning:** user stories, use cases, ADRs, Kanban (my own Jira-like tool), Jira
- 📦 **Services I run, update and back up:** Immich, Paperless-ngx, Miniflux, CalDAV / CardDAV
</details>

<details>
<summary><b>🧰 How I like to work</b></summary>

- 🧰 **Self-hosted first.** If I depend on it, I want to be able to run it, back it up and fix it myself.
- 🧪 **Try, break, learn.** I test things until they fail. A failure I understand teaches me more than a success I don’t.
- 🖨️ **From virtual to physical.** Code doesn’t stop at the screen: physical buttons and actuators trigger services, procedures or alerts, and when the part I need doesn’t exist, I 3D-print it.
- 🔁 **Recovery is a feature.** A backup only counts once I’ve restored from it.
- 🧑‍✈️ **Humans decide, agents execute.** Automation does the heavy lifting. Decisions that matter stay with a person.

</details>

<details>
<summary><b>🎹 Beyond the terminal</b></summary>

| | |
|---|---|
| 🎹 **Music** | I play the piano and compose |
| 📖 **Reading** | Working my way through Steven Erikson’s *Malazan Book of the Fallen* |
| 🚴 **Cycling** | Bike trips, preferably without too many hills |
| 🎮 **Gaming** | 🧙 *Baldur’s Gate 3* as a Necromancy Wizard • 💀 *Diablo IV* as a Necromancer or Sorcerer • and plenty of others, whenever I find the time (spoiler: I don’t 😄) |

</details>

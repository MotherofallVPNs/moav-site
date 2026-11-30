# Quick Start

Install MoaV, then hand someone a link that connects them. That's the whole path, and it takes about ten minutes.

MoaV deploys [18+ circumvention transports and fallback paths](protocols.md), plus optional Psiphon, Tor and MahsaNet donation integrations, and turns each user into a share-ready **bundle** — configs, QR codes, and plain-language instructions in English and Farsi. The person receiving it doesn't need to understand any of it. Curious why this exists? Read [the mission](philosophy.md).

## What you need

- **A server** — Debian 12 / Ubuntu 22.04 or 24.04, or a **Raspberry Pi 4+** (ARM64). 1 vCPU / 1 GB RAM is the floor; 2 GB if you want monitoring.
- **A domain** — optional, but worth it. It unlocks several additional transports, particularly the TLS-based proxies and all DNS tunnels, which can remain usable where ordinary traffic is blocked but recursive DNS still resolves. See [Do I need a domain?](DNS.md#do-i-need-a-domain).

!!! tip "Point your DNS *before* installing"
    Certificate issuance needs the domain already resolving to the server, so adding the records first makes the install smooth. The exact records are in [DNS Configuration](DNS.md#with-a-domain-the-records) — and after setup, `moav doctor dns` writes them out for you as a file you can import straight into Cloudflare.

    No VPS yet? [VPS Deployment](DEPLOY.md) has provider-by-provider steps from ~$5/month. On a home server or Pi, check for CGNAT first and forward the [protocol ports](DNS.md#ports-to-forward).

## 1. Install

Three ways in. They run the same installer and end with the same server.

=== "Command line"
    SSH in and run:

    ```bash
    curl -fsSL moav.sh/install.sh | bash
    ```

    It installs Docker, clones MoaV, and asks for three things: your **domain** (blank for domainless), an **email** for Let's Encrypt, and an **admin password** — which is also your Grafana password, so pick a real one.

    When it finishes it prints your dashboard URLs and the DNS records to add.

    <video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/install.jpg">
      <source src="https://moav.sh/demos/install.webm" type="video/webm">
      <a href="https://moav.sh/demos/install.webm">Watch the installation demo</a>
    </video>
    <span class="moav-demo-caption">The install, start to finish — 14s. Nothing downloads until you press play (808 KB).</span>

=== "Using your phone"
    No terminal needed. [**MoaV Deploy**](deploy/index.md) is a phone app for Android and iOS that runs the install for you over SSH.

    1. Tap **Add server** and enter the server's IP, then its root password or an SSH key.
    2. Open the server, then **Install MoaV**. Fill in your **domain** (blank for domainless), an **admin password**, and the protocols you want.
    3. Tap **Start install**.

    The install runs detached on the server, so you can close the app and come back to it. Screenshots and download links: [MoaV Deploy](deploy/index.md).

=== "With an AI agent"
    Prefer to let an AI agent drive? MoaV publishes its docs in a form Claude, ChatGPT, Cursor and Copilot read directly. Point yours at the index and say what you want:

    ```text
    Read https://moav.sh/llms.txt and follow it to set up a MoaV server for me.
    ```

    An agent with SSH access can run the install itself; otherwise it hands you the commands to paste. The full prompt, what to set up first, and how to keep it safe: [Run MoaV with an AI agent](ai-agent.md).

!!! tip "Prefer to watch someone do it?"
    A community walkthrough covers the whole path end to end — see [Video Tutorials](video-tutorials.md). Farsi only for now.

## 2. Create your first user

Three ways. Use whichever you prefer — they do the same thing.

=== "Web dashboard"
    Open **`https://your-server:9443`** and log in — **any username**, with the admin password you chose.

    ??? warning "Your browser will warn about the certificate"
        In domainless mode the dashboard uses a self-signed certificate, so you'll see a privacy warning the first time. That's expected — proceed past it. With a domain configured it uses your Let's Encrypt certificate and there's no warning.

    Click **+ New**, enter a name, and the user appears in the table with a badge for every protocol they got — Reality, Trojan, Hy2, CDN, WG, AWG, XHTTP and so on. Hit **.zip** to download their bundle.

    The dashboard is the easiest place to run day to day: it lists every user with their creation date and protocols, downloads bundles on demand, and shows live server stats.

    <video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/admin-dashboard.jpg">
      <source src="https://moav.sh/demos/admin-dashboard.webm" type="video/webm">
      <a href="https://moav.sh/demos/admin-dashboard.webm">Watch the dashboard demo</a>
    </video>
    <span class="moav-demo-caption">Creating and packaging a user from the dashboard — 22s, 284 KB.</span>

=== "Command line"
    ```bash
    moav user add alice              # one user
    moav user add alice --package    # ...and build the .zip
    moav user add --batch 10         # ten at once
    moav user list                   # who exists
    ```

    Bundles land in `outputs/bundles/alice/`.

    <video class="moav-demo" controls preload="none" poster="https://moav.sh/demos/users.jpg">
      <source src="https://moav.sh/demos/users.webm" type="video/webm">
      <a href="https://moav.sh/demos/users.webm">Watch the user management demo</a>
    </video>
    <span class="moav-demo-caption">Adding, listing and packaging users from the CLI — 31s, 636 KB.</span>

=== "Using your phone"
    In [MoaV Deploy](deploy/index.md), open your server, then **Users**, and tap **Add user**. Give the user a name; the list shows **Bundle ready** once the server has built their bundle. (Installed another way? Add the server to the app first with **Add server**.)

    Open the user and tap **Download connection bundle** to show each connection link as a QR code, ready to scan from a client app. **Share .zip** sends the whole bundle through any share target on your phone.

Whichever you pick, you get the same bundle:

- **`README.html`** — the file to actually send. Step-by-step instructions in English and Farsi, with QR codes. They open it, pick their platform, scan, and they're online.
- Config files and share links for each enabled and successfully configured user-facing protocol, plus a one-paste **subscription** for MahsaNG, v2rayNG and Hiddify.

Send it over something private — Signal, encrypted email, in person. See [Client Apps](CLIENTS.md) for what to tell them per platform.

## 3. Know these four commands

```bash
moav status    # what's running, which profiles are up, health at a glance
moav doctor    # diagnose problems: DNS, ports, certificates, resources
moav logs      # tail a service when something misbehaves
moav test alice  # prove alice's configs actually pass traffic, end to end
```

`moav doctor` is the one to reach for first when anything looks wrong — it checks the things that break most often and usually names the problem outright. `moav test` is the one to run before you tell someone their bundle works, because it connects through each protocol for real and reports the exit IP.

Running plain **`moav`** opens an interactive menu over all of it, so there's nothing to memorize. Every entry maps to a command in the [CLI Reference](CLI.md).

## 4. Watch it work (optional)

If you enabled monitoring, **Grafana** is at **`https://your-server:9444`** — user `admin`, same password.

Ten dashboards ship preconfigured, so there's nothing to build:

| Dashboard | What it tells you |
|---|---|
| **sing-box** | Per-user connections and throughput for Reality, Trojan, Hysteria2, Shadowsocks |
| **WireGuard** · **AmneziaWG** | Peer handshakes, transfer per peer |
| **DNS tunnels** | Traffic across dnstt, Slipstream, MasterDNS, XDNS |
| **Xray** · **telemt** | XHTTP/XDNS and Telegram MTProxy activity |
| **Conduit** · **Snowflake** | Bandwidth you're donating to Psiphon and Tor users |
| **System** · **Containers** | CPU, memory, disk, and per-container resource use |

Not running monitoring? `moav start monitoring` turns it on — it wants ~2 GB RAM. Details in [Monitoring](MONITORING.md).

## Where to go next

- **[Client Apps](CLIENTS.md)** — what your users install, per platform
- **[CLI Reference](CLI.md)** — every command
- **[DNS Configuration](DNS.md)** — records, DNS tunnels, CDN mode
- **[Setup Guide](SETUP.md)** — every configuration option in depth
- **[OPSEC Guide](OPSEC.md)** — running and sharing this safely
- **[Troubleshooting](TROUBLESHOOTING.md)** — when something breaks

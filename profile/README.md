<p align="center">
  <img src="https://github.com/user-attachments/assets/37be4bfc-60e5-496f-bd02-abe0adf3979c" width="300">
</p>

# somtum.fun

somtum.fun is an [osu!](https://osu.ppy.sh) private server from Thailand. Since October 2026 it runs on **[TomYum-OSS](https://docs.somtum.fun)**, our own osu! server written in C#. It serves osu!(stable), osu!lazer (through our **TumThai** client) and the old 2008-2015 clients, all on **one shared leaderboard**. The main website is a fork of ppy's own osu-web, alongside a classic 2008-2015 website at **old.somtum.fun**. Everything runs in Podman containers on an Oracle Cloud ARM machine behind Cloudflare, with an Azure edge VM handling IRC and legacy TCP bancho over WireGuard.

**Website:** [osu.somtum.fun](https://osu.somtum.fun) · **Classic site:** [old.somtum.fun](https://old.somtum.fun) · **Docs:** [docs.somtum.fun](https://docs.somtum.fun)

## Service Architecture

```mermaid
flowchart TB
    subgraph Clients["Players"]
        stable(["osu!(stable)<br/>Somtum Launcher / Somtum Client"])
        legacy(["Old clients 2008-2015"])
        lazer(["TumThai & TumThai!Next (lazer)<br/>Windows · Linux · macOS · Android"])
        web(["Web Browser"])
        irc(["IRC clients & bots"])
        dclient(["Discord"])
    end

    subgraph CF["Cloudflare (DNS · CDN · DDoS · SSL)"]
        cf{{"Proxy & Cache"}}
    end

    subgraph Edge["Microsoft Azure — East Asia Edge VM"]
        edgegw{{"TomYum.Gateway & Caddy<br/>IRC :6667 · pre-2014 HTTP/TCP bancho"}}
    end

    subgraph OCI["Oracle Cloud — ARM VM, Podman"]
        hostcaddy{{"Host Caddy<br/>TLS (Cloudflare Origin cert)"}}
        caddy{{"Stack Caddy<br/>routing"}}

        subgraph Game["Game"]
            tomyum["TomYum<br/>(C# / .NET 10)<br/>bancho · /web · IRC · Discord bot"]
            spectator["tomyum-spectator<br/>(lazer multiplayer & spectating)"]
        end

        subgraph Website["Website"]
            osuweb["osu-web fork<br/>(PHP/Laravel + Octane)"]
            oldweb["old-web<br/>(Go · classic 2008-2015 site)"]
            jobs["job · scheduler<br/>notification-server"]
        end

        subgraph Processing["Score processing"]
            scoreproc["score-processor<br/>(ppy's, pp & stats)"]
            indexer["score-indexer<br/>(ppy's)"]
            ppside["pp-sidecar (Rust) ·<br/>difficulty-lookup-cache"]
            plara["tomyum-plara<br/>(custom ruleset pp)"]
            circleguard["circleguard<br/>(replay checks)"]
        end

        subgraph Others["Other services"]
            bmcache["tomyum-beatmap-cache<br/>(C# · 20 GB .osz mirror cache)"]
            payments["payments-service<br/>(Python/FastAPI)"]
            qat["BN Management (qat)<br/>(Node.js)"]
        end

        subgraph Data["Data Stores"]
            mysql[("MySQL 8.4")]
            redis[("Redis 7.4")]
            es[("Elasticsearch 7.17")]
            mongo[("MongoDB 7<br/>(qat)")]
            files[("Files<br/>avatars · replays · beatmaps")]
            dl[("Downloads<br/>dl.somtum.fun")]
        end

        backup["Nightly dump<br/>(04:30 UTC)"]
    end

    subgraph Offsite["Off-site backup — separate server in Thailand"]
        offsite[("restic snapshots<br/>every 15 min, 7 days")]
    end

    subgraph ExternalAPIs["External APIs"]
        osuapi["osu! API"]
        mirror["osu.direct / catboy.best mirrors"]
        discordapi["Discord"]
        truemoney["TrueMoney / PromptPay"]
        stripe["Stripe"]
    end

    stable & legacy -->|"c.somtum.fun"| cf
    lazer -->|"osu. / spectator.somtum.fun"| cf
    web -->|"osu. / old. / beatmaps."| cf
    cf --> hostcaddy --> caddy
    legacy -.->|"server.somtum.fun (HTTP & TCP bancho)"| edgegw
    irc -->|"irc.somtum.fun:6667"| edgegw
    edgegw -.->|"WireGuard"| caddy
    dclient <--> tomyum

    caddy --> tomyum & osuweb & spectator
    hostcaddy --> oldweb & bmcache & payments & qat & dl

    osuweb --> mysql & redis & es
    oldweb --> mysql & redis & osuweb
    jobs --> mysql & redis
    tomyum --> mysql & redis & files
    spectator --> mysql & redis
    scoreproc --> mysql
    indexer --> es
    tomyum --> ppside & circleguard
    osuweb --> plara
    qat --> mongo
    qat -->|"OAuth & groups"| osuweb
    payments -->|"supporter tags"| mysql

    tomyum --> osuapi & mirror & discordapi
    bmcache --> mirror
    payments --> truemoney & stripe

    mysql & files & mongo --> backup
    mysql -.->|"binlog, every minute"| offsite
    files & dl -.->|"every minute"| offsite
    backup -.->|"nightly"| offsite

    classDef client fill:#e1f5fe,stroke:#01579b,color:#01579b
    classDef proxy fill:#fff3e0,stroke:#e65100,color:#e65100
    classDef game fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef internal fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    classDef data fill:#fce4ec,stroke:#c2185b,color:#880e4f
    classDef external fill:#eceff1,stroke:#546e7a,color:#37474f
    classDef backup fill:#fff8e1,stroke:#f9a825,color:#f57f17

    class stable,legacy,lazer,web,irc,dclient client
    class cf,edgegw,hostcaddy,caddy proxy
    class tomyum,spectator,osuweb,oldweb,jobs,bmcache,payments,qat game
    class scoreproc,indexer,ppside,plara,circleguard internal
    class mysql,redis,es,mongo,files,dl data
    class osuapi,mirror,discordapi,truemoney,stripe external
    class backup,offsite backup
```

## Services

| Service | Language | Purpose |
|---|---|---|
| **TomYum** | C# / .NET 10 | The game server: bancho for stable and the old clients (HTTP and TCP), `/web` endpoints, lazer APIs, IRC, beatmap uploads, anti-cheat checks, the Discord bot (as a plugin) |
| **osu-web (fork)** | PHP / Laravel + TypeScript | The main website: profiles, rankings, beatmaps, forums, wiki, news, store, staff panel; osu!'s API v2 for TumThai |
| **old-web** | Go | Classic 2008-2015 osu! website at `old.somtum.fun` (supports plain HTTP for retro browsers and legacy device verification) |
| **tomyum-spectator** | C# | lazer multiplayer, spectating and metadata (SignalR), including live stable-to-lazer spectating |
| **tomyum-beatmap-cache** | C# / .NET 10 | Disk-backed `.osz` beatmap mirror cache (20 GB LRU) at `beatmaps.somtum.fun` |
| **score-processor / score-indexer** | C# (ppy's) | pp and stats for every score; search index of scores |
| **pp-sidecar / difficulty-lookup-cache** | Rust / C# | Relax/Autopilot pp calculation and beatmap difficulty lookup cache |
| **tomyum-plara** | C# / .NET 10 | Star rating and pp calculation for custom osu!lazer rulesets (`sentakki`, `tau`, `rush!`, `hishigata`, …) |
| **circleguard** | Python | Replay checks after a score is submitted |
| **TomYum.Gateway** | C# / .NET 10 | Edge relay on Azure for IRC (`6667`) and pre-2014 TCP bancho (`13380-13384`), tunneled over WireGuard |
| **payments-service** | Python / FastAPI | The store: TrueMoney, PromptPay and Stripe |
| **BN Management (qat)** | Node.js + MongoDB | BN applications and evaluations at `bn.somtum.fun` |
| **Plugins** | C# | `tomyum.discord` (Discord bot), `tomyum.stable-spectate` (live stable-to-lazer spectating), `tomyum.dan` (osu!dan), `tomyum.votes` (osu-server-list votes), `tomyum.bpy-api` (bancho.py v1 API), `tomyum.droid`, `tomyum.circleguard`, metrics |

### Clients

| Client | What it is |
|---|---|
| **TumThai & TumThai!Next** | Our osu!lazer clients (Windows, Linux, macOS, Android) with the `osu!(stable)` theme and custom ruleset support |
| **Somtum Launcher** | Installs, updates and launches TumThai, Somtum Client and legacy builds (Rust, Windows and Linux) |
| **Somtum Client** | Our patched osu!(stable) client with Relax/Autopilot support, osu!direct and in-game auto-updates |
| **Legacy clients** | 73 osu! builds from 2008 to 2015, rebuilt to run on somtum.fun |

## Communication Patterns

- **Shared database**: TomYum, osu-web, old-web (read-only DB user + osu-web API), ppy's processors and payments-service all share the same MySQL (osu-web's schema), so stable and lazer scores sit in the same tables and the same leaderboards.
- **Redis**: sessions, cache (isolated DBs) and queues shared by TomYum, osu-web, old-web and tomyum-spectator.
- **Elasticsearch**: score, beatmap, user and wiki search for the website.
- **HTTP**: osu-web ↔ TomYum (admin API, registration checks), osu-web → tomyum-plara (custom ruleset pp), qat ↔ osu-web (OAuth and groups), tomyum-beatmap-cache → upstream mirrors.
- **WireGuard**: Azure edge (`TomYum.Gateway` + Caddy) ↔ Oracle Cloud VM for isolated raw TCP traffic (`irc.` and `server.`).

### Score Submission Flow

1. **osu!(stable) and the old clients** send their score to TomYum (`c.somtum.fun` / `osu.somtum.fun/web`). **TumThai** gets a score token from the website's API v2 and submits there.
2. The anti-cheat must vouch for the client: TumThai is checked against our list of allowed builds, stable and the old clients need our anti-cheat running. Without that, players can still play, but scores don't submit.
3. The score is written to MySQL, and ppy's score-processor (or `tomyum-plara` for custom rulesets) works out its pp and the player's stats.
4. The score-indexer puts it in Elasticsearch for the website's leaderboards and search.
5. circleguard checks the replay, and anything suspicious goes to staff on Discord.
6. The Discord bot posts new scores, and medals are awarded (including our custom medals).

### Beatmap Upload Flow

Players can host their own beatmaps, uploaded **in-game** from both stable (`osu-osz2-bmsubmit`) and lazer (beatmap submission):

1. TomYum checks the player's session and reads the `.osz`.
2. Maps that already exist on osu! are refused.
3. The set gets its own somtum.fun ID and is saved as **pending**.
4. The upload is posted on Discord; BNs and the NAT take it from there (`bn.somtum.fun`).

## Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | C#, PHP, TypeScript, Go, Rust, Python, JavaScript |
| **Frameworks** | ASP.NET Core (.NET 10), Laravel + Octane, FastAPI, SignalR |
| **Databases** | MySQL 8.4, Redis 7.4, Elasticsearch 7.17, MongoDB 7 |
| **Game client** | TumThai (fork of osu!lazer), Somtum Client (osu!stable), Somtum Launcher |
| **Anti-cheat** | pkms (client side), circleguard (replays), build allow-list |
| **Containers** | Podman + Compose |
| **Reverse Proxy & Tunneling** | Caddy, WireGuard |
| **External APIs** | osu! API, osu.direct, catboy.best, Discord, TrueMoney, PromptPay, Stripe |

## Infrastructure

| Provider | Purpose |
|---|---|
| **Oracle Cloud** | ARM VM: hosts the main game, web, database and caching stack |
| **Microsoft Azure** | East Asia edge VM: `TomYum.Gateway` + Caddy over WireGuard for IRC and pre-2014 bancho |
| **Cloudflare** | DNS, CDN, DDoS protection, rate limiting, SSL (Origin certificate) |
| **Caddy** | TLS on the host, routing inside the stack and on the edge |
| **Podman** | Container runtime |
| **Off-site server (Thailand)** | Backups, pulled read-only from the Oracle VM |

### Backups

Backups live on a **separate server in Thailand**, away from the Oracle VM, and are kept as close to real time as we can:

| What | How often |
|---|---|
| **MySQL changes** (binlog) | Copied every minute, so the database can be restored to any minute |
| **Files** (replays, avatars, beatmaps, uploads, downloads) | Mirrored every minute; anything deleted or overwritten is kept for 7 days |
| **Full database dump** (MySQL + MongoDB), config, host files | Every night at 04:30 UTC, checked to be complete |
| **Snapshots** of all of the above | Every 15 minutes, encrypted ([restic](https://restic.net)), kept **7 days** |

- **Pull, not push:** the backup server pulls from the game server with a read-only key. The game server has no way to reach the backup server, so someone who broke into it still couldn't delete or change the backups.
- **Checked every night:** the dumps are verified, the snapshot repository is checked (and a sample of it read back weekly), and failures are posted to staff on Discord.
- The search index and beatmap cache aren't backed up: the search index is rebuilt from the database and the beatmap cache refills from upstream mirrors.

### Domain Routing

| Domain | Service | Notes |
|---|---|---|
| `osu.somtum.fun` | Website + TomYum | Main website and API v2; `/web/*` goes to TomYum |
| `old.somtum.fun` | old-web | Classic 2008-2015 website (HTTPS and plain HTTP) |
| `beatmaps.somtum.fun` | tomyum-beatmap-cache | Disk-backed `.osz` beatmap mirror cache (`/d/*`) |
| `c` / `c1`–`c6` / `ce` / `cho` `.somtum.fun` | TomYum | osu!(stable) bancho |
| `spectator.somtum.fun` | tomyum-spectator | lazer multiplayer, spectating, metadata |
| `a` / `b` / `s` / `assets` `.somtum.fun` | TomYum / website | Avatars, beatmap previews, static files |
| `api.somtum.fun` | TomYum | bancho.py-style API |
| `payment.somtum.fun` | payments-service | Store payments |
| `bn.somtum.fun` | qat | BN Management |
| `dl.somtum.fun` | Static files | TumThai, Somtum Client, Somtum Launcher, legacy clients and companion tools |
| `docs.somtum.fun` | Static site | TomYum-OSS docs |
| `status.somtum.fun` | Gatus + Prometheus | Server status (monitored from a separate machine) |
| `somtum.fun` / `www` | Redirect | Old links go to `osu.somtum.fun` |
| `irc.somtum.fun:6667` | Azure Edge → TomYum | IRC (DNS only, relayed over WireGuard) |
| `server.somtum.fun` | Azure Edge → TomYum | Pre-2014 HTTP/HTTPS & TCP bancho `13380-13384` (DNS only, relayed over WireGuard) |

All web subdomains sit behind the Cloudflare proxy. IRC and pre-2014 bancho terminate on the isolated Azure edge VM and tunnel back over WireGuard.

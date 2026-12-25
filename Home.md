# Shaiya GX Wiki

## [Download Shaiya GX — Client + Server + Data](https://drive.google.com/file/d/1YFlxl4Ccu8MNewgttxAcsGpqCBbS2Q3G/view?usp=sharing)

**The complete gx-v0.1.43 portable for Windows and Linux includes the clients, GX Server, GX Studio,
game data, fonts and the development database.** Extract the package, start
the server with `Server/Start GX Server` (`.bat` on Windows or `.sh` on Linux), enter `start server`, then open the client for your system in `Client/`.
[Setup, requirements and updates](Client-Portable).
Current binary release: [GitHub Releases](https://github.com/Spelunkern/Shaiya-GX/releases/latest).

The reference for current GX gameplay features, item data, administration and
operation. GX is a Go client with an integrated authoritative world/login
server, using original EP5 interface resources and protocol foundations.

These pages follow the current development branch. See the [binary update instructions](Client-Portable#updating-existing-client-data) to update and preserve your runtime database.

## Gameplay and items

- [Original client typography](Native-Typography) covers the native fonts, rendering paths and GX metrics.
- [Chat controls and item links](Chat-Controls), [User Options](User-Options) and [Revolver](Revolver).
- [Auction House](Auction-House): listings, bids, buyout, favorites,
  item-family searches, escrow and claims.
- [Teleport Runes](Teleport-Runes): faction destinations, channeling, guild
  house eligibility and SQLite configuration.
- [Group loot](Group-Loot) explains how party and raid items are shared.
- [Monster sizes](Monster-Sizes) covers the original scale codes, target widths and examples.
- [Combat stats and damage](Combat-Stats) covers the live damage, critical,
  accuracy, evasion and higher-level monster rules.
- [Combat, world and interface changes in v0.1.17](https://github.com/Spelunkern/Shaiya-GX/releases).
- [gx-v0.1.24 patch notes](https://github.com/Spelunkern/Shaiya-GX/releases) and [upgrade guide](https://github.com/Spelunkern/Shaiya-GX/releases).


- [Map rules, weather and progression](Map-Rules): map access and respawn,
  synchronized storms, permanent map curses and the shared level cap.

- [Cape physics](Cape-Physics): the original EP5.4 cloth solver, steps per
  frame with the water option, verification and level of detail.

- [Mounts](Mounts): single/two-seat riding, native effects/audio, jumping,
  invitations, server boarding range and shared racial bones.ini.


- [Goddess blessing](Goddess-Blessing): faction counters, original tier effects,
  PvP/altar contributions, database restoration, footer UI and tooltips.

- [Obelisks and linked bosses](Obelisks): capture, guards, persistent ownership,
  goddess blessing, map icons, linked portals and boss phases.

- [Attack speed](Attack-Speed): native weapon indices, server swing intervals,
  Flash equipment, mastery/buffs and confirmed Stats/tooltips.

- [Movement speed](Movement-Speed): original on-foot tiers, authoritative Sonic,
  haste and consumables, speed limits and the original running trail.

- [Quests and map markers](Quests-and-Map): map-wide available missions,
  lightweight NPC metadata and event-driven eligibility caching.

- [Stealth and GM protection](Stealth-and-GM-Protection): authoritative
  concealment, monster disengagement, original ghost rendering and immunity.

- [Elements](Elements): complete EP5 matrix, item/lapis affinity, PvE/PvP,
  monster and spell rules, buff lifecycle, detection and native evidence.

- [Blacksmith](Blacksmith): native buttons, continuous attempts, exact gold
  table, linking formulas, hammer values, SQLite enchant rates and caps,
  selective extraction, failure protection and original system messages.
- [Item effects](Item-Effects): passive stats, triggered gem skills, recovery,
  healing, cooldown groups, utility items, elements, native field overloading and
  compatible-target tooltips.
- [Transfer Cube](Transfer-Cube): moving lapis, recreation and enchant.
- [Chaotic Square](Chaotic-Square): synthesis window, hammers, Fortune Money
  and the recipe file.
- [Recreation and world loot](Recreation-and-Loot): rune requirements, valid
  random rolls, attribute pools, Craftname encoding, creation versus pickup and
  persistence without free rerolls.
- [Item sets](Item-Sets): Synergy.ini bonuses and the set window.
- [Item Mall](Item-Mall): native Cash.SData, SQL ProductList, product bundles,
  255 stacks, catalog synchronization and migration tooling.
- [Weapon visual effects](Weapon-Effects): enchant glow tiers, native weapon
  families, particles and server-confirmed local/remote equipment updates.
- [Interface reference](Interface): implemented interaction, inventory,
  controls and recovered original presentation details.
- [Examples and troubleshooting](Troubleshooting): worked forge examples,
  rejected items, stale data, retired INI configuration and version differences.

## Administration and content

- [GX Studio](GX-Studio): standalone client and server catalog editor with backups,
  saved installation paths and exact field labels.

- [GM commands](GM-Commands): role source, complete command syntax, examples,
  limits, transactional inventory changes, temporary spawns and protocol details.
- [Item data and compiled rules](Item-Data): where each setting lives, what
  requires rebuilding, native target flags, safe content migrations and tests.
- [Server operations](Server-Operations): Terminal operation, LAN setup, seed versus
  mutable database, persistence, updates, backup and recovery.
- [Data formats](Data-Formats): loose resources, native tables, PNG/Ogg,
  external fonts and importing legally obtained original assets.

## Server architecture and complete package reference

The server reference is generated from the current Go source.

- [Server architecture and lifecycle](Server-Architecture): processes, ownership,
  concurrency, simulation timeline, transaction flow and failure semantics.
- [All server packages](Server-Packages): every command, runtime package, Lua AI,
  shared dependency and gameplay subsystem, with implementation contracts.
- [Infrastructure API](Server-Reference-Infrastructure),
  [SQLite API](Server-Reference-Storage) and [world API](Server-Reference-World):
  complete production file/symbol inventories, private helpers, dependencies and tests.
- [SQLite schema, transactions and recovery](Server-Storage): migration ledger,
  table ownership, atomic operation matrix, WAL, backups and failure injection.
- [Security, TLS, limits and observability](Server-Security): credentials,
  certificate/trust setup, configuration, queue bounds, diagnostics and metrics.
## Client and server file formats

- [Data formats](Data-Formats) covers the supported client assets, media,
  tables and import formats, with examples rendered in GX and GX Studio.
- [Server data formats](Format-Server) documents SVMAP placement, navigation
  and gameplay data, including a diagram generated from a real SVMAP.

## Game packets

- [Game packets](Game-Packets) organizes all GX opcodes by feature, with a
  description of each packet, its payload and the endpoint code that processes it.
- [Complete numeric index](Server-Opcodes) provides direct links by opcode and name.
- [Wire conventions and session phases](Server-Protocol) explains framing,
  primitive widths and the login-to-world transition.
- [Shared codec appendix](Server-Codecs) defines nested records and shared readers.

## Development and distribution

- [Architecture](Architecture): ownership boundaries, rendering, network
  state, root module and integrated server storage abstraction.
- [Protocol](Protocol): explicit packet encoding, authoritative decisions,
  inventory acknowledgment and disposable integration testing.
- [Building and testing](Building-and-Testing): Linux/Windows prerequisites,
  native builds, test commands and portable server packaging.
- [Client portable distribution](Client-Portable): package structure,
  external assets and fonts, launch behavior and validation.

The client requests actions and presents confirmed state. The world validates
live inventory, computes chance and cost, consumes resources and persists the
result. A tooltip, quoted probability or gray material preview cannot grant an
item or authorize a mutation.

## Documentation maintenance

Editable Markdown sources live under `docs/wiki/` in the development checkout.
The GitHub Wiki is a separate Git repository, `Shaiya-GX.wiki.git`; changing a
local Markdown file alone does not publish it. [`tools/generate_server_reference.py`](https://github.com/Spelunkern/Shaiya-GX/blob/c09edbcca1898f3d5865b7feaf56eeca0e16bee4/tools/generate_server_reference.py) regenerates the server API/opcode/codec
inventories. Update [`tools/packet_behavior.tsv`](https://github.com/Spelunkern/Shaiya-GX/blob/c09edbcca1898f3d5865b7feaf56eeca0e16bee4/tools/packet_behavior.tsv) when an opcode is added, removed
or changes meaning. The generator checks that every opcode has an explanation.
Use `--check` to detect stale generated pages. [`tools/publish_wiki.py`](https://github.com/Spelunkern/Shaiya-GX/blob/c09edbcca1898f3d5865b7feaf56eeca0e16bee4/tools/publish_wiki.py) validates
page links and exports native Wiki page filenames before an explicit push.
Keep rules and examples aligned with executable handlers, not only legacy item
descriptions. Do not publish private runtime files, credentials or original
proprietary assets as documentation attachments.

# Stone Soup MMO

A 2D MMO RPG platform where players can edit all game assets in-browser. The engine is the platform; assets are community content; game servers are compositions.

## Repository Structure

Three core repositories, plus federation repos:

1. **Engine repo** (`stone-soup-engine/`) — The software: C# game server, web game client, asset editor app. The platform that everything runs on.
2. **Asset repo** (`stone-soup-assets/`) — Community asset library AND identity registry. User-namespaced. Each player's namespace contains their `account.json` (identity/auth) alongside their assets (sprites, tilemaps, scripts, etc.). Permissionless — anyone can PR to create their namespace. Content moderation is handled at the hosting level (GitHub TOS, etc.), not by our code.
3. **Game server repo** (e.g. `toms-space-server/`) — One server's configuration and asset selections. Cherry-picks assets from the asset repo via a manifest + lockfile. Can also contain server-specific custom assets and reference data overrides.
4. **Federation repos** (e.g. `hyboria/`, `starleague/`) — Portable player state for a group of servers that trust each other. Each federation is its own repo containing member server keys, shared rules, and signed player character state. See Federations section below.

### Asset Repo Structure

Each player gets a `{display-name}-{key-prefix}` namespace folder. The key-prefix is the first 6 hex characters of the author's public key fingerprint — ensures uniqueness (1-in-16M collision probability) while staying human-readable. Identity and assets live together: your account IS your namespace.

```
stone-soup-assets/
  larry-a3f8b2/
    OWNERS                  ← public key(s) authorized for this namespace
    account.json            ← identity, auth credentials, profile
    goblin/
      asset.json            ← name, version, tags, dependencies, forked_from
      sprite.png
      template.json
      behavior.lua
    goblin-chief/
      asset.json
      template.json         ← depends on larry-a3f8b2/goblin
    forest-tileset/
      asset.json
      tilemap.json
  larry-91c4d7/             ← different Larry, different key
    OWNERS
    account.json
    goblin/                  ← his own take on a goblin
      asset.json
      sprite.png
  mary-0bf221/
    OWNERS
    account.json
    goblin/                  ← forked from larry-a3f8b2/goblin, added a hat
      asset.json             ← forked_from: "larry-a3f8b2/goblin@2.0.0"
      sprite.png
  community-000000/          ← open namespace, no ownership
    shared-ui/
      health-bar/
```

#### Account Identity

```json
// larry-a3f8b2/account.json
{
  "display_name": "Larry",
  "created": "2026-03-01",
  "auth": {
    "public_key": "ssh-ed25519 AAAA...",  // for keypair auth (optional)
    "password_hash": "argon2id:..."       // for password auth (optional)
  },
  "profile": {
    "home_server": "toms-space-server"    // informational
  }
}
```

**Players choose what auth to include:**
- Public key only — most secure, requires managing a private key
- Password hash only — simplest, works everywhere, but brute-forceable if the repo is public
- Both — password for convenience, public key for high-trust operations (signing assets, governance votes)

**Servers choose what auth methods they accept.** Tom can require public keys for Wizards but allow password-only for regular players.

Organization within a namespace is up to the author. Categories (fantasy, space, creature, tileset) are tags in `asset.json` metadata, not enforced by directory structure.

#### Asset Metadata

```json
{
  "name": "goblin",
  "version": "2.1.0",
  "tags": ["fantasy", "creature", "enemy"],
  "forked_from": null,
  "depends": ["larry-a3f8b2/goblin-sword@^1.0.0"]
}
```

### Identity and Ownership (OWNERS files)

Each author namespace has an OWNERS file controlling who can modify its assets. Three levels of identity, forming a natural gradient from casual to committed:

| Level | Mechanism | Scope | Use case |
|-------|-----------|-------|----------|
| **Open** | No OWNERS file, or `open: true` | Anyone | Community/collaborative asset packs |
| **Server-scoped** | `Larry27@toms-server` in OWNERS | One server | Regular player contributing to one server |
| **Cryptographic** | Public key in OWNERS, signed commits | Cross-server, portable | Established creator whose assets appear on many servers |

```yaml
# larry-a3f8b2/OWNERS
keys:
  - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...    # Larry's primary key
  - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...    # Larry's backup key
players:
  - LarryHelper@toms-server                  # soft-trust collaborator
```

**Verification flow:** When Larry27 joins Tom's dev server and wants to edit in `larry-a3f8b2/`, Tom's server challenges Larry27 to sign with the private key matching a key in OWNERS. Once verified, Larry27 gets write access for that session.

**Enforcement spectrum** (soft to start, hardenable later):
- Dev servers check OWNERS before allowing edits (soft, server-enforced)
- PRs to the asset repo trigger CI checks: commits touching `larry-a3f8b2/` must be signed by a key in its OWNERS (automatable)
- `stone-soup assets verify` checks signatures in the lockfile (content verification)
- Production servers can require all loaded assets come from signed, locked sources (hard enforcement)

**Key rotation:** OWNERS supports multiple keys. If Larry loses a key, recovery requires a signed PR with admin approvals to update OWNERS — or Larry creates a new namespace under a new key.

### Game Server Repo Structure

```
toms-space-server/
  server.json              ← server name, engine version, world gen params, conflict policy
  asset-manifest.json      ← base manifest (admin-controlled, maps game names to assets)
  asset-lock.json          ← pinned commits + integrity hashes (auto-generated, checked in)
  custom-assets/           ← server-specific content (same structure as asset repo)
  reference-data/          ← game rules (can override/extend asset defaults)
  scripts/                 ← server-specific gameplay logic
  governance/
    lib/                   ← shared governance Lua libraries (importable by domains)
      simple-majority.lua
      supermajority.lua
      seconding.lua
      committee.lua
    root/
      OWNERS               ← server-level governance group
      governance.lua        ← rules for creating domains, server-wide proposals
    domains/
      onboarding/
        governance.lua     ← promotion requirements (tutorial, achievements, votes)
      trees/
        OWNERS             ← Wizard group keys for this domain
        governance.lua     ← voting rules (imports from lib/)
        assets.json        ← this domain's asset selections
      weapons/
        OWNERS
        governance.lua
        assets.json
```

### Asset Manifest and Lockfile

The manifest maps **Tom's game names** to **author-namespaced assets**. Within Tom's server, everything is addressed by Tom's chosen name — game code, scripts, and templates never reference author namespaces directly.

```json
// toms-space-server/asset-manifest.json
{
  "source": "https://github.com/stone-soup/assets",
  "assets": {
    "goblin":        { "ref": "larry-a3f8b2/goblin",       "version": "^2.0.0" },
    "goblin-chief":  { "ref": "larry-a3f8b2/goblin-chief", "version": "^1.0.0" },
    "dragon":        { "ref": "greg-7de019/dragon",         "version": "~3.1.0" },
    "laser-rifle":   { "ref": "greg-7de019/space-laser",    "version": "1.0.0"  }
  }
}
```

Swapping an asset is a one-line change. To switch from Larry's goblin to Mary's:
```json
    "goblin":        { "ref": "mary-0bf221/goblin",        "version": "^1.0.0" },
```

Everything in Tom's server referencing "goblin" now gets Mary's version. No other files change.

The lockfile pins exact versions for reproducibility:
```json
// toms-space-server/asset-lock.json (auto-generated by engine CLI)
{
  "locked": {
    "goblin": {
      "ref": "larry-a3f8b2/goblin",
      "version": "2.1.0",
      "commit": "a1b2c3d4e5f6",
      "integrity": "sha256:...",
      "resolved_deps": {}
    }
  }
}
```

**Engine CLI commands:**
```bash
stone-soup assets install          # resolve manifest constraints, write lockfile
stone-soup assets update           # update all within constraints
stone-soup assets update goblin    # update one asset
stone-soup assets verify           # check signatures and integrity
```

### Asset Selection

Game servers cherry-pick individual assets via the manifest. Each asset is a self-contained bundle described by `asset.json` (looks, behaviors, sounds, dependencies). Asset packs/themes are loose organizational conventions within author namespaces, not strongly enforced — servers can mix space creatures with fantasy weapons.

Assets are immutable snapshots by author and version. Server operators swap references in the manifest rather than editing assets directly. To customize, fork the asset to `custom-assets/` and point the manifest there.

### Contribution Workflow

Two-tier model for different levels of contribution:

**Casual (on a dev server):** Tom can run a public development server. Players create and test assets using the in-game asset editor. Privileged users (Admins/Wizards) can trigger asset reloads. Changes are committed to git branches automatically; the editor handles git behind the scenes so casual players never touch it directly. New assets go into the player's namespace in the asset repo.

**Major (local clone + PR):** Steve clones Tom's server repo, runs it locally with hot-reload, works on a total conversion or major upgrade, then opens a pull request. Tom's admins review and merge. Tom updates the live server when ready.

### Roles and Player Status

Player status is **server-specific** — Greg can be a full user on Tom's server and probationary on Steve's. Same global identity, different standing per server. Status is stored in the server's PostgreSQL, not in the asset repo.

**Status progression:**
- **Probationary** — new player. Limited permissions. May need to complete requirements before promotion (tutorial, in-game achievements, questionnaire, vote by existing members — defined by the server's onboarding governance).
- **Full User** — standard player. Can play the game, create assets in their namespace.
- **Wizard** — can create and edit assets, scripts, and reference data on dev servers; can vote in their domain's governance
- **Moderator** — can review/approve asset contributions, trigger reloads
- **Admin** — full control, can edit server config, reference data, scripts, asset manifest, approve PRs

Promotion between statuses is governed by the governance system (see Onboarding below). Some servers auto-promote after tutorial completion; others require a vote from existing members. Server operators configure the initial status for new players (`server.json`).

## Governance

Governance as code: Lua scripts define the rules for how groups of Wizards make collective decisions about a game server's assets and configuration. Different domains can have different rules.

**Governance is opt-in per server.** The engine provides the governance infrastructure, but each server operator decides how much to use. Tom might have governance only for a few curated domains. Steve might set OWNERS=* and have players vote on everything. The governance UI is available in-game but not prominent by default — server operators control its visibility.

### Domains

A domain is a governed slice of the server. Each domain has its own OWNERS (who can vote), governance.lua (the rules), and assets.json (the assets it controls). The engine composes the final asset set at startup:

```
server asset-manifest.json       ← base manifest (admin-controlled)
  + governance/domains/trees/assets.json     ← governed by Trees Wizards
  + governance/domains/weapons/assets.json   ← governed by Weapons Wizards
  = resolved asset set
```

**Conflict policy** is configured in `server.json` by the server operator:
- `"domain_wins"` — domain governance overrides the base manifest
- `"admin_wins"` — base manifest takes precedence over domains
- `"error"` — conflicting entries are flagged and must be resolved manually

### Governance Scripts

Each domain's `governance.lua` defines the full lifecycle of a proposal: who can propose, whether seconding is required, sub-committee review, voting rules, and what happens on pass/fail.

Governance scripts can `import()` shared libraries from `governance/lib/` to compose rules from reusable building blocks:

```lua
-- governance/domains/trees/governance.lua
local majority = import("simple-majority")
local seconding = import("seconding")

governance = {
    -- Who can create proposals in this domain?
    can_propose = function(player, owners)
        return owners:is_member(player)
    end,

    -- Does a proposal need a second before voting opens?
    needs_second = true,
    second_timeout_days = 3,    -- auto-close if not seconded in time

    -- Sub-committee review before full vote?
    committee = nil,            -- none for trees; weapons might have one

    -- Voting rules
    evaluate = function(proposal, owners)
        return majority.evaluate(proposal, owners, {
            quorum = 0.5       -- 50% must vote
        })
    end,

    -- What happens when a proposal passes?
    on_pass = function(proposal)
        -- Engine executes this: update assets.json, commit, trigger reload
        return { action = proposal.type, apply = proposal.changes }
    end
}
```

A more complex domain with sub-committee review:

```lua
-- governance/domains/weapons/governance.lua
local supermajority = import("supermajority")
local committee = import("committee")
local seconding = import("seconding")

governance = {
    can_propose = function(player, owners)
        return owners:is_member(player)
    end,

    needs_second = true,
    second_timeout_days = 2,

    -- Balance sub-committee must approve before full vote
    committee = committee.new({
        name = "balance-review",
        members = { "alice-f82b01", "bob-3a91c2" },
        require_all = false,   -- any one member can approve
        timeout_days = 5
    }),

    evaluate = function(proposal, owners)
        return supermajority.evaluate(proposal, owners, {
            quorum = 0.6,      -- 60% must vote
            threshold = 2/3    -- 2/3 to pass
        })
    end,

    -- 3-day minimum discussion period
    min_discussion_days = 3,

    on_pass = function(proposal)
        return { action = proposal.type, apply = proposal.changes }
    end
}
```

### Proposal Lifecycle

1. **Propose** — A Wizard creates a proposal (via in-game UI or asset editor). The governance script's `can_propose` is checked.
2. **Second** (if required) — Another Wizard seconds the proposal. If not seconded within the timeout, the proposal closes.
3. **Committee review** (if configured) — Sub-committee members approve or reject. Proposal doesn't proceed to full vote until committee approves.
4. **Discussion period** (if configured) — Minimum time before voting can conclude, even if quorum is met.
5. **Vote** — Eligible Wizards cast signed votes via in-game UI. Votes are stored in PostgreSQL during the voting period.
6. **Evaluate** — The engine runs `governance.lua`'s `evaluate` function on each vote (or periodically). Returns `"pending"`, `"passed"`, or `"failed"`.
7. **Execute** — On `"passed"`, the engine runs `on_pass`, applies the changes (updates assets.json, reference data, etc.), commits to git, and triggers a reload.
8. **Archive** — The finalized proposal (with all votes) is committed to git as an audit trail.

### Proposal Types

The governance system is generic — it governs any change, not just asset swaps:

| Type | What it governs | Effect on pass |
|------|----------------|----------------|
| `asset_swap` | Change which asset is used | Updates domain's assets.json |
| `asset_add` / `asset_remove` | Add or remove assets from the domain | Updates domain's assets.json |
| `rule_change` | Modify reference data | Updates a JSON file in reference-data/ |
| `script_change` | Swap or modify a gameplay script | Updates a .lua file |
| `config_change` | Server parameters | Updates server.json |
| `member_add` / `member_remove` | Change domain membership | Updates domain's OWNERS |
| `status_change` | Promote/demote a player (e.g. probationary → full user) | Updates player status in Postgres |
| `domain_create` | Create a new domain | Handled by root governance |
| `governance_change` | Change the domain's own voting rules | Updates domain's governance.lua |

`domain_create` and `governance_change` are governed by the domain's own rules (or root governance for new domains). The governance system governs itself.

### Vote Storage

Votes are stored in **PostgreSQL** during the active voting period — avoids noisy per-vote git commits. When a proposal is finalized (passed, failed, or expired), the complete proposal with all votes is committed to git as a permanent audit trail in the domain's `proposals/` directory.

### Root Governance

`governance/root/` is the server-level governance layer. It controls:
- Creating new domains
- Server-wide proposals (things that don't belong to any domain)
- Fallback rules when a domain doesn't define something

The server operator (Tom) bootstraps the root governance. From there, everything — including delegating authority to new domains — flows through the governance system itself.

### Onboarding

Player promotion is a governance domain. The `onboarding` domain's governance.lua defines what it takes to advance from probationary to full user (and beyond). Requirements can mix automated checks with social approval:

```lua
-- governance/domains/onboarding/governance.lua
local majority = import("simple-majority")

governance = {
    -- Probationary users can self-propose for promotion
    can_propose = function(player, owners)
        return player:has_status("probationary")
    end,

    evaluate = function(proposal, owners)
        local player = proposal.target

        -- Automated requirements
        if not player:completed("tutorial") then
            return "pending", "Complete the tutorial"
        end
        if not player:completed("rings_of_angmar") then
            return "pending", "Touch all 5 Rings of Angmar"
        end
        if not player:answered("new_player_questionnaire") then
            return "pending", "Complete the new player questionnaire"
        end

        -- All checks passed — auto-promote (no vote needed)
        return "passed"
    end,

    on_pass = function(proposal)
        return { action = "status_change", target = proposal.target,
                 new_status = "full_user" }
    end
}
```

Different servers define completely different onboarding:
- **Tom's casual server**: auto-promote after completing the tutorial
- **Steve's hardcore server**: complete 5 Rings of Angmar, then get voted in by existing members
- **Mary's creative server**: submit an asset that gets approved by moderators
- **Open server**: no probation at all (`new_player_status: "full_user"` in server.json)

The same pattern works for higher promotions (full user → Wizard, Wizard → Moderator) — just different governance domains with different rules.

### Review-by-Playing Workflow

When Mary proposes a large set of changes to Tom's server, players can evaluate the changes by playing them:

1. Mary forks Tom's server repo and applies her changes (new assets, scripts, rule tweaks)
2. Mary runs her fork as a live server
3. Tom's players visit Mary's server to play-test the changes (see Cross-Server Identity below)
4. Back on Tom's server, the governance system runs a vote on Mary's pull request
5. If it passes, Tom's admins merge the PR and update the live server

This turns code review into playtesting. Players don't read diffs — they experience the changes.

## Cross-Server Identity (Multiverse)

Players have a single portable identity that works across all servers. The asset repo is the central registry — each player's `account.json` lives alongside their assets. Any server can pull from the asset repo to recognize players.

### How it works

1. Greg creates his namespace in the asset repo (`greg-a3f8b2/account.json`) with his chosen auth method(s).
2. Tom's server pulls from the asset repo. Greg can log into Tom's server.
3. Mary forks Tom's server (or pulls from the asset repo directly). Greg's account data comes with it.
4. Greg connects to Mary's server and authenticates — same password, or keypair challenge-response, depending on what Greg put in his account.
5. Greg is the same Greg everywhere. One identity, portable across the multiverse.

### Auth methods

Players and server operators choose from:

| Method | How it works | Tradeoff |
|--------|-------------|----------|
| **Password** | Argon2id hash in `account.json`. Greg uses the same password on any server that pulls the asset repo. | Simplest. Brute-forceable if repo is public — mitigated by high argon2 cost params. |
| **Keypair** | Public key in `account.json`. Greg manages his own private key. Servers send a challenge, client signs it. | Most secure. Awkward for casual players — requires key management, backup, multi-device sync. |
| **Both** | Password for daily login. Public key for high-trust operations (signing assets, governance votes, OWNERS verification). | Best of both. Password gets Greg in; keypair proves he's *really* Greg when it matters. |

Server operators configure what they accept in `server.json`:
```json
{
  "auth": {
    "methods": ["password", "keypair"],
    "require_keypair_for": ["wizard", "admin"]
  }
}
```

### One identity, many uses

| Use | Auth method |
|-----|-------------|
| Log into any server | Password or keypair |
| Asset namespace ownership | Public key in OWNERS, signed commits |
| Governance votes | Signed vote records (keypair) |
| Git commit signing | `git commit -S` (keypair) |
| Casual cross-server play | Password (no key management needed) |
| Federation character state | Same identity across all servers in a federation |

## Federations

A federation is a group of servers that trust each other and share portable player state. Greg can earn the Sword of Ba'al on one Hyboria server and carry it to another. Each federation has its own git repo.

### Federation Repo Structure

```
hyboria/                                ← git repo for the federation
  federation.json                       ← member servers, trust rules, shared config
  players/
    greg-a3f8b2/
      character.json                    ← class, level, stats
      inventory.json                    ← items with signed attestations
      achievements.json                 ← signed achievement records
    mary-0bf221/
      character.json
      inventory.json
      achievements.json
```

### Federation Configuration

```json
// hyboria/federation.json
{
  "name": "Hyboria",
  "description": "A federation of fantasy dungeons",
  "member_servers": {
    "dungeon-of-doom":   { "public_key": "ssh-ed25519 AAAA...", "url": "..." },
    "halls-of-angmar":   { "public_key": "ssh-ed25519 BBBB...", "url": "..." },
    "crypt-of-baal":     { "public_key": "ssh-ed25519 CCCC...", "url": "..." }
  },
  "shared_rules": {
    "max_level": 20,
    "allowed_classes": ["barbarian", "wizard", "rogue", "paladin"],
    "asset_manifest": "hyboria-assets.json"
  }
}
```

Each member server has a keypair. The federation repo lists the public keys of all trusted servers.

### Signed Attestations

Servers sign what they grant. An item isn't just "Greg has Sword of Ba'al" — it's a cryptographic attestation:

```json
// hyboria/players/greg-a3f8b2/inventory.json
{
  "items": [
    {
      "name": "Sword of Ba'al",
      "asset_ref": "larry-a3f8b2/sword-of-baal@1.0.0",
      "granted_by": "crypt-of-baal",
      "granted_at": "2026-03-15T20:30:00Z",
      "signature": "..."
    },
    {
      "name": "Shield of Angmar",
      "asset_ref": "mary-0bf221/shield-of-angmar@2.0.0",
      "granted_by": "halls-of-angmar",
      "granted_at": "2026-03-18T14:15:00Z",
      "signature": "..."
    }
  ]
}
```

Any Hyboria server can verify each item's signature against the granting server's public key in `federation.json`. This prevents cheating: a server can't forge items it didn't grant. If a server goes rogue, the federation removes its key from `federation.json` and all its attestations become unverifiable.

### How Greg Travels Between Servers

1. Greg plays on Crypt of Ba'al (a Hyboria server). Game state lives in Postgres during play.
2. On logout (or periodically), Crypt commits Greg's state to the `hyboria` federation repo — signed with Crypt's server key.
3. Greg logs into Halls of Angmar (another Hyboria server). Halls pulls `greg-a3f8b2/` from the federation repo.
4. Halls verifies signatures, loads Greg's character. Greg has his Sword of Ba'al.

### Multiple Federations

Greg can be in multiple federations simultaneously. Different character, different state, different rules:

```
stone-soup-assets/         ← Greg's global identity + assets
  greg-a3f8b2/
    account.json

hyboria/                   ← Greg's fantasy character (level 8 barbarian)
  players/greg-a3f8b2/

starleague/                ← Greg's space character (level 3 space ranger)
  players/greg-a3f8b2/
```

Same `greg-a3f8b2` namespace everywhere. One identity, many characters.

### Shared Asset Compatibility

Federations need all member servers running compatible assets — you can't have the Sword of Ba'al if the destination server doesn't have that asset. `federation.json` can include a shared asset manifest that all member servers must include in their own manifests, or at minimum a set of required asset refs.

### Federation Governance

Who decides which servers join Hyboria? This maps to the governance system. The federation repo can have its own `governance/` directory — member servers vote on new applicants, rule changes, and ejecting rogue servers. The same Lua governance scripts, just applied at the federation level instead of the server level.

### Why Not Git Branches

Git branches were considered for federations but don't map well:
- Branches represent divergent versions of the same content, not parallel namespaces
- A federation branch would carry the entire asset repo content plus character state
- Multiple servers pushing to one branch causes merge conflicts

Federation repos are cleaner: standalone, small (just player state), independently cloneable, with repo-level access control.

## Architecture Decisions

### Gameplay
- **Style**: Real-time action RPG (Diablo 2-like). Click-to-move, mouse-based interaction, keyboard for action skills.
- **Action bar**: Skills with cooldowns (e.g. "triggered, recharges in 10s"). Hotkeyed to keyboard.
- **World**: Shared persistent overworld with both shared and instanced dungeons.
- **Scale**: Hundreds of concurrent players.
- **Server tick**: Fixed-rate game loop (e.g. 20-30 ticks/sec). Server is authoritative — client sends inputs (move-to, use-skill), server simulates and broadcasts state.

### Server (in engine repo)
- **Language**: C#
- **ECS**: Arch (pure C#, archetype-based, source-generated queries)
- **Database**: PostgreSQL for player state, world state, entity persistence, and active governance votes (not for assets)
- **Asset storage**: Flat files on disk in the game server repo, versioned by git
- **Web framework**: ASP.NET Core (HTTP APIs for asset editing, auth)
- **Real-time**: WebSocket on Kestrel (or SignalR) for game state
- **Serialization**: MessagePack over WebSocket for game state; JSON for editor APIs
- **Scripting**: Lua via MoonSharp (pure C#, MIT, sandboxed) for gameplay logic
- **Local dev**: `git clone` + `./run.sh` gives a working server with hot-reload

### Game Client (in engine repo)
- **Platform**: Web browser
- **Rendering**: PixiJS (2D WebGL renderer, not a full game engine)
- **Networking**: WebSocket + MessagePack to server
- **Input**: Click-to-move (pathfinding on client for responsiveness, validated by server). Keyboard for action bar skills.
- **UI**: HTML/CSS overlaid on PixiJS canvas for HUD, action bar, menus, inventory
- **Editor access**: "Edit" action in-game opens the Asset Editor in a new browser tab/window

### Asset Editor (in engine repo, separate web app, see EDITORS.md for full research)
- **Shell**: VS Code-like workbench — dockview (MIT, React) for tabbed/split-pane layout
- **File tree**: Sidebar backed by game server repo's file structure, organized by asset type
- **Text/code editing**: CodeMirror 6 (MIT, modular, lightweight)
- **Editor registry**: File type → editor component mapping. Opening a file picks the right editor:
  - `.png`, `.sprite` → Piskel (Apache-2.0, needs fork) or Dotting (MIT, React component)
  - `.tilemap` → tilemap-editor (MIT, 30kb, npm, designed for embedding)
  - `.dialog` → DialogBench (MIT, vanilla JS) or Dialogger (MIT)
  - `.ink` → CodeMirror with Ink syntax highlighting; inkjs (MIT, npm) or yarn-bound (MIT, npm) for runtime
  - `.lua` → CodeMirror with Lua syntax highlighting
  - `.music` → BeepBox/JummBox (MIT, needs fork)
  - `.sfx` → jsfxr (Unlicense, npm library)
  - `.audio` → AudioMass (AGPL-3.0, needs fork)
  - `.particles` → tsParticles (MIT, npm)
  - `.bmfont` → SnowB BMF (MIT, needs fork)
  - `.json` → CodeMirror with JSON schema validation
  - `.palette` → iro.js (MPL-2.0, npm)
  - `.ui` → GrapesJS (BSD-3-Clause, npm, designed for embedding)
- **Sprite packing**: Free Texture Packer core (MIT, npm)

### Data Architecture (see ecs.md for full details)

Four layers:
1. **Reference data** (JSON): game rules, class tables, item base types, affix pools. Declarative — says *what*. Read-only at runtime.
2. **Scripts** (Lua): gameplay logic. Imperative — says *how*. Event-driven hooks into the engine (e.g. `on("damage_dealt", ...)`, `on("projectile_hit_tile", ...)`).
3. **Entity templates** (JSON, resolved by TemplateRegistry): shared defaults for entity types. Templates form inheritance chains resolved at entity creation time.
4. **ECS components**: per-entity runtime state. Concrete struct values.

Key patterns:
- **Creatures**: deep template chains (goblinChief -> goblin -> creature), mostly shared defaults with rare per-instance overrides
- **Items (D2-style)**: shallow prototype (just base type), stats rolled at creation, modifier composition system aggregates affixes across all equipped items
- **Character classes**: reference data (not templates), accumulated by level, multi-class via ClassLevels component (dictionary of class → level)
- **Persistence**: sparse overrides only — diff entity state against type defaults, store only what changed
- **Scripts as assets**: Lua scripts live alongside the assets they relate to (a fire elemental's behavior.lua sits next to its sprite and template). Cherry-picked into game servers like any other asset.

### World Generation
- Large open 2D world composed of authored tile map chunks
- Chunks have edge tags (auto-derived from edge tiles or manually annotated)
- Wave Function Collapse at the macro level composes chunks into a coherent world
- Supports: weighted placement, chunk rotation, pinned/fixed chunks, biome regions
- Users edit individual chunks; edge compatibility is validated or re-collapsed on change

## Open Questions

### Gameplay
- Chunk size for WFC world composition (16x16 or 32x32 tiles per chunk)
- Tile map editor metadata: can tilemap-editor attach per-tile attributes (e.g., impassable, secret passage)? May need to extend it or use a separate collision/attribute layer.
- Server tick rate: 20 or 30 ticks/sec? Lower = less CPU/bandwidth, higher = smoother feel. D2 used 25fps.
- Pathfinding: client-side prediction with server validation? Or server-authoritative pathfinding only?
- Instance management: how are dungeon instances created/destroyed? Player enters portal → server spawns instance? Timeout after last player leaves?

### Scripting & Governance
- How much power should Lua scripts have? (create/destroy entities, modify components directly, or limited to event hooks and parameter modification?) This applies to both gameplay scripts and governance scripts — governance Lua should probably be more restricted than gameplay Lua.
- Governance sandbox boundaries: governance scripts can update assets.json and trigger reloads, but what else? Can they modify server.json directly? The `on_pass` return value constrains this, but the allowed action set needs defining.

### Assets & Scaling
- Asset repo scaling: single monorepo works initially, but may need to split to per-user repos if the community grows large. The manifest format supports both — just change the `source` URL.
- Asset dependency resolution: how complex can dependency trees get? Current assumption is shallow (an asset depends on 0-2 others). If deep transitive dependencies emerge, may need more sophisticated resolution.

### Identity & Federation
- Account registration moderation: who merges PRs that add new namespaces to the asset repo? Auto-merge with basic validation (unique namespace, valid JSON, key-prefix matches key)? Or some review process?
- Should servers cache account data locally, or pull from the asset repo on every auth attempt? Caching is faster but can be stale.
- Federation state snapshot frequency: on player logout? Periodically? On significant events (level up, rare item)? Tradeoff between git history size and state freshness when hopping servers.
- Federation governance bootstrap: who creates a federation? Anyone? Does the engine repo provide tooling (`stone-soup federation create`)?
- Can a server belong to multiple federations simultaneously? (A server could be in both Hyboria and a cross-genre "PvP Arena" federation.)

## Implementation Plan

### Phase 1: Character walks around on screen

The thinnest vertical slice through server + client that proves the core loop works. Everything else layers on top.

**Server (C#):**
1. Create `stone-soup-engine/` repo with a C# solution
2. ASP.NET Core host with a WebSocket endpoint
3. Arch ECS world with basic components: `Position`, `Velocity`, `TemplateRef`
4. Fixed-rate game loop (e.g. 20 ticks/sec): process inputs → run movement system → broadcast state
5. Server-authoritative: client sends `MoveToTarget { x, y }`, server updates `Position` each tick
6. MessagePack serialization for WebSocket messages

**Client (web):**
1. npm project with PixiJS + MessagePack
2. WebSocket connection to server
3. Click on canvas → send `MoveToTarget` to server
4. Receive position updates → render a placeholder sprite moving on a placeholder tilemap
5. Basic client-side interpolation for smooth rendering between server ticks

**Multiplayer from day one (up to 10 players):**
- Server tracks multiple WebSocket connections, each mapped to a player entity
- Game loop broadcasts position updates for all entities to all connected clients
- Clients render all nearby players, not just their own
- Join/leave: connecting spawns a player entity, disconnecting removes it

**What this proves:**
- Arch ECS works for a game loop
- WebSocket + MessagePack networking works
- Server-authoritative input handling works
- Multiple clients see each other moving in real-time
- The `dotnet run` / `npm start` local dev experience works

**What this intentionally skips (for later phases):**
- TemplateRegistry, asset loading, manifest/lockfile
- Auth, accounts, OWNERS
- Lua scripting
- Governance, federations
- Interest management / area-of-interest filtering (all players see all entities for now)
- Pathfinding (direct move-toward-target is fine for phase 1)
- Action bar, skills, cooldowns
- Persistence (no Postgres yet — all state is in-memory)
- Asset editor

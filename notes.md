# Mekanism Covers → Horizon — first port (0.2.0), required parent declared (0.2.1), fill refuses a lossy stack (0.2.2), the click refuses one too (0.2.3), the appearance family re-measured blocked (0.2.4)

Port of **Mekanism Covers 1.3-BETA+1.21** (`dev.lucaargolo.mekanismcovers`, author D4rkness_King,
**MPL-2.0**), the exact ATM10 jar `mekanismcovers-1.3-BETA+1.21.jar` (Modrinth
`E3sGVcD8` / version `89QaQ0n0`, SHA-1 `1cfb68fcc9b833af7b992024943dc1e8d45799af`, 136,513 B; kept
as evidence at `ports/_shared/licence-cache/`). Upstream behaviour was read from
`github.com/lucaargolo/mekanism-covers` at `47a3c49` (`mod_version=1.3-BETA+1.21`) — analysis
only, no Java was translated.

**Class `integration`, tier `machines`** (`ports/ledger.csv`). Licence **MPL-2.0 → rank 0**; the
carried art (two 16×16 block textures and the mod's icon) is the mod's own, redistributed under
the same MPL-2.0 (`LICENSE`, `LICENSE-NOTICE.md`). Not on the upstream registry before this
version: a **first publication** (`dispatch-gate.py` exit 0).

Skills: superpowers/using-superpowers,brainstorming,writing-plans,test-driven-development,systematic-debugging,verification-before-completion; BeautifulRust/rust-best-practices

## 0.2.5 — re-cut to `11cd443`; the appearance family re-measured again: still `blocked(block_appearance)` (2026-12-10)

**Why this version exists.** Re-cut at the campaign pin `11cd4438f756aa5ed1fb90802dfde0cf7a9e38be` +
mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0` (mechanical `repin-port.sh --bump patch`) and the
scheduled **re-check at the pin that moves** (§0.2.4 / Next slice below): measure first, implement
only if the pin grew a per-position foreign-block appearance hook. It did not. No behaviour changed;
the package bytes change only in the pin identity, the version string, the manifest/`README.md`
description of the new measurement, `Cargo.toml`'s version and `tools/build-game.sh`'s `SDK_PIN`
(now `11cd443…`). `src/`, `data/` and `assets/` are untouched.

Skills: superpowers/using-superpowers,writing-plans,test-driven-development,systematic-debugging,verification-before-completion; BeautifulRust/rust-best-practices

### The measurement at `11cd443` (819 hooks; verbatim transcript in `evidence/mekanismcovers/repin-11cd443/pin-recheck-11cd443.log`)

Run from `ports/mekanismcovers` after the re-pin, so `.horizon/sdk/build` names `11cd4438f…`:

```
$ cargo horizon-mod hooks appearance
No hook of 11cd443 matches `appearance`.
EXIT:0
```

`cargo horizon-mod hooks shape` lists the same server-side state hooks as at `0a875da`
(`update_shape` — *"Answer only for your own blocks"*, replace contract), plus one new entry,
`vanilla_block_shapes`, whose doc scopes it to **vanilla** blocks — the cable is another package's
block, so it cannot answer for `mekanism:basic_universal_cable` either.
`cargo horizon-mod hooks light_emission` returns `light_emission`, whose doc still says it is asked
only for a block that declares `dynamic_light: true` and *"parts on other blocks are never asked"*.

The surface grep (7,586,512 characters, 819 hooks — up from 749 at `0a875da`):

```
'get_appearance'  False    'block_appearance'  False    'block_model'    False
'getAppearance'   False    'model_override'    False    'visual_state'   False
'getVisualState'  False    'render_state'      False    'state_for_rendering'  False
hooks whose id matches 'appearance': none
```

The word `appearance` itself occurs only twice in docs, both about the local player's first-person
arm (`minecraft:player#main` sprite/slim) — not a block hook. `api-source/` grep for
`block_appearance|get_appearance|getAppearance` is empty. The nearest render members are unchanged
in scope: `block_render_visibility` (state-global hide, *"depends on the state alone"*),
`add_section_geometry` (client section meshes), `bake_model_loader` (the mod's own loaders) and
`block_entity_submit` (the mod's **own** block-entity type). None chooses a block model per position
for a foreign block, and none reads the cover state in the transmitter's saved data.

**Result: `blocked(block_appearance)` stands**, with `blocked(no-foreign-block-shape)` and
`blocked(no-foreign-dynamic-light)` as its siblings. No fake appearance was written: no generated
tile, no client-side draw pretending to be the appearance call. The slice is the re-check plus the
re-cut, re-proved in game below — exactly the outcome §0.2.4 prescribed for a still-absent surface,
now at a pin whose package can actually be built (every `0a875da` SDK asset answers 404).

Red-first record: the slice gate itself was red before the work — `check-slice.py mekanismcovers
--strict` → `INCOMPLETE: manifest pin is 0a875da, not 11cd443` / `no evidence dir repin-11cd443/`
(exit 1). There is no new runtime behaviour to unit-test red-first; the 19 existing tests are the
regression suite and passed unchanged at the new pin.

### The 0.2.5 ladder (all evidence in `evidence/mekanismcovers/repin-11cd443/`)

| step | result |
|---|---|
| tests | `cargo test --offline` → **19 passed**, 0 failed (`sdk-test.log`; run remotely via `build-slot.sh`, `BUILD_LOCAL` unset) |
| lints | clippy `--all-targets -D warnings` 0 warnings (`sdk-clippy.log`, remote); `cargo fmt -p mekanismcovers -- --check` clean (`sdk-fmt.log`, remote; `cargo fmt --all` additionally flags two SDK `build.rs` files under the remote 1.95 rustfmt — not this port's code) |
| build ×2 | `cargo horizon-mod build` twice, byte-identical (`sdk-build.log`, remote); probe `Cargo.lock` stripped with `zip -d` as in 0.2.1–0.2.4 → **112,049 B**, SHA-256 `344e872d5f586d9dc2ef0247d98fa5dd8931e4ef0decb7cdfc6ba7ec7a7d121b`, 24 entries, no packed lock |
| check | `mekanismcovers 0.2.5 (native-mod, format native-1/11cd4438f…/e59da90…, for 26.3)`, `112049 bytes, SHA-256 344e872d…21b`, EXIT 0 (`sdk-check.log`, remote) |
| fits | `11cd443  made for`, EXIT 0 (`sdk-fits-pin.log`; run locally against `HORIZON_SDK_BASE=…/sdk/11cd443/channel` — the remote forwarder drops that env var and answers `no SDK release for a build starting 11cd443`, exit 2 there) |
| manifest deps | `check-manifest-deps.py mekanismcovers` → `ok declared=['mekanism']`, exit 0 |
| data dialect | `check_261_dialect.py` → 2 recipe files, every one in the 26.3 dialect (`sdk-dialect.log`) |
| pair build | `tools/build-game.sh` (local slot, per its header) → `Compiling mekanism (1 of 2)` / `Compiling mekanismcovers (2 of 2)`, `native-11cd443-ace13663e5ec` (`pair-build-0.2.5.log`); parent is `mekanism` 0.2.20 at `11cd443` |
| e2e default | **PASS**, `EXIT:0` — phases A–N plus the plain-build control (`e2e-default.log`; copied to `evidence/mekanismcovers-e2e/e2e.log`) |
| e2e counterfactual | `SELFTEST=1` → **FAIL**, `EXIT:1` at phase E (`e2e-selftest.log`; copied to `evidence/mekanismcovers-e2e/e2e-selftest.log`) |

The appearance screenshot pair from the old Next slice was **not** run: there is no appearance hook
to draw with, so a screenshot could only re-prove the bare cable. That remains the first step of the
next appearance slice once a pin ships the symbol.

## 0.2.4 — the appearance family re-measured: still `blocked(block_appearance)` (2026-11-23)

**Why this version exists.** The mechanical half has no workable gap left at this pin, so the next slice
was the cover's **appearance** — the family table's `blocked(no-foreign-block-appearance)` row, with
`shape`, `light` and `getAppearance` as its siblings. The slice rule is a **re-check before any
code**: if the pin (or the parent port) has the hook, implement it; if not, the measurement *is* the
slice and the row stays `blocked(<symbol>)`. It was re-checked at **`0a875da91dbb0fdcb7ba8c42c11341aa229af51a`**
+ mixins **`e59da9094f0c2fdda6c627fe9eff22dec6a906f0`** and the hook is still absent.

Skills: superpowers/using-superpowers,writing-plans,verification-before-completion; BeautifulRust/rust-best-practices

### The measurement (verbatim; full transcript in `evidence/mekanismcovers/pin-recheck-0.2.4.log`)

Run from `ports/mekanismcovers`, whose `.horizon/sdk/sdk.json` names
`build.commit = 0a875da91dbb0fdcb7ba8c42c11341aa229af51a`:

```
$ cargo horizon-mod hooks appearance
No hook of 0a875da matches `appearance`.
EXIT:0

$ cargo horizon-mod hooks shape
hook:rail_valid_shape  (NeoForge: IBaseRailBlockExtension.isValidRailShape)
    Whether the rail `state` may take `shape` (`IBaseRailBlockExtension.isValidRailShape`),
hook:update_shape  (NeoForge: none (vanilla BlockBehaviour.updateShape; NeoForge adds no event or extension for it))
    An authoritative server is about to compute the state the block
hook:blocks  (NeoForge: RegisterEvent)
    Blocks this mod adds, declared in code rather than one file each
hook:calculate_player_turn  (NeoForge: CalculatePlayerTurnEvent)
    The mouse sensitivity and cinematic camera option a grabbed player's
hook:camera_distance  (NeoForge: CalculateDetachedCameraDistanceEvent)
    Final scaled third-person camera distance, before visual-shape collision clipping.
hook:can_be_connected_to  (NeoForge: IBlockExtension.canBeConnectedTo)
    On an authoritative server, whether the block `state` at `pos` lets the fence, wall, or
hook:can_survive  (NeoForge: none (vanilla BlockBehaviour.canSurvive; NeoForge adds no event or extension for it))
    On an authoritative server, `BlockState.canSurvive` for `state` at
hook:can_sustain_plant  (NeoForge: IBlockExtension.canSustainPlant)
    On an authoritative server, `IBlockExtension.canSustainPlant` for the soil `ground` at
hook:connects_to  (NeoForge: none (vanilla FenceBlock.connectsTo / WallBlock.connectsTo / IronBarsBlock.attachsTo))
    Whether a fence, wall, or iron bars or pane of yours connects a side:
hook:ender_pearl_teleport  (NeoForge: EntityTeleportEvent.EnderPearl)
    A server player's or mob's ender pearl is about to teleport its `owner`
hook:on_block_state_change  (NeoForge: IBlockExtension.onBlockStateChange)
    A write through `Level.setBlock` held and the block at `pos` changed from `old` to
hook:portal_spawn  (NeoForge: BlockEvent.PortalSpawnEvent)
    A fire placed at `pos` (`state`) found an empty obsidian frame, `shape`,
hook:rail_direction  (NeoForge: IBaseRailBlockExtension.getRailDirection)
    The track the rail `state` at `pos` lays for `cart`
hook:recipe_book_categories  (NeoForge: none (RegisterRecipeBookSearchCategoriesEvent registers search groups only, not a recipe type's categories))
    Supply categories and vanilla-shaped displays for custom recipe types.
hook:should_redstone_wire_connect_to  (NeoForge: none (vanilla BlockBehaviour.shouldRedstoneWireConnectTo; NeoForge adds no event or extension for it))
    `BlockBehaviour.shouldRedstoneWireConnectTo`: set `connected` to say
EXIT:0

$ cargo horizon-mod hooks light_emission
hook:light_emission  (NeoForge: IBlockExtension.getLightEmission, IBlockStateExtension.getLightEmission)
    The light the block `state` emits at `pos` in `dimension`
EXIT:0
```

The surface itself, by grep rather than by memory (`surface.json` is 6,807,688 B / 749 hooks):

```
surface.json: 6807415 characters (6807688 bytes on disk), 749 hooks
family terms in the whole file:
  'appearance'           False
  'get_appearance'       False
  'getAppearance'        False
  'block_appearance'     False
  'block_model'          False
  'model_override'       False
  'visual_state'         False
  'getVisualState'       False
  'render_state'         False
  'state_for_rendering'  False
hooks whose id matches 'appearance': none
```

The nearest render members are **not** the family: none of them chooses a block model per position,
and none reads the cover state the transmitter's saved data holds.

| hook | scope / side | why it cannot draw the cover on the parent's cable |
|---|---|---|
| `block_render_visibility` | block/**state**, client | *"The answer depends on the state alone"* — it can only **hide** a state globally; it cannot substitute a block's model at one position, and hiding every `mekanism:basic_universal_cable` state would hide the bare cables too |
| `add_section_geometry` | client | extra quads in a chunk section's mesh — a **client-side draw** (and on mesher worker threads), not a block-appearance override; the reviewer's row waits for the appearance call, not a renderer |
| `block_entity_submit` | block entity, key = **block** | draws the mod's **own** block entity type; the cable's type is the parent package's and this package cannot declare its renderer |
| `bake_model_loader` | client | bakes models for a loader **the mod registered** (its own assets), once per resource load — no per-position choice |
| `update_shape` | block/state, server | *"Answer only for your own blocks"* — the `shape` sibling is still `blocked(no-foreign-block-shape)` |
| `light_emission` | block/state, both | asked only for a block whose row declares `dynamic_light: true`, and *"parts on other blocks are never asked"*; `ports/mekanism/data/mekanism/horizon/block/basic_universal_cable.json` declares none — `blocked(no-foreign-dynamic-light)` stands |

**Result: `blocked(block_appearance)`.** The family table's row keeps its name
(`blocked(no-foreign-block-appearance)`); the missing call is a `block_appearance` /
`get_appearance`-shaped hook that answers for a block another package declares, which the pin does
not have. No renderer and no texture hack was written: a client-side draw would not be the API the
reviewer's row is waiting for, and it could not read the cover state the server stores.

This slice therefore changes **no behaviour**. The package differs from 0.2.3 in the version string,
the manifest's own description of the re-measurement, `README.md` and this file; the Rust and the
carried data are byte-identical to 0.2.3's staged source, which `diff -r` records in
`no-behaviour-change-0.2.4.log` (`libmekanismcovers.so` differs only because the crate version is
compiled in, as it was on every previous version bump). Per AGENTS.md *"An evidence-only slice is
not a version"* the orchestrator decides whether a 0.2.4 record is worth appending; the port keeps the
delivered bytes either way.

### The 0.2.4 ladder

| step | result |
|---|---|
| tests | `cargo test --offline` → **19 passed**, 0 failed (`sdk-test.log`, regenerated for 0.2.4) |
| lints | clippy 0 warnings, `cargo fmt --all -- --check` clean (`sdk-clippy.log`, `sdk-fmt.log`) |
| build ×2 | **112,024 B**, SHA-256 `6aa32492d9ae90926ed68024b6d457dd087557d8833ab9675f771d6d6c0ad488`, `cmp` identical, 24 entries, no packed lock (`sdk-build.log`) |
| check | `mekanismcovers 0.2.4 (native-mod, format native-1/0a875da…/e59da90…, for 26.3)`, `112024 bytes, SHA-256 6aa32492…ad488`, **EXIT 0** (`sdk-check.log`) |
| fits, pin | `0a875da  made for`, EXIT 0 (`sdk-fits-pin.log`) |
| fits, other | `0b14f8a  fits`, EXIT 0 (`sdk-fits-0b14f8a.log`) |
| package gate | `verify-sdk-package.py mekanismcovers` → **1/1** (9 checks: package, runtime byte-identical, every packed file the tree's bytes, no packed lock, 19 tests, clippy, check, fits, skills) |
| manifest deps | `check-manifest-deps.py mekanismcovers` → `ok declared=['mekanism']`, exit 0 |
| absence proof | unchanged `[dependencies] mekanism >= 0.2.2` table; `dep-absent.log` (0.2.2) still quotes the resolver's refusal |
| data dialect | `check_261_dialect.py` → 2 recipe files, every one in the 26.3 dialect (`sdk-dialect.log`) |
| pair build | `tools/build-game.sh` → `Compiling mekanism (1 of 2)` / `Compiling mekanismcovers (2 of 2)`, `native-0a875da-afe9dbf92b65` (`pair-build-0.2.4.log`) |
| no behaviour change | `diff -r` against 0.2.3's staged source: `src/`, `data/`, `assets/`, `LICENSE`, `LICENSE-NOTICE.md`, `icon.png` **IDENTICAL**; only the version strings, the manifest description and `README.md` differ (`no-behaviour-change-0.2.4.log`) |
| e2e logs | `check-e2e-logs.py mekanismcovers-e2e --strict` → `logs=6 ok=6 missing-exit=0 bad-exit=0` |

The six legs (unchanged A–N scenario, against the 0.2.4 pair):

| leg | log | result |
|---|---|---|
| main | `e2e.log` | **PASS**, `EXIT:0` (A–N) |
| control (plain build) | `e2e-control.log` | **PASS**, `EXIT:0` |
| control counterfactual | `e2e-control-negative.log` | **FAIL**, `EXIT:1` |
| selftest (replace) | `e2e-selftest.log` | **FAIL**, `EXIT:1` |
| selftest (the fill refusal) | `e2e-selftest-refusal.log` | **FAIL**, `EXIT:1` |
| selftest (the click refusal) | `e2e-selftest-named.log` | **FAIL**, `EXIT:1` |

**Harness note (new).** The pair build's launcher tag `native-0a875da-afe9dbf92b65` was pruned from the
shared `~/.cache/horizon-e2e/root/data/horizon-launcher/versions` by a concurrent agent's
`native-build` between the build and the legs, so `tools/build-game.sh --env` (which re-finds the
newest tag) answered `no paired game installed`. Every leg launched the **exported** copy
`~/.cache/horizon-e2e/0a875da/mekanismcovers/` instead, which `export_version` had already written
(hard links; `native-mods.json` lists `mekanism` 0.2.9 + `mekanismcovers` 0.2.4, `libmekanismcovers.so`
SHA-256 `b1e2d01a…f081`). The logs therefore test the delivered source; the tag name is only the
launcher's bookkeeping.

The probe-generated `Cargo.lock` is stripped from each build with `zip -q -d … Cargo.lock`; both
stripped archives are byte-identical and the gate's "no packed Cargo.lock" check is green. The
manifest declares a *mod* dependency, not a crates.io one, so nothing needs the lock. `LICENSE` and
`LICENSE-NOTICE.md` are byte-identical to 0.2.3 and still packed.

## 0.2.3 — the same rule on the click path (2026-11-23)

**Why this version exists.** 0.2.2 closed the fill path: a cover stack carrying anything besides
`cover_block` can no longer be *made*. `cover_click` still consumed one. A filled cover renamed in
an anvil is hand-made — the fill now refuses that stack — and the click stored only the block id,
so a strip handed back a fresh empty cover and an unnamed block: the name was lost at the only other
point that consumes a cover stack. This is the 0.2.2 next-slice item, taken before the appearance
half because it is the same rule and needs no new API.

Skills: superpowers/using-superpowers,test-driven-development,verification-before-completion; BeautifulRust/rust-best-practices

### The rule (pure, in `runtime`)

`runtime::attachable(id, stack)` is the click's rule: a filled cover may be put on a transmitter only
when its stack says nothing besides the block (`CoverStack::BlockOnly`) and the id is well formed.
`support::cover_components` — the helper the 0.2.2 recipe already uses — reports that fact;
`cover_click` maps it and refuses with `InteractionResult::Fail`, so the stack stays in hand and the
transmitter keeps any cover it already wore. Nothing was added to `special`: the recipe path is
unchanged.

| path | stack | through 0.2.2 | now |
|---|---|---|---|
| fill | cover stack with extra components | no result, nothing consumed | unchanged |
| click, filled cover | cover renamed in an anvil | applied; the strip lost the name | **refused**: no key written, stack stays in hand |
| click, plain filled cover | only `cover_block` | applies | unchanged (e2e D) |

### Red first (verbatim, `sdk-test-red-0.2.3.log`)

The test was written first; its first run could not compile because the API it names did not exist
yet (`error[E0425]: cannot find function 'attachable' in this scope`, `EXIT:101`). A stub that
accepted every stack then made the failure behavioural, and that stub run is what
`sdk-test-red-0.2.3.log` keeps, so the recorded failure is the behaviour and not a missing name:

```
test runtime::tests::a_cover_with_components_of_its_own_cannot_be_put_on_a_transmitter ... FAILED

---- runtime::tests::a_cover_with_components_of_its_own_cannot_be_put_on_a_transmitter stdout ----
thread 'runtime::tests::a_cover_with_components_of_its_own_cannot_be_put_on_a_transmitter' (3660261) panicked at src/runtime.rs:490:9:
a named filled cover would lose its name on the strip

test result: FAILED. 18 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
```

Green after the rule: **19 passed, 0 failed**. Every earlier test (the fill refusals, the strip, the
attach arithmetic) passes unchanged, so the new refusal is the click's alone.

### The 0.2.3 ladder

| step | result |
|---|---|
| tests | `cargo test --offline` → **19 passed**, 0 failed (`sdk-test.log`, regenerated for 0.2.3) |
| lints | clippy 0 warnings, `cargo fmt --all --check` clean (`sdk-clippy.log`, `sdk-fmt.log`) |
| build ×2 | **111,743 B**, SHA-256 `c9d4e8705f37f5a10dc8f70bed96c35b3bb1fa4da3d77b2172ace386c33b631f`, `cmp` identical, 24 entries, no packed lock (`sdk-build.log`) |
| check | `mekanismcovers 0.2.3 (native-mod, format native-1/0a875da…/e59da90…, for 26.3)`, `111743 bytes, SHA-256 c9d4e870…631f`, **EXIT 0** (`sdk-check.log`) |
| fits, pin | `0a875da  made for`, EXIT 0 (`sdk-fits-pin.log`) |
| fits, other | `0b14f8a  fits`, EXIT 0 (`sdk-fits-0b14f8a.log`) |
| package gate | `verify-sdk-package.py mekanismcovers` → **1/1** (9 checks: package, runtime byte-identical, every packed file the tree's bytes, no packed lock, 19 tests, clippy, check, fits, skills) |
| manifest deps | `check-manifest-deps.py mekanismcovers` → `ok declared=['mekanism']`, exit 0 |
| absence proof | `dep-absent.log` (0.2.2), still the same `[dependencies] mekanism >= 0.2.2` table: `error: mekanismcovers requires missing mod mekanism (…)`, EXIT 1 |
| pair build | `tools/build-game.sh` → `Compiling mekanism (1 of 2)` / `Compiling mekanismcovers (2 of 2)`, `native-0a875da-c60077301fe3` (`pair-build-0.2.3.log`) |

The probe-generated `Cargo.lock` is stripped from each build with `zip -q -d … Cargo.lock`; both
stripped archives are byte-identical and the gate's "no packed Cargo.lock" check is green. The
manifest declares a *mod* dependency, not a crates.io one, so nothing needs the lock.

The licence and its notice were **not touched** in this slice (`LICENSE` is the MPL-2.0 text,
`LICENSE-NOTICE.md` names D4rkness_King and the repository; both are still packed). The notice's
status parenthetical still says 0.2.2; it was left as delivered at the owner's instruction.

### In-game proof (fail-capable), phase N

Against the paired build (`mekanism` 0.2.8 + this package), the same arena and cable as phase M:

| phase | assertion | how it could fail |
|---|---|---|
| N | a `mekanismcovers:cover` carrying `cover_block=minecraft:stone` **and** `custom_name` (hand-made: the fill refuses that stack) is sneak-clicked on `mekanism:basic_universal_cable` at `12,64,8`; the read-back is `Found no elements matching mekanismcovers:cover`, the cover stays in hand (1), the cable is still there | 0.2.2 applied it and wrote the block id — the name would be gone on the next strip; the in-hand component read proves the stack really carried the name |
| N, `SELFTEST=named` | the same click is *claimed* to cover the cable | the leg exits 1 at `FAIL: SELFTEST: the named cover: expected minecraft:stone in the transmitter's saved data, got: Found no elements matching mekanismcovers:cover` (`e2e-selftest-named.log`) |
| differential | phase D's **plain** stone cover in the same run writes `"minecraft:stone"` and is consumed | the rule could be too broad; D proves a plain cover still applies |

Transcript (`mekanismcovers-e2e/e2e.log`):

```
== N. a filled cover carrying components of its own is refused on the cable ==
  the cover in hand is named: {"mekanismcovers:cover_block":"minecraft:stone","minecraft:custom_name":'{"text":"Named"}'}
  after the named cover click -> the transmitter wears no cover
  the named cover is refused and stays in hand, while phase D's plain cover wrote minecraft:stone
```

Every earlier phase (A–M) passed again unchanged. The six legs:

| leg | log | result |
|---|---|---|
| main | `e2e.log` | **PASS**, `EXIT:0` (A–N) |
| control (plain build) | `e2e-control.log` | **PASS**, `EXIT:0` |
| control counterfactual | `e2e-control-negative.log` | **FAIL**, `EXIT:1` |
| selftest (replace) | `e2e-selftest.log` | **FAIL**, `EXIT:1` |
| selftest (the fill refusal) | `e2e-selftest-refusal.log` | **FAIL**, `EXIT:1` |
| selftest (the click refusal) | `e2e-selftest-named.log` | **FAIL**, `EXIT:1` |

`check-e2e-logs.py mekanismcovers-e2e --strict` → `logs=6 ok=6 missing-exit=0 bad-exit=0`.

### Three harness fixes this slice needed (the legs found them)

The first two are races in the *scenario*, not in the package, and both were proven by a leg going
red on behaviour the earlier version passed; the third is a hygiene fix that made the world fresh
per run.

1. **F assumed `ctl give` lands in hotbar slot 0.** A cover an earlier phase had picked up can hold
   that slot, and `select 1` then held the leftover instead of the empty cover. `select_item ITEM`
   now finds the hotbar slot that holds the item (`inventory.hotbar`) and selects it.
2. **A drop is not always visible on the first sample.** `total` could read 0 a tick after a click
   because the spawned item had not reached the control client's entity list (and the player's
   pickup is delayed 10 ticks by `cover_drop`). `await_total` gives the reading a bounded 20-tick
   window; a genuinely missing drop still fails, and the failure message prints inventory, floor and
   the item list.
3. **The game's folder is its working directory.** `ctl launch --game …` writes `saves/`,
   options.txt and caches under the *caller's* cwd, so the leg was writing
   `saves/MekCoversE2E` into the campaign root and resuming the previous run's world (the launch
   state showed the last run's player position and held stack). `launch` now `cd`s into the per-run
   scratch root, `stop_game` waits on `$SCRATCH/saves/<world>/session.lock`, and every leg starts a
   fresh world with no Mojang file in the tree.

## 0.2.2 — a stack the fill would destroy is refused (2026-11-23)

**Why this version exists.** Reviewer `NikitaMGrimm` accepted the 0.2.1 dependency declaration and
left two blockers on the 0.2.1 package:

1. **Filling a cover lost data.** `src/support.rs` built the fill from the material stack's **block
   id** alone, so the recipe consumed whatever the grid held and a strip handed back a **fresh**
   stack: a filled shulker box came back empty, a named or enchanted block lost its components.
2. **Credit.** The package names D4rkness_King; the registry page must too.

### The rule (pure, in `runtime::special`)

The recipe keeps a block id, so a stack may only be consumed when the strip can give back what the
fill took. A cell now carries the facts the rule needs, and `special` refuses:

| refused | why | where the fact comes from |
|---|---|---|
| a block item whose block has a block entity (a shulker box, a chest, a furnace) | its state lives in the entity, not in the item's id — an **empty** box would come back too, a filled one loses its contents | `Placed::block_entity`, cached at registry load from `BlockStates::has_block_entity(default_state)`; an unknown state counts as "has one", as `may_cover` already does |
| a stack with any component of its own (contents, `custom_name`, enchantments, damage) | the component is not part of a block id | `ItemStack::components()` / `damage_component()`, host-free |
| a cover stack carrying anything besides its own `cover_block` | filling it drops the extra components; stripping it returns a bare empty cover | the patch's keys minus `mekanismcovers:cover_block` |

`CoverRecipe::matches` is `special(..).is_some()`, so a refusal means **no result and no
consumption** (vanilla only consumes cells for a recipe that matched). This is the reviewer's rule,
enforced before the recipe touches the stack.

The **block-entity** half is upstream's own craft-time check (`!(blockItem.getBlock() instanceof
EntityBlock)`) that 0.2.0/0.2.1 had deferred to the click; the **component** half is the upstream
defect below.

### Red first (verbatim, `sdk-test-red-0.2.2.log`)

The four rules were written before the rule enforced them; the grid cells already carried the facts,
so each test failed on the behaviour, not on a missing name:

```
---- runtime::tests::a_filled_shulker_box_cannot_fill_a_cover stdout ----
assertion `left == right` failed
  left: Some(Fill("minecraft:shulker_box"))
 right: None

---- runtime::tests::a_block_with_a_block_entity_cannot_fill_a_cover stdout ----
assertion `left == right` failed: minecraft:shulker_box has a block entity and cannot be a cover
  left: Some(Fill("minecraft:shulker_box"))
 right: None

---- runtime::tests::a_block_with_components_cannot_fill_a_cover stdout ----
assertion `left == right` failed
  left: Some(Fill("minecraft:stone"))
 right: None

---- runtime::tests::a_cover_with_components_of_its_own_is_refused stdout ----
assertion `left == right` failed: a named empty cover cannot be filled
  left: Some(Fill("minecraft:stone"))
 right: None

test result: FAILED. 14 passed; 4 failed
```

Green after the rule: **18 passed, 0 failed**. The six pre-existing fill/strip tests
(`an_empty_cover_and_a_block_fill_it`, `a_filled_cover_alone_strips_back_to_empty`, the two-cover,
two-block, non-block and strip-beside-a-block cases) pass unchanged, so the refusal is narrow: a
plain stone still fills and a plain filled cover still strips.

### The 0.2.2 ladder

| step | result |
|---|---|
| tests | `cargo test --offline` → **18 passed**, 0 failed (`sdk-test.log`) |
| lints | clippy 0 warnings, `cargo fmt --all --check` clean (`sdk-clippy.log`, `sdk-fmt.log`) |
| build ×2 | **110,944 B**, SHA-256 `ff66815e65f539bee99fe4b1d85d4b6fb9fa65ce695df7b9c78711d2c966b362`, `cmp` identical, 24 entries, no packed lock (`sdk-build.log`) |
| check | `mekanismcovers 0.2.2 (native-mod, format native-1/0a875da…/e59da90…, for 26.3)`, `110944 bytes, SHA-256 ff66815e…b362`, **EXIT 0** (`sdk-check.log`) |
| fits, pin | `0a875da  made for`, EXIT 0 (`sdk-fits-pin.log`) |
| fits, other | `0b14f8a  fits`, EXIT 0 (`sdk-fits-0b14f8a.log`) |
| package gate | `verify-sdk-package.py mekanismcovers` → **1/1** (8 checks) |
| manifest deps | `check-manifest-deps.py mekanismcovers` → `ok declared=['mekanism']`, exit 0 |
| absence proof | `dep-absent.log`, regenerated on 0.2.2: `error: mekanismcovers requires missing mod mekanism (…)`, EXIT 1 |
| data dialect | `check_261_dialect.py` → 2 recipe files, all in the 26.3 dialect (`sdk-dialect.log`) |
| pair build | `tools/build-game.sh` → `Compiling mekanism (1 of 2)` / `Compiling mekanismcovers (2 of 2)`, `native-0a875da-10f8e562a628` (`pair-build-0.2.2.log`) |

The probe-generated `Cargo.lock` is stripped from each build with `zip -q -d … Cargo.lock`, exactly
as in 0.2.1; both stripped archives are byte-identical and the gate's "no packed Cargo.lock" check is
green. **`sdk-build-second.log` (a 0.2.1 artefact) was removed**: one log now carries both 0.2.2
builds and the `cmp`.

### In-game proof (fail-capable), phases K–M

Against the paired build (`mekanism` 0.2.8 + this package), the run adds:

| phase | assertion | how it could fail |
|---|---|---|
| K | an empty cover + a **filled shulker box** (`minecraft:container` = 1 diamond) makes **no result**; after clicking the empty result slot both stacks are still in the grid and the box **still carries its contents** | 0.2.1 filled the cover from the block id and consumed the box |
| K, `SELFTEST=refusal` | the same grid is *claimed* to fill a cover | the leg exits 1 at `FAIL: SELFTEST: expected the filled shulker box to fill a cover, and the recipe refused it` (`e2e-selftest-refusal.log`) |
| L | an empty cover + a **named stone** (`custom_name`) makes no result and consumes nothing | 0.2.1 filled it and the strip returned an unnamed stone |
| L, differential | in the **same table**, an empty cover + a plain stone gives 1 cover and exactly **one** of the two stones is consumed | the table/receipt works, so "no result" is the stack's property, not a broken screen |
| M | sneak + right-click a cable holding the **filled shulker box**: no `mekanismcovers:cover` key, the cable is still there, the box stays in hand | a cover applied from the box (0.2.1 could not even reach this state — the fill made a cover wearing `minecraft:shulker_box`) |

Transcript lines from `mekanismcovers-e2e/e2e.log`:

```
== K. a filled shulker box fills nothing, and nothing is consumed ==
  the shulker box in the grid carries its contents: {"components":"{\"minecraft:container\":[{item:{id:\"minecraft:diamond\"},slot:0}]}","count":1,"item":"minecraft:shulker_box","slot":101}
  fill empty cover + filled shulker box -> no crafting result
  nothing was consumed and the shulker box still carries its contents
== L. a named block is refused the same way, and a plain one still fills ==
  the block in the grid is named: {"components":"{\"minecraft:custom_name\":'{\"text\":\"Named\"}'}","count":1,"item":"minecraft:stone","slot":101}
  fill empty cover + named stone -> no crafting result
  the named stone is untouched
  fill empty cover + plain stone (same table) -> 1 x mekanismcovers:cover
  the plain stone filled a cover and exactly one stone was consumed
== M. a filled shulker box clicked on a cable applies no cover ==
  after the shulker click -> the transmitter wears no cover
  no cover was applied and the shulker box stays in hand
```

Every earlier phase (A–J) passed again unchanged. The five legs:

| leg | log | result |
|---|---|---|
| main | `e2e.log` | **PASS**, `EXIT:0` (A–M) |
| control (plain build) | `e2e-control.log` | **PASS**, `EXIT:0` |
| control counterfactual | `e2e-control-negative.log` | **FAIL**, `EXIT:1` |
| selftest (replace) | `e2e-selftest.log` | **FAIL**, `EXIT:1` |
| selftest (the fill refusal) | `e2e-selftest-refusal.log` | **FAIL**, `EXIT:1` |

`check-e2e-logs.py mekanismcovers-e2e --strict` → `logs=5 ok=5 missing-exit=0 bad-exit=0`.

### Credit (reviewer point 2)

Confirmed in the delivered package: `LICENSE` is the **MPL-2.0** text and `LICENSE-NOTICE.md` names
the original author and repository —

```
- **Author:** D4rkness_King — <https://github.com/lucaargolo/mekanism-covers>
```

— and both are packed (24-entry archive). One fact worth stating: the upstream **jar carries no
`LICENSE` file**; its licence is declared in `META-INF/neoforge.mods.toml` (`license="Mozilla Public
License 2.0"`), so the notice's text ("the licence text kept beside this notice is the MPL-2.0
text") is the correct reading. The notice's status line was stale ("a first publication (0.2.0)")
and now names 0.2.2. The registry entry and its credit are the orchestrator's, not this package's.

No behaviour outside the recipe changed: the attach rule still checks the full-cube/no-block-entity
half at the click (`may_cover`), and its e2e phases (D–I) are untouched.

## 0.2.1 — the required parent, declared (2026-11-23)

**Why this version exists.** Two reviewers refused sibling packages for the same defect
(#1605 `industrialforegoingsouls`, #1663 `industrialization_overdrive`): a package that resolves
another mod's ids declared no `[dependencies]`, and the pinned resolver reads **declared
dependencies**, not block ids or README prose (`horizon/launcher/src/native_mods/dependencies.rs`
at the pin). `ports/tools/check-manifest-deps.py mekanismcovers` found the class here too:

```
mekanismcovers               FAIL declared=-    HARD  uses mekanism in ['code'] with no declaration
```

A cover is worn by `mekanism:basic_universal_cable` and the cover key lives in that transmitter's
own saved data, so Mekanism is a **required** parent, not an optional integration. The declaration
is now in `horizon-mod.toml`:

```toml
[dependencies]
mekanism = { version = ">=0.2.2", reason = "…", url = "https://github.com/AdLf0208/mekanism" }
```

**Why the floor is 0.2.2.** The surface this package calls is the cable's block entity and its
saved data. The first Mekanism package whose cable this port actually ran against in game is
**0.2.2** (`VALIDATION.md`, the 2026-11-21 leg, staged at 12:35); 0.2.0 had no in-game run at all
(its validation gap 1) and 0.2.1 was the review fix. 0.2.3's only change (the chemical tank) leaves
the cable and its saved data byte-identical, and the leg below ran against the current parent,
0.2.8. A lower floor would accept a parent nobody has exercised the cover against.

### Proof (a): with Mekanism absent the loader refuses the package by name

`tools/dep-absent.log`: a native mod set containing only `mekanismcovers` is handed to the
launcher's `native-build` — the pinned resolver, before any mod code is compiled or registered:

```
$ horizon-launcher native-build /tmp/opencode/mekanismcovers-absent-set --instance e2e --trust-native-code --json
error: mekanismcovers requires missing mod mekanism (The covers are worn by Mekanism transmitters and the cover state lives in the transmitter's saved data; this package binds to mekanism:basic_universal_cable and its block entity. https://github.com/AdLf0208/mekanism)
EXIT:1
```

The refusal names both mods, quotes the declaration's own `reason` and `url`, and happens before
compilation, so it is a named refusal, not a registration crash. **Counterfactual:** the same set
with the `[dependencies]` table removed (an ad-hoc copy at `/tmp/opencode/mcprobe`) builds with no
refusal and packs no lock, so the refusal is the declaration's effect.

### Proof (b): with Mekanism present every existing leg still passes

`tools/build-game.sh` stages both source trees and the launcher compiles them together
(`pair-build-0.2.1.log`: `Compiling mekanism (1 of 2)` / `Compiling mekanismcovers (2 of 2)`).
The cover scenario (phases A–J) is unchanged, and the four required runs are green:

| leg | log | result |
|---|---|---|
| main | `mekanismcovers-e2e/e2e.log` | PASS, `EXIT:0` (A–J) |
| control (plain build) | `mekanismcovers-e2e/e2e-control.log` | PASS, `EXIT:0` |
| control counterfactual | `mekanismcovers-e2e/e2e-control-negative.log` | FAIL, `EXIT:1` (as required) |
| selftest | `mekanismcovers-e2e/e2e-selftest.log` | FAIL, `EXIT:1` (as required) |

`check-e2e-logs.py mekanismcovers-e2e --strict` → `logs=4 ok=4 missing-exit=0 bad-exit=0`.

The pair build that ran the legs (`native-0a875da-b55bc848e005`) and the final rebuilt pair
(`native-0a875da-0784a7933142`, after the README edit) produce **byte-identical**
`libmekanismcovers.so` (SHA-256 `d99f825e934237a2ad4ab0b0a5bc0ce555f166516d9a31e06eae65f4a721e9bd`)
and `libmekanism.so` (`676d2f759160abec566b28c7c2f99a53b8128e576ed4d930606af35ad7231bb5`), so the
logs test the delivered source, not an older compile.

### The 0.2.1 ladder

| step | result |
|---|---|
| tests | `cargo test --offline` → **14 passed**, 0 failed (`sdk-test.log`, regenerated for 0.2.1) |
| lints | clippy 0 warnings, `cargo fmt --check` clean (`sdk-clippy.log`, `sdk-fmt.log`) |
| build ×2 | **108,910 B**, SHA-256 `e12b57be0a0465ceca3bbc04f6c86ab602c23e3ebf38e5b14e14447d03fd8942`, `cmp` identical, 24 entries |
| check | `mekanismcovers 0.2.1 (native-mod, format native-1/0a875da…/e59da90…, for 26.3)`, `108910 bytes, SHA-256 e12b57be…8942`, **EXIT 0** (`sdk-check.log`) |
| fits, pin | `0a875da  made for`, EXIT 0 (`sdk-fits-pin.log`) |
| fits, other | `0b14f8a  fits`, EXIT 0 (`sdk-fits-0b14f8a.log`) |
| package gate | `verify-sdk-package.py mekanismcovers` → **1/1** |
| manifest deps | `check-manifest-deps.py mekanismcovers` → `ok declared=['mekanism']`, exit 0 |

**The probe-generated lock.** `cargo horizon-mod build` now runs a probe for a manifest that
declares a dependency, and that probe creates a `Cargo.lock` (8,835 B) which the packer includes.
This package has no *Cargo* registry dependency — the SDK is a path dependency and the launcher
builds against Horizon's own lock — so the delivery strips the probe file with
`zip -q -d … Cargo.lock` after each build. Both stripped builds are byte-identical and the gate's
"no packed Cargo.lock" check is green. Without the declaration the same build packs none.

No behaviour changed: the family table and coverage below are the 0.2.0 ones, and every phase
passed again. Only the manifest, the version strings and two harness fixes changed
(`tools/e2e.sh` now honours `E2E_TMP`; `tools/build-game.sh` falls back to the base Nightly's
prepared 26.3 resources when a prebuilt-base version carries no `.local/`).

## What the mod is

A cover is a cosmetic sleeve for a Mekanism transmitter. Upstream: craft four empty covers
(osmium nuggets + wood dust + glass), use the mod's own `crafting_special_cover` recipe to fill one
with any full block, then right-click a cable, pipe or tube with it — the transmitter wears that
block, a second cover replaces the first and drops it, a wrench strips one, and breaking the
transmitter drops it as a filled cover. The cover is saved on the transmitter (`CoverState`).

## The family table (jar inventory first, then the port)

Every row comes from `unzip -l` of the jar plus its `assets/` and `data/` files, not from the
mod's name. `tested` names the e2e phase in `tools/e2e.sh` that exercises it.

| family (jar) | what the jar has | this port | coverage |
|---|---|---|---|
| item `empty_cover` | `EmptyCoverItem`, tooltip "Empty", shares the cover's name | declared in `data/mekanismcovers/horizon/item/empty_cover.json` (template `paper`), own name `Empty Cover` (deviation 3), tooltip via the item Part | **tested** — e2e A (give/read back), B (crafted 4×), F (strip click) |
| item `cover` | `CoverItem`, `mekanismcovers:cover_block` component, block-name tooltip | same item + a string component `mekanismcovers:cover_block` (id registered in `component_types`) | **tested** — e2e A, C (`held.components` read back = `minecraft:stone`), D/E/F/I/J |
| recipe `mekanismcovers:cover` (shaped → 4 empty covers) | `crafting_shaped`, `c:nuggets/osmium` + `c:dusts/wood` + `c:glass_blocks` | carried shape `#R#/RGR/#R#`; ingredients adapted (deviation 1): `#c:nuggets/iron`, `minecraft:oak_planks`, `#c:glass_blocks` (both `c:` tags declared by this package) | **tested** — e2e B: result 4 × `empty_cover`, all nine cells consumed |
| recipe `mekanismcovers:crafting_special_cover` | `CustomRecipe`: fill / strip with the block returned | registered as a `CraftingRecipeKind` (`crafting_special_cover`) with the same rule in `runtime::special` | **tested** — e2e C (fill), H (fill with a non-cube), J (strip + the block returned), K/L (refusals), L (plain differential) |
| the refusals of a stack the mod would destroy | `CoverRecipe.matches` reads the **block** only (full cube, not an `EntityBlock`); the stack's components are never looked at, and `CoverItem.useOn` never looks at the stack either | the same rule over facts the grid supplies (`runtime::special`: a block-entity block, a stack with components, a cover with extra components → **no plan**) **and on the click** (`runtime::attachable`: a cover carrying anything besides `cover_block` → `InteractionResult::Fail`) | **tested** — e2e K (filled shulker, `SELFTEST=refusal` counterfactual), L (named stone + plain differential), M (the click), N (a named filled cover clicked on a cable, `SELFTEST=named` counterfactual) |
| attach to a transmitter | `CoverItem.useOn` + `TileEntityTransmitterMixin` field | the cover rides the **transmitter's own saved data** under `mekanismcovers:cover` (`/data merge block` path); click through the item Part's `use_on`, a stack carrying more than the block is refused | **tested** — e2e D (key absent → `minecraft:stone` after the click, still there 40 ticks later), E, F, I; N (a named cover writes nothing and stays in hand) |
| replace (old cover drops) | `removeCover(..., true)` before the new state | `runtime::attach` + `level.spawn_item` of a filled cover | **tested** — e2e E, differentially against D (1 → 0 vs 1 → 1) |
| strip with a wrench + sneak | `BlockBaseMixin.useItemOn`, `MekanismUtils.canUseAsWrench` | sneak + right-click with an **empty cover** (deviation 2: the parent port ships no Configurator) | **tested** — e2e F (key gone, the cover dropped, the empty cover kept) |
| drop on removal | `BlockMekanismMixin.onRemove` | `Hooks::block_drops` pushes a filled cover beside the block's own loot | **tested** — e2e I (cover + cable both drop) |
| creative tab entry | `BuildCreativeModeTabContentsEvent` → Building Blocks | own creative tab `mekanismcovers:covers` | registered (a tab is not a behaviour; the items are given directly in e2e A) |
| Jade plugin (`CoverComponentProvider`) | client info panel | **not ported** — Jade is a client-info mod the campaign has not ported; nothing to attach to |
| config (`disableAdvancedCoverRendering`, `enableShaderCompatibleRendering`) | renderer switches | **not ported** — both switch a renderer this pin cannot draw (see the gap below) |
| **cover rendering** (block model over the transmitter, translucency, CTM, Sodium/Embeddium, shader path) | 8 client mixins + `ShaderCoverRendering` | **blocked(no-foreign-block-appearance)** — the missing call is a `block_appearance`/`get_appearance` hook; re-measured at `0a875da` on 2026-11-23 and again at `11cd443` on 2026-12-10, still absent (§0.2.5) |
| **full-block collision shape** while covered | `BlockTransmitterMixin.getRealShape` → `Shapes.block()` | **blocked(no-foreign-block-shape)** — `update_shape` is a *replace* hook that answers only for the mod's own blocks; a Part cannot be attached to another package's block |
| **the cover's light** (`dynamic_light`, `AuxiliaryLightManager`) | `BlockTransmitterMixin.getLightEmission` | **blocked(no-foreign-dynamic-light)** — `light_emission` is asked only for a block the package declares with `dynamic_light: true` |
| **appearance for other mods** (`getAppearance` → the cover state) | `BlockTransmitterMixin.getAppearance` | **blocked(no-get-appearance-hook)** — the pin has no `getAppearance` counterpart |
| clearing fluid logging on attach | `BlockStateHelper.FLUID_LOGGED` | **not ported** — the parent port's cable declares no fluid-logged state to clear |

## Parent surface (ruling 2026-11-21: an add-on needs the parent's *surface*, not its status)

`mekanismcovers` binds to `mekanism`, whose ledger status is `ported` — which is **not** evidence
that the surface this add-on needs exists. Each parent symbol was grepped before the code was
written:

| parent symbol / behaviour the jar needs | present here? | evidence |
|---|---|---|
| a Mekanism **transmitter** block with a block entity | **yes, one**: `mekanism:basic_universal_cable` | `ports/mekanism/src/support.rs:25` (`CABLE`), `:34` (`CABLE_TYPE`), `:118-126` (`block_entity_type(CABLE_TYPE).blocks(&[CABLE_TYPE])` + `block_entity_part`) |
| the transmitter's **saved data**, readable and writable from another package | **yes**: `BlockEntityRef::data` + `merge_data`/`replace_data` (the `/data merge block` path) | SDK `horizon-mod-vocab/src/host/block_entities.rs`; proven in e2e D (`/data get block` reads the key the click wrote) |
| the transmitter's tick **keeps** a foreign key in its compound | **yes**: the cable's Part reads the whole compound and writes it back | `ports/mekanism/src/support.rs:368` (`Tag::Compound(event.entity.nbt.clone())`), `write_state`, e2e D's 40-tick re-read |
| `MekanismItems.CONFIGURATOR` (the wrench) + `MekanismUtils.canUseAsWrench` | **no** — the parent port does not ship the Configurator (its manifest says so) | `ports/mekanism/horizon-mod.toml` description ("Not ported: … the Configurator"); `grep -rn configurator ports/mekanism/src` → nothing |
| `IStateFluidLoggable` / `BlockStateHelper.FLUID_LOGGED` | **no** — the cable declares no fluid-logged property | `ports/mekanism/data/mekanism/horizon/block/basic_universal_cable.json` (template + hardness + shapes only) |
| `TileEntityTransmitter.getModelData`, `COVER_STATE` model property | **no** — no model-data hook, no per-position model override for a foreign block | `surface.json` has no `getAppearance`/model-data hook (re-measured 2026-11-23 at `0a875da`: `appearance`, `get_appearance`, `block_appearance`, `block_model`, `model_override`, `visual_state` all absent; §0.2.4); `bake_model_loader`/`block_render_visibility` are state-global |
| **all other transmitter families** (pipes, tubes, thermodynamic conductors, 21 tiers) | **no** — the parent port ships one cable | `ports/mekanism` registers one transmitter block |

The **core mechanic binds to a surface that exists** (the cable's block entity and its saved
data), so this is not a `mifa`-style stop: the items are not inert — they craft, fill, strip,
attach, replace, drop and refuse, all proven in game. The two halves that need a symbol the pin
does not have (appearance, shape/light) are recorded as `blocked(<symbol>)` rows above, not faked.

## Upstream defects fixed

### The fill keeps a block id, so it destroyed the stack's components (0.2.2)

**Proved from the artefact** (`FINDINGS.md`, "Behaviours extracted" → `CoverRecipe`): upstream's
`matches` asks the **block** two questions — is its default state a full collision cube, and is it
*not* an `EntityBlock` — and never reads the stack. `assemble` builds a fresh cover from the block,
and `getRemainingItems` returns `block.asItem()`'s stack, so whichever components the material
carried (`custom_name`, `lore`, enchantments, a banner pattern, a written book's pages) are gone by
the time the cover is stripped. A filled **shulker box** would also pass the block test in a version
without the `EntityBlock` clause; with it, upstream refuses the box but still loses a named block's
name.

**What this port does instead.** `runtime::special` refuses a material whose block has a block entity
**or** whose stack carries any component, and refuses a cover stack carrying anything besides its own
`cover_block`. No plan means no result and no consumption, so a refused stack stays exactly as it
was in the grid — e2e K/L assert the components are still on the grid stacks after the attempt.

**What a user notices.** A shulker box, a named block or an enchanted block no longer silently
becomes a cover; the crafting table simply shows no result and the item stays put. Plain full blocks
behave exactly as before (e2e L's differential).

Worth an upstream report: yes (a one-line `stack.getComponents().isEmpty()` guard in
`CoverRecipe.matches`), but filing it is the orchestrator's call.

### The click keeps a block id too, so a hand-made cover lost its name (0.2.3)

The same defect has a second point of loss. `CoverItem.useOn` stores the worn block on the
transmitter and consumes the held stack; nothing in upstream reads the stack's components, so a
filled cover renamed in an anvil (or given lore, or enchanted) applies, and the strip returns a
fresh empty cover and `block.asItem()` — the name is gone. Upstream's own fill cannot produce that
stack, which is why the loss needs a hand-made cover to show itself; a player who renames a cover is
enough.

**What this port does instead.** `runtime::attachable` refuses a filled cover whose stack carries
anything besides `cover_block` (the 0.2.2 helper `support::cover_components` reports it), with
`InteractionResult::Fail`: no key is written, the transmitter keeps the cover it wore, and the stack
stays in hand. e2e N asserts the read-back is `Found no elements` while the inventory still holds
the named cover, and phase D in the same run proves a plain cover still applies.

**What a user notices.** A renamed cover no longer silently loses its name on the cable: the click
does nothing and the cover stays in hand, exactly as a torch-filled cover already did (phase H).

Worth an upstream report: yes, the same guard in `CoverItem.useOn`; the orchestrator decides.

## Deviations (each one is a decision, not an omission)

1. **The shaped recipe's ingredients.** Upstream wants `c:nuggets/osmium` and `c:dusts/wood`. This
   pack has **no osmium at all** (the parent port's item set is five blocks and three dusts), and
   no wood dust; a recipe naming an empty tag can never craft. Following the parent port's own
   precedent ("vanilla stand-ins … recorded in the description as a deviation"), the port keeps the
   shape and the 4:1 yield and uses `#c:nuggets/iron` (declared here with `minecraft:iron_nugget`),
   `minecraft:oak_planks` and `#c:glass_blocks` (declared here with glass and tinted glass). A user
   notices cheaper ingredients, not a different recipe.
2. **The strip gesture.** Upstream needs a Mekanism Configurator in wrench mode + sneak. The parent
   port has no Configurator, so the strip is **sneak + right-click with an empty cover** — the
   mod's own item, discoverable, and it consumes nothing (a strip should not cost a cover). The
   wrench path is `blocked(no-parent-wrench)`.
3. **`empty_cover`'s name.** Upstream makes both items share the cover's description id ("Cover",
   distinguished by the "Empty" tooltip). This port names the empty one "Empty Cover" and keeps
   the tooltip line; a shared id is not expressible for two separate item declarations.
4. **The full-cube condition is checked when the cover is put on**, not when it is crafted:
   `CraftingRecipeKind` has no host, so a block's collision shape cannot be resolved at craft time.
   A cover filled with a torch (e2e H) is refused on the transmitter and stays in hand — nothing is
   lost, and the rule is still enforced where it matters. (The **block-entity** condition needs no
   host — `BlockStates::has_block_entity` is a registry fact cached at load — so since 0.2.2 it is
   refused at craft time, as upstream does, together with the component rule.)
5. **The block id, not a serialised block state.** Upstream saves
   `BlockStateParser.serialize(stateForPlacement(...))`; the pin has no `state_for_placement` for a
   block another package declares, so a cover names its **block** and the transmitter's saved data
   holds that id. A directional cover (a log, a stair) therefore wears the block's default state
   rather than the clicked one — invisible today (nothing draws it) and recorded for the appearance
   slice.

## Where the cover lives (the integration contract)

The cover is stored in the **transmitter's own saved data**, key `mekanismcovers:cover`, value a
block id string:

* `use_on` reads it with `BlockEntityRef::data`, writes it with `merge_data` (attach) or
  `replace_data` (strip) — the transactional `/data merge block` path, which marks the chunk and
  sends clients the update.
* The parent cable's tick reads the whole compound and writes it back (`support.rs:368`), so the
  key survives every tick; the e2e re-reads it 40 ticks after the click.
* `block_drops` reads the same key through `LevelHost::block_entity_data` (that hook gets a
  `LevelHost`, not a `Host`, and the two do not upcast).

This is a **world-state interop contract** on a key name, exactly as `ARCHITECTURE.md` §3 allows
for add-ons ("re-implemented in the child crate using the parent port as the pattern"); no Rust
symbol of the parent is referenced.

The 0.2.0 leg ran against the parent port as staged at 12:35 on 2026-11-21 (`mekanism` 0.2.2
sources). The parent moved to 0.2.3 while this port was being verified (another agent's
chemical-tank slice); `diff` of the two trees shows the change touches
`is_chemical_tank`/`chemical_readout`/`chemical_insert` and rustfmt only — `CABLE`, `CABLE_TYPE`,
the cable's Part and its `write_state` are byte-identical, so the contract is unaffected. The
0.2.1 leg (`tools/build-game.sh`, 2026-11-23) ran against the current parent, **0.2.8**, and every
phase passed. Re-run `tools/build-game.sh` before the next slice and the leg picks the current
parent up.

## What a user can do today

Craft covers, fill one with stone/glass/any full block, right-click a Mekanism cable and the cable
*carries* that cover (visible in `/data get block`), replace it, strip it with sneak + empty cover,
and break the cable to get the cover back. A stack a cover cannot keep — a named block in the fill,
a named cover on the cable — is refused with the stack untouched (0.2.2/0.2.3). **Nothing draws the
cover yet** — that is the one blocked family, and the report says so rather than pretending;
re-checked at `0a875da` on 2026-11-23 and at `11cd443` on 2026-12-10, the pin has no
`block_appearance`/`get_appearance` hook.

## Verification — the 0.2.0 first port (evidence in `ports/_shared/evidence/mekanismcovers/`; 0.2.1–0.2.3 above)

| step | command | result |
|---|---|---|
| red | `cargo test` before the rules existed | **EXIT 101**, 49 errors naming `special`, `attach`, `is_transmitter`, `Cell`, `Plan`, `Tip` (`tdd-red.log`) |
| unit | `cargo test --offline` | **14 passed**, 0 failed (`sdk-test.log`) |
| clippy | `cargo clippy --all-targets -- -D warnings` | **0 warnings**, exit 0 (`sdk-clippy.log`) |
| fmt | `cargo fmt -- --check` | exit 0 (`sdk-fmt.log`) |
| build ×2 | `rm -f Cargo.lock && cargo horizon-mod build` twice | 105,498 B, SHA-256 `2cf0fa6f…eade`, `cmp` identical (`sdk-build.log`, `sdk-build-second.log`) |
| check | `cargo horizon-mod check mekanismcovers.hmod` | `0.2.0 (native-mod, format native-1/0a875da…/e59da90…, for 26.3)`, **EXIT 0** (`sdk-check.log`) |
| fits, pin | `cargo horizon-mod fits … --build 0a875da` | `0a875da  made for`, EXIT 0 (`sdk-fits-pin.log`) |
| fits, other | `cargo horizon-mod fits … --build 0b14f8a` | `0b14f8a  fits`, EXIT 0 (`sdk-fits-0b14f8a.log`) |
| data dialect | `python3 ports/tools/check_261_dialect.py mekanismcovers.hmod` | 2 recipe files, every one in the 26.3 dialect |
| e2e | `tools/e2e.sh` on the paired build | **PASS**, `EXIT:0` (`-e2e/e2e.log`) |
| e2e control | the same Nightly without either package | **PASS** with "the item is unknown", `EXIT:0` (`-e2e/e2e-control.log`) |
| e2e control, counterfactual | `NEGATIVE=1 CONTROL=1` | **FAIL**, `EXIT:1` (`-e2e/e2e-control-negative.log`) |
| e2e selftest | `SELFTEST=1` | **FAIL**, `EXIT:1` (`-e2e/e2e-selftest.log`) |

## Traps this port hit (worth knowing before the next add-on)

* `Cell::Block(..)` in the pure module made `fits --build 0b14f8a` **false-fail** ("the type `Block`
  can no longer be built with a literal"). The analyzer reads the variant as a `mod_api::Block`
  construction; renaming it `Cell::Places(..)` fixed it. Same family as the brief's trap 4, and it
  fires on an *enum variant*, not only on a local type.
* A recipe in the 1.21.1 ingredient dialect (`{"item": …}` / `{"tag": …}`) **loads as invalid** and
  the crafting table silently has no result: `recipes: invalid ingredient (unresolved tag or
  malformed input)` in the game log. `check_261_dialect.py` catches it before the run.
* A **creative** hand consumes nothing (`ItemPlace::extract` on a creative player's hand gives
  without losing any, vanilla's rule), so "the cover is consumed" can only be asserted in survival;
  the world phases switch with `gamemode survival @s` and give a pickaxe for the break.
* A drop lands **inside pickup range** of the player who made it, so a bare `ground` count proves
  nothing: the assertions use inventory + floor (`total`), and the two attach phases are compared
  differentially (first attach 1 → 0, replace 1 → 1).
* `ctl give` fills the **first free hotbar slot**, not always slot 0: a cover an earlier phase
  picked up can hold slot 0, and `select 1` then holds the leftover (this made phase F read a
  filled cover in the 0.2.3 run). `select_item ITEM` selects the slot that holds the item
  (`inventory.hotbar`); `item replace … hotbar.0` is the other way to be sure.
* A drop a click spawns can be **invisible on the first sample** (the entity list syncs a tick
  later, and `cover_drop`'s pickup delay is 10 ticks), so `total` read 0 right after a replace
  (phase E). `await_total ITEM WANT` gives it a bounded 20-tick window; a genuinely missing drop
  still fails, with inventory, floor and the item list in the message.
* The game's folder is the **cwd of the `ctl launch` caller**: with `--game PATH` it writes
  `saves/` there, not under `HORIZON_HOME` (only a launcher-installed version keeps saves in the
  game home). Launching from the campaign root left `saves/MekCoversE2E` in the tree and resumed
  the previous run's world; `launch` now runs from the per-run scratch dir.
* `--headless` hangs `ctl screen`/`menu`; the recipe phases need `--offscreen`.
* `ctl give` takes an **item id only**; a stack with components needs
  `ctl command "item replace entity @s hotbar.N with minecraft:stone[minecraft:custom_name='{\"text\":\"Named\"}'] 1"`
  (and a shulker box's contents are `minecraft:container=[{slot:0b,item:{id:"minecraft:diamond",count:1}}]`).
  `ctl screen`'s `slots[].components` is the SNBT that proves the stack still carries them — assert it
  before and after the refused craft, or the refusal proof is vacuous.
* The parent's cable needs a **pickaxe** to drop (`requires_tool: true` in its content), so the
  break phase selects a diamond pickaxe — and `open_table` clears the inventory, so the pickaxe is
  given after the last table phase.

## Next slice

The mechanical and content families have no workable gap left at this pin; the appearance family was
re-checked at `0a875da` on 2026-11-23 and again at `11cd443` on 2026-12-10 and is still
`blocked(block_appearance)` (§0.2.5), so there is nothing to implement in this mod until the pin (or
the parent port) grows the symbol. The next slice is therefore a **re-check at the next pin that
moves**, not new code — the campaign's rule for every `blocked(<why>)` row ("a pin delta is often
exactly the missing hook"). The parent surface to re-grep first is the same one: a per-position
appearance/model hook answering for `mekanism:basic_universal_cable` (or a parent-port surface that
publishes the cover's worn block state for rendering).

**Slice: `block_appearance` for the cover, at the first pin that ships it.** The gap line is the
family table's `blocked(no-foreign-block-appearance)` row (`blocked(no-foreign-block-shape)` and
`blocked(no-foreign-dynamic-light)` are its siblings and were re-measured in the same run). It fits
the **`machines`** tier because the cover *is* the transmitter's appearance for a block the parent
port owns; nothing else in the mod is left.

The first step of that slice is the same measurement (`cargo horizon-mod hooks appearance`, plus
`shape`/`light_emission` and a `surface.json` grep). If the family is still absent, the slice is the
re-check again and the row keeps its symbol. If it is present, the port answers the worn block's
state for the cable at `pos`, and the in-game assertion is the **screenshot pair**:

* `--offscreen` + `ctl screenshot` of the cable at `12,64,8` after phase D's stone cover, showing the
  cover texture;
* `ctl key shift down` + `ctl interact` with an empty cover (the 0.2.2 strip), then the same sample
  showing the cable's own texture;
* the counterfactual is the **bare cable in both frames** the current 0.2.4 build produces — the pair
  is only evidence once the two frames differ, asserted by a pixel sample of the cover texture, and
  the 0.2.4 package is the "before" run that must stay bare.

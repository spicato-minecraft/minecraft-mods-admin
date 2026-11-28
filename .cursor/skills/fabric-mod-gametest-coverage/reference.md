# GameTest coverage reference

## Branch check

From the mod repo:

```bash
git branch --show-current
git status -sb
```

Read `minecraft_version` from `gradle.properties`.

| Checkout | Result |
|----------|--------|
| `26.1` and `minecraft_version=26.1` | Appropriate (version branch) |
| `26.1/merchant-gui` and `minecraft_version=26.1` | Appropriate (feature branch) |
| `main`, `1.21.11` while properties say `26.1`, detached HEAD | Stop |

## Inventory row

| Field | Content |
|-------|---------|
| Behavior | Player-visible outcome, one sentence |
| Source | README section, mixin class, or config key |
| Prover | Unit test, server GameTest, client GameTest, or mixin-apply sweep |
| Existing test | Path, or none |
| Breaks when | The change that must turn the prover red |

## Calibration

Villager Self Defense on 26.1, merchant gear drawer. Two failures, two provers:

| Failure | When it throws | Prover that goes red |
|---------|----------------|----------------------|
| `MerchantScreen.renderLabels` renamed to `extractLabels` | Class load, mixin apply | Client mixin-apply sweep that loads `MerchantScreen` |
| `imageWidth` is final; gear drawer assigns it from `init` | Trade screen `init` runs | Client GameTest that opens the trade menu |
| Title centering still uses vanilla width 276 after the GUI is widened | Wrong return value, no throw | Unit test of the width function. A crash-only client test stays green |

Opening the trade menu and asserting `imageWidth` is at least `VillagerGearDrawerLayout.minImageWidthForMerchantGui` locks the widen. It does not lock the title number. The sweep does not lock the widen.

## Client GameTests

Loom creates the client gametest source set only when:

```gradle
fabricApi {
    configureTests {
        createSourceSet = true
        modId = "{mod_id}_test"
        enableGameTests = true
        enableClientGameTests = true
        eula = true
    }
}
```

Register tests on the `fabric-client-gametest` entrypoint. The class implements `net.fabricmc.fabric.api.client.gametest.v1.FabricClientGameTest` and runs in `runTest(ClientGameTestContext)`.

Useful context calls: `worldBuilder()` to join a world, `waitForScreen`, `computeOnClient` / `runOnClient` for assertions on the client thread, `waitTick` after an action that needs a packet.

Gradle task: `runClientGameTest`. It is not part of `build` or `runGameTest`. The client opens a window; CI needs a virtual display (`xvfb-run` on Ubuntu). The mod's Java toolchain version applies (25 for current 26.1 mods).

Server GameTests stay in `src/gametest` and run with `runGameTest`. They never load client screens.

## Mixin-apply sweep

One client GameTest loads every class named as a target in client mixin configs (`Class.forName` on the client thread). One server GameTest or unit-test classpath load does the same for common mixin configs, when that classpath applies those mixins.

A missing method fails at transform time. That is the whole assertion. Do not duplicate this with a per-mixin "did not crash" test.

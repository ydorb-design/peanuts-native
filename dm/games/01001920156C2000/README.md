# The Legend of Heroes: Trails from Zero (`01001920156C2000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update v458752 over the base game, SDK 22.2.8. Direct3D 11 through DXVK 1.9.1 (dxvk-native, linked into `main`) on Vulkan. Modules `main`, `subsdk2` (NintendoSDK_movie) and `sdk`.

## Status

Plays on Android on Turnip and on Qualcomm's own driver: <!-- FILL: what was played on each driver, e.g. "a new game into Crossbell, walking the city and N battles" --> with sound and no crash. Needs the guest Vulkan change in #<!-- FILL: engine PR -->.

| Run (AYN Thor, <!-- FILL: date -->, this branch's head) | Length by the frame-time lines | Frame time | Game speed | Memory peak (total PSS) |
|---|---|---|---|---|
| Turnip 27.0.0-R2 | <!-- FILL --> | <!-- FILL: p50, p95, longest (and what the longest was: a load or a movie) --> | <!-- FILL: 10 game seconds take N s --> | <!-- FILL: MB, where --> |
| System driver | <!-- FILL --> | <!-- FILL --> | <!-- FILL --> | <!-- FILL --> |

## Tested on

- AYN Thor: Snapdragon 8 Gen 2 (Adreno 740), Android 13.
- Drivers: Turnip 27.0.0-R2 <!-- FILL: Mesa version from the log --> and the system driver (Qualcomm Adreno Vulkan Driver, build 69e13475cb).
- The Peanuts test app (`dev.nxnative.android.peanutstest`) built from this branch; base and update <!-- FILL: imported and prepared in the app / pack built on Linux -->.

## Builds

| Module | Build ID |
|---|---|
| `main` | `98e40ed2f1636e1012850145fda41100` |
| `subsdk2` (NintendoSDK_movie) | `f8d104d0506dd81b8ded236fe0f9e9f2` |
| `sdk` | `7c061c742df3aab3f0d5522ea5cb89a2` |

## What it needs

| Setting | Where | Why |
|---|---|---|
| `guest_vulkan` | `game.tsv` | `main` imports only `vkGetInstanceProcAddr` and looks up the rest through it; DXVK makes its SPIR-V at run time from the DXBC in `pcshader/`, so the pack needs no shader library |
| `modules main subsdk2 sdk` | `game.tsv` | `subsdk0` and `subsdk1` (NVIDIA's Vulkan and OpenGL drivers) are not loaded |
| `mem_reserve 0x140000000`, `mem_alias 0x50000000`, `app_pool 0xCD500000` | `game.tsv` | the game asks for a 0xC9400000 (3.15 GB) heap; this leaves a 3.25 GB heap region. With the survey's 4.375 GB alias region `SetHeapSize` failed and the game aborted in `nninitStartup` (`main+0x1fe8dc`) |
| `sys_resource 0x1000000` | `game.tsv` | the NPDM's 16 MB of system resource |

## Found on this game

- The game makes two Vulkan devices; it needs #<!-- FILL: engine PR --> (the guest Vulkan path kept only the last device's physical device).

## Open

<!-- FILL: what was not checked, if anything -->
- The first swapchain (present mode 1, MAILBOX) has 5 Android images for the guest's 4 (`[RED]`); the game then makes another with 4.
- Not run on the Mac or an iPhone. No dual-screen companion.

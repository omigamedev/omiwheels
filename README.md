# OmiWheels: a SolidCraft plugin (in development)

Wheels and tracks to 3D print: rims, tires printed in TPU or cast in a mold, hex hubs, and tank tracks with sprockets, idlers and road wheels.

**Nothing to install yet.** OmiWheels is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiWheels issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomiwheels) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `rim` | Rims by class, 1/28 to 1/8: spokes or dish, beadlock rings, hex or pin drive |
| `tire` | Tires with tread, printed in TPU or cast in a mold, with inserts |
| `hub` | Hex hubs (7 to 24 mm) and wheel adaptors |
| `track` | Tank tracks: links, drive sprockets, idlers, road wheels and tensioners |
| `edit` | Reopens the form of any OmiWheels part, to change it |

Every part is a component you can move, copy and join. Each prints without supports in the
orientation it marks, and takes its fits from the printer profile and its size from the scale
(`omi_scale`), design parameters that every Omi plugin shares. The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiWheels' code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiWheels' own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omiwheels
cd omiwheels
./build.sh          # builds omiwheels-<version>.zip from core/, once omicore has OmiWheels
```

## License

[MIT](LICENSE).

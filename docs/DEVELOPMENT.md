# Developer notes

Paths and commands below are from the repository root.

## Layout

| Path | |
|---|---|
| `apps/jap_sysmon` | iDrive Monitor (Node 8, the iDrive's own app runtime) |
| `kit/` | the idrive7-apps app kit, trimmed to what iDrive Monitor uses |
| `tools/jap-wireproxy` | the wireproxy tool: manifest, unit, supervisor, `jap-runas`, build script, tests |
| `tools/jap-node22` | the Node.js 22 tool: manifest, build script (downloads and checks the pinned build) |
| `release/` | makes the Store release (`catalog.json` and the artifacts) |

## Build and test on a computer

```sh
node kit/tools/test_runtime.js && node kit/tools/test_life.js && node kit/tools/test_sysmon.js
```

The tests need a current Node (18 or newer). The app itself runs on the head unit's Node 8. The wireproxy tool's
supervisor has its own tests (`sh tools/jap-wireproxy/test/run.sh`, any Node; see its README).

A release needs an `oap-sdk` folder extracted from a BMW app you own (`node kit/tools/extract_sdk.js
<javascript/app.js of a BMW app>`, which writes `./oap-sdk`; never commit it). It also needs Docker (on a Mac:
colima, with `TMPDIR` outside `/var/folders`) and a checkout of the MGU Store for its packer:

```sh
export MGU_STORE=<a clone of the MGU Store>
python3 kit/tools/build.py jap_sysmon        # dist/jap_sysmon@<version>.tgz
sh tools/jap-node22/build.sh                 # dist/jap-node22@<version>.tgz
sh tools/jap-wireproxy/build.sh              # dist/jap-wireproxy@<version>.tgz
sh release/release.sh                        # dist/release/: catalog.json + artifacts (no oap-sdk)
```

## Releasing

Make a GitHub release named `catalog` (tag `catalog`) and upload every file of `dist/release/`: `catalog.json`,
the three `.tgz` artifacts and `jap_sysmon.png`. The Store reads `catalog.json` from that release and checks every
download against its size and sha256. For a new version, run `release/release.sh` again and replace the release's
files. No binary is committed to this repository.

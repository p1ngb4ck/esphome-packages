# esphome-packages

The package repository of [P4NOS](https://p4nos.vmzone.de), a firmware for ESP32-P4 touch panels (alpha). The panels load their apps, drivers and services
from here.

**You do not have to download anything.** The installer adds this repository to your panel, and the app **Packages** on the panel shows what it offers.
How packages work: [Packages and stores](https://p4nos.vmzone.de/docs/packages.html).

If the repository is missing on your panel, add it under **Packages > Repositories**:

| Field | Value |
|---|---|
| Name | `esphome-packages` |
| Address | `https://raw.githubusercontent.com/p1ngb4ck/esphome-packages/main` |

## Why there are several folders

Packages belong to one firmware build. Every build has its own firmware id, and each folder here is named after one. A panel only looks into the folder
with the id of its firmware; you find that id on the panel under **Settings > System > Updates**. Packages of another build do not work, so copying them
over does not help.

| File | Content |
|---|---|
| `<firmware id>/*.ipk` | the packages of this build |
| `<firmware id>/Packages`, `Packages.gz` | the list of them: name, size, SHA-256, dependencies |
| `<firmware id>/Packages.sig` | the signature of the list |
| `index.json` | every build in this repository: id, device, date, packages |
| `updates.json` | the builds with their firmware images, read by the panel's update search |
| `signing.pub` | the public key for the signatures |

Folders of old test builds are removed after a while.

## Where the packages come from

They are built together with the firmware, never one by one:

- Configuration and finished firmware: [esp32-op4kos](https://github.com/p1ngb4ck/esp32-op4kos)
- Source code: [esphome](https://github.com/p1ngb4ck/esphome), branch `dev`
- All repositories at a glance: [Repositories](https://p4nos.vmzone.de/docs/repositories.html)

Everything in this repository is written by the build. Please do not open pull requests with packages here. To offer packages of your own, build your
own firmware and make your own package repository: [Build, publish, install](https://p4nos.vmzone.de/docs/publish.html).

## Bugs

A package does not work? Open an issue in [P4NOS](https://github.com/p1ngb4ck/P4NOS/issues).
[Troubleshooting](https://p4nos.vmzone.de/docs/troubleshooting.html#report) says what helps us most.

## License

- Our own code in the packages: MIT, see [LICENSE](LICENSE).
- The packages also contain ESPHome, whose C++ code is under the GPLv3, and other third-party code. Each part keeps its own license;
  [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md) lists them. Some emulator cores do not allow commercial use.

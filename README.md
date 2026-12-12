# EmberOS

**EmberOS** is an independent headless server operating system in the [LevitateOS](https://github.com/LevitateOS/LevitateOS) family. Its userland is built from Rocky Linux 10 RPM packages, paired with a pinned Linux LTS kernel, **Recipe** for software, **recab** (A/B) or **recupdate** (mutable) for system updates, and **recweb** as its web console.

> EmberOS is an independent operating system built from Rocky Linux 10 RPM packages. Rocky Linux's repositories are our parts supplier; we do not ship `dnf`, PackageKit, or Rocky's installer, kernel, or update channels.

## Profile

| Aspect | Value |
| --- | --- |
| Variant ID | `ember` (`ID=emberos`) |
| Userland packages | Rocky Linux 10 RPMs (`glibc`, `systemd`, `sudo`) |
| Kernel | Pinned Linux LTS line (built from kernel.org source) |
| Desktop | None (`REC_DESKTOP=none`, headless server) |
| Software | [Recipe](https://github.com/LevitateOS/recipe) (built and run in isolated Ginux domains) |
| System updates | [recab](https://github.com/LevitateOS/recab) on A/B installs; [recupdate](https://github.com/LevitateOS/recupdate) on mutable installs |
| Web console | [recweb](https://github.com/LevitateOS/recweb) — bespoke server console built for Recipe and recab (no `dnf`) |
| Brand identity | Satin red (`#6D282E`) on warm ink-and-paper (`#F2EEE4` / `#1E1314`), sculpted ember mark |

## How A/B works on EmberOS

On an A/B installation, `recab` enforces one simple contract:

- The **booted root is locked**.
- The **other root is completely unlocked**, and system changes (including Recipe system installs) go there.
- Booting into the other root reverses which root is locked and which is unlocked.
- If a changed root fails to boot, the machine returns to the last working boot.
- A standalone action — **Make the other root a copy of the booted root** — resets the unlocked root from the running system whenever you want a clean slate.

Single-root **mutable** installations omit `recab` and update in place through `recupdate`.

## Where development lives

EmberOS is built and maintained in the [LevitateOS superproject](https://github.com/LevitateOS/LevitateOS) under `distro/variants/ember/`:

- Variant contract & palette: [`distro/variants/ember/distro.toml`](https://github.com/LevitateOS/LevitateOS/blob/master/distro/variants/ember/distro.toml)
- LTS kernel config: [`distro/variants/ember/kconfig`](https://github.com/LevitateOS/LevitateOS/blob/master/distro/variants/ember/kconfig)
- Branding marks: [`distro/variants/ember/branding/`](https://github.com/LevitateOS/LevitateOS/tree/master/distro/variants/ember/branding)
- Web console: [LevitateOS/recweb](https://github.com/LevitateOS/recweb)

## Licence

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

# bmw-nftables
Modular nftables configuration for setting up machines, packaged for Arch Linux (AUR) and Debian.

## Installation

### Arch Linux
Install `bmw-nftables` from the AUR.

### Debian
Download the `.deb` from the [releases page](https://github.com/borismw/bmw-nftables/releases) and run:

```sh
sudo apt install ./bmw-nftables_X.Y.Z-1_all.deb
```

## Layout

| Path | Purpose |
|---|---|
| `/usr/share/bmw-nftables/core.rules` | Base tables (`bmw_firewall`, `bmw_nat`, `bmw_filter`), sets and hook chains, always loaded |
| `/usr/share/bmw-nftables/modules/` | Modules shipped with the package |
| `/etc/bmw-nftables/main.rules` | Entry point, included from `/etc/nftables.conf` |
| `/etc/bmw-nftables/variables.rules` | Host specific values such as interface names |
| `/etc/bmw-nftables/modules-available/` | Your own modules; a file with the same name as a shipped module replaces it |
| `/etc/bmw-nftables/enabled/` | Links to the enabled modules, managed by `nftmod` |
| `/usr/sbin/nftmod` (Arch: `/usr/bin/nftmod`) | Module management, see `man nftmod` |

## Activate
Installing the package does not change the running firewall.

1. Adjust `/etc/bmw-nftables/variables.rules` to the host.
2. Add `include "/etc/bmw-nftables/main.rules"` to `/etc/nftables.conf`, see
   `/usr/share/doc/bmw-nftables/nftables.conf.example`. The default `/etc/nftables.conf`
   of Arch and Debian starts with `flush ruleset`, which also removes rules of other tools
   (Docker, Podman, libvirt, VPN clients, ...).
3. Enable modules and apply:

```sh
sudo nftmod list
sudo nftmod enable icmp ssh dhcp
sudo nftmod apply      # rolls back after 30s unless confirmed
sudo systemctl enable --now nftables
```

`nftmod enable`/`disable` check the ruleset with `nft -c` and revert on errors, but never
touch the running firewall. Only `nftmod apply` does.

## Development
- `make lint`: lint packaging scripts and `nftmod`
- `make release`: build the reproducible source tarball in `build/`
- `make deb`: build the `.deb` in `build/deb/` (needs `debhelper`, `devscripts`)

The file layout of the packages is defined in `package/archlinux/PKGBUILD` (`package()`) and
`package/debian/debian/{install,dirs,manpages}`.

## Release
1. Tag `main`: `git tag vX.Y.Z && git push origin vX.Y.Z`.
2. The `release` workflow builds the tarball and `.deb`, creates a draft release and opens a bump PR (PKGBUILD + `debian/changelog`).
3. Download the CI-built tarball, sign it (`gpg --detach-sign bmw-nftables-vX.Y.Z-sources.tar.gz`), upload the `.sig` to the draft and publish the release.
4. Merge the bump PR, then publish to the AUR.

# Ikarus Server PMG

Ikarus Scan Server installer and scan test script for a Proxmox Mail Gateway integration. Requires an Ikarus Scan Server license.

## Install

On amd64 Debian or Ubuntu, run the installer to fetch the package from [fx.ikarus.at/scan.server](https://fx.ikarus.at/scan.server/):

```sh
sudo sh install/debian_based.sh
```

`script/run.sh` tests the `http://<host>/virusscan` endpoint. See the [Proxmox admin guide](https://pmg.proxmox.com/pmg-docs/pmg-admin-guide.html#pmgconfig_custom_check) for the custom check interface.

## Environments tested in 2021

### Working

- Ubuntu 20.04 (Desktop) [VirtualBox]
- Debian 10 (Server) [VirtualBox]

### License import failed

- Ubuntu 20.04 [Docker]
- `debian:stable` [Docker]

# Ikarus Server PMG

Custom check scripts for connecting Proxmox Mail Gateway to Ikarus Scan Server.
Requires an Ikarus Scan Server license.

## Install

Run the install script on Debian or Ubuntu; it downloads and installs the current package from [fx.ikarus.at/scan.server](https://fx.ikarus.at/scan.server/):

```sh
sudo sh install/debian_based.sh
```

The custom check scripts are in `script/`. The interface they implement is described in the [Proxmox admin guide](https://pmg.proxmox.com/pmg-docs/pmg-admin-guide.html#pmgconfig_custom_check).

## Use

Scan endpoint: `http://<host>/virusscan`.

## Tested environments

### Working

- Ubuntu 20.04 (Desktop) [VirtualBox]
- Debian 10 (Server) [VirtualBox]

### License import failed

- Ubuntu 20.04 [Docker]
- `debian:stable` [Docker]

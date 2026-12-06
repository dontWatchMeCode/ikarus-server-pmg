# Ikarus Server PMG

Proxmox Mail Gateway Custom Check Interface for the Ikarus Server. (license is required)

## Install

Run the install script on Debian or Ubuntu; it downloads and installs the current package from [fx.ikarus.at/scan.server](https://fx.ikarus.at/scan.server/):

```sh
sudo sh install/debian_based.sh
```

> ikarus-scanserver-1.7.2_amd64.deb [download](https://fx.ikarus.at/scan.server/)

The custom check scripts are in `script/`. The interface they implement is described in the [Proxmox admin guide](https://pmg.proxmox.com/pmg-docs/pmg-admin-guide.html#pmgconfig_custom_check).

## Use

`http://IP:80/virusscan`

## Tested environments

### Working

- Ubuntu 20.04 (Desktop) [VirtualBox]
- Debian 10 (Server) [VirtualBox]

### Failed

- ubuntu:2004 [Docker]
- debian:stable [Docker]

```bash
[18.08.2021 13:31:24] Remote-Manager[127.0.0.1]: ImportLicense 127.0.0.1: Unexpected initial response ''
Error: Could not import license file
```

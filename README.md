# i.MX95 FRDM Pro Gadget Snap

This repository contains the Ubuntu Core gadget snap for the i.MX95 FRDM Pro Development Board

## Gadget Snaps

Gadget snaps are a special type of snaps that contain device specific support
code and data. You can read more about them in the snapd wiki
https://github.com/snapcore/snapd/wiki/Gadget-snap

## What makes the gadget the board's

The gadget of each board is a branch of this repository, on top of the
gadget of the i.MX8M Mini EVK. What is the board's:

- `board/board.conf`: the TF-A, OP-TEE, U-Boot and imx-mkimage settings of
  the board, which the parts of `snap/snapcraft.yaml` take
- `board/u-boot.config`: the board's U-Boot settings, on top of NXP's
  defconfig of the board and Ubuntu Core's
- `board/u-boot.env`: the boot env of the board, the board's variables and
  how Ubuntu Core boots
- `gadget.yaml`, this README and the name in `snap/snapcraft.yaml`

How Ubuntu Core boots, the same for every board, is in `u-boot/`: the U-Boot
config (`ubuntu-core.config`), the boot env (`ubuntu-core.env`) and what goes
in U-Boot's device tree (`ubuntu-core.dtsi`). The U-Boot tree, branch
`lf_v2026.04-uc`, carries no config or env of its own. The u-boot part fails
the build when a line of either config does not make it to U-Boot's final
config, and fills in the partitions the env boots from and where the env is
stored from `gadget.yaml`.

See [docs/production.md](docs/production.md) for what changes for a
production device.

## Building

To build the gadget snap locally please use `snapcraft`.

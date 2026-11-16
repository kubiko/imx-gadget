# From development to production: secure boot, U-Boot, OP-TEE and the FDE TA

How this gadget signs the boot image and builds U-Boot, OP-TEE and the FDE TA
for a development board, what each setting exercises, and what changes for a
production device. The steps any Ubuntu Core device takes, whatever its
platform (the model, the boot gate, the initrd, recovery), are in
`docs/production.md` of core-base.

The guide is shared by every board branch and by both gadget flavours:

| | Classic gadget, `26/<board>` | A/B gadget, `26/<board>-ab` |
|---|---|---|
| Disk layout | one system: ubuntu-seed, ubuntu-boot, ubuntu-save, ubuntu-data | A/B slots for system and apps, version flavour `-ab` |
| FDE TA | v1 (`optee-uc-fde`, branch `add-rsa`) | v2: sealed to a measured boot, retired by a counter in RPMB (branch `ta-v2`) |
| OP-TEE storage | REE FS, the RPMB FS is not built | REE FS and the RPMB FS, see [OP-TEE on the A/B gadget](#op-tee-and-the-fde-ta-v2-on-the-ab-gadget) |
| Secure boot, U-Boot | per SoC, [below](#the-socs) | the same as the classic gadget |

Sections and steps marked **(A/B)** apply to the A/B gadget only. They are
kept here so that a classic device can move to the A/B gadget later, see
[Moving a classic device to the A/B gadget](#moving-a-classic-device-to-the-ab-gadget).
Everything else, signing `imx-boot.bin`, closing the part, the production keys
and a U-Boot that verifies the FIT and cannot be interrupted, applies to both.

This gadget is a development build for a board that is not closed. It
assumes:

- the board is open: `imx-boot.bin` is signed for HAB (i.MX 8M) or AHAB
  (i.MX 9) with public test keys, but nothing enforces the signature (see
  [Secure boot](#secure-boot-signing-imx-bootbin)), so U-Boot, the FIT and the
  measurements are not trusted, and the HUK is not to be relied on (on i.MX 8M
  the CAAM uses its non-secure master key, so it is not secret);
- every key comes from `dev-keys` (the `dev-pub-keys` part), whose private
  keys are public;
- **(A/B)** no RPMB key is needed; if one is programmed, it is OP-TEE's public
  test key, so anyone with root can forge RPMB writes.

## The SoCs

| | i.MX 8M Mini, 8M Plus | i.MX 91, 93 | i.MX 95 (B0) |
|---|---|---|---|
| Branches | `imx8mm-evk`, `imx8mp-evk` | `imx91-evk`, `imx91-frdm`, `imx93-evk`, `imx93-frdm`, `imx93-qsb` | `imx95-evk`, `imx95-frdm`, `imx95-frdm-pro` |
| Boot ROM check | HABv4 | AHAB 1.0, by the EdgeLock Enclave (ELE) | AHAB 2.0, by the ELE |
| What the ROM checks | the SPL with the DDR firmware | the SPL container (the ELE firmware container is NXP's) | the container with the OEI, the system manager and the SPL (the ELE and V2X firmware are NXP's) |
| What the SPL checks | the FIT: U-Boot, bl31, OP-TEE (`CONFIG_IMX_HAB`) | the U-Boot, bl31, OP-TEE container (`CONFIG_AHAB_BOOT`) | as on i.MX 93 |
| SRK keys in `dev-keys` | `hab/`, RSA 2048 | `ahab/`, ECC p384, SRK table | `ahab/`, ECC p384, SRK table array (`*_v2.bin`) |
| SRK hash fuses | bank 6 word 0-3, bank 7 word 0-3 (SHA-256) | bank 16 word 0-7 (SHA-256) | bank 16 and 17, word 0-7 (SHA-512); PQC keys also banks 56, 57 |
| Status, close | `hab_status`, `hab_close` (SEC_CONFIG) | `ahab_status`, `ahab_close` (OEM closed) | as on i.MX 93 |
| HUK | CAAM master key; the non-secure test key while open | derived by the ELE | derived by the ELE |
| **(A/B)** OP-TEE programs an RPMB key | only on a closed part (SNVS secure) | on any part | on any part |

The SRK hash fuse values of the test keys, and the U-Boot commands that burn
them, are in `READ-hab.me` and `READ-ahab.me` of `dev-keys`. The i.MX 9
branches also serve the ELE's own pkcs11 slot next to OP-TEE's.

## Secure boot: signing imx-boot.bin

The boot ROM verifies the first image it loads, and each stage then verifies
the next, as the [SoC table](#the-socs) lists. U-Boot then verifies the kernel
FIT with its own key, see step 9 of the production image.

### How the gadget signs

- The `imx-boot` part builds the unsigned `flash.bin` with mkimage and writes
  `imx-boot/sign.env` from the mkimage log: the HAB blocks and where the CSFs
  go (i.MX 8M), or the container and signature block offsets (i.MX 9).
- The `imx-boot-sign` part signs it with CST (`imx-code-signing-tool`) using
  the keys in `hab/` or `ahab/` of the keys repository (the `dev-pub-keys`
  part), and installs `blobs/imx-boot.bin`. HAB gets one CSF for the SPL and
  one for the FIT; AHAB signs every OEM container in place. The i.MX 95 B0
  takes AHAB 2.0 containers and the SRK table array.
- The snap version says how `imx-boot.bin` is signed:

| Suffix | Meaning |
|---|---|
| `-secure` | signed with keys that are not marked as test keys |
| `-test` | signed with test keys, marked by `TEST-KEY` next to them |
| `-nosign` | no keys found: mkimage's image as it is |

This development build signs with the test PKI of `dev-keys`, whose private
keys are public (password `test`), so it is versioned `-test`. The SRK hash
fuse values and the U-Boot commands that burn them are in `READ-hab.me` and
`READ-ahab.me` of `dev-keys`.

### Checking the signature on an open board

- **i.MX 8M:** HAB 4.1.2 and later skip the SRK hash check while the SRK hash
  fuses are all zero, so the signature can be checked with no fuse burned:
  `hab_status` in U-Boot shows "No HAB Events Found!" for a good image and
  lists the events for a bad one. The board boots either way.
- **i.MX 9:** an OEM open part boots every container and logs what failed. With
  the SRK hash not burned the SRK table cannot be matched, so expect events
  even for a good signature; NXP's flow burns the SRK hash first and then looks
  for "No Events Found!" in `ahab_status`.
- Burning the SRK hash is irreversible, but it leaves the part open; only
  `hab_close` (i.MX 8M) or `ahab_close` (i.MX 9) closes it. A board with the
  test SRK hash burned can never be closed with the production keys: like the
  RPMB test key, keep it a lab board.

## OP-TEE and the FDE TA v2 on the A/B gadget

**(A/B)** The FDE TA v2 seals keys to a measured boot and retires them with a
counter kept in RPMB. The pkcs11 TA keeps its tokens in the REE FS
(`$SNAP_COMMON/secure-storage/tee`, served by tee-supplicant), whose roll-back
protection can be anchored in RPMB as well. Both need an eMMC whose RPMB
authentication key is programmed. The key can be programmed only once, for
the life of the eMMC. The classic gadget builds neither: its OP-TEE has no
RPMB FS, and its FDE TA v1 has no counter.

The A/B development build needs no RPMB key. What it exercises depends on the
board:

- **No RPMB key** (the default): TA v2's measurement register, seal, unseal,
  reseal and lock, and its fallback without the counter; pkcs11 on the REE
  FS, without roll-back protection. The counter, arming and v1 refusal are
  not exercised.
- **Test key programmed** (optional, below): the counter as well, with no
  rebuild. The REE FS stays without roll-back protection until
  `CFG_REE_FS_INTEGRITY_RPMB` is turned on.

The counter's logic is exercised; it is not secure. A production image
changes the settings below.

| Option | Value | Why |
|---|---|---|
| `CFG_RPMB_FS` | `y` | TA v2 counter |
| `CFG_RPMB_ANNOUNCE_PROBE_CAP` | `y` | the kernel routes RPMB, so the initrd needs no tee-supplicant |
| `CFG_RPMB_TESTKEY` | `y` | the key is public, so U-Boot can program it; with no key programmed it changes nothing |
| `CFG_RPMB_WRITE_KEY` | `n` | `y` takes the legacy, tee-supplicant RPMB path, which hangs the first TA call in the initrd |
| `CFG_REE_FS_INTEGRITY_RPMB` | `n` | `y` fails every REE FS open, pkcs11 with it (`init_persistent_db: Failed to create db: 0xffff0008`), while no RPMB key is programmed |
| `CFG_REE_FS_ALLOW_RESET` | `y` | only with integrity on: a reflash wipes `secure-storage/tee`; start a new store then instead of failing |
| `CFG_FDE_V2_REQUIRE_RPMB` | `n` | the TA falls back to sealing without the counter when RPMB is not usable |

### Optional: program the test key, once per board

Only needed to exercise the counter. This build runs without it: TA v2 then
seals without the counter.

This cannot be undone. The eMMC keeps OP-TEE's public test key for good: on
this board it can never take a key derived from the HUK, so do not do this on
a board that will ever be closed for production.

From the U-Boot console:

```
=> mmc list                      # check that emmc_dev is the eMMC
=> mmc dev ${emmc_dev}
=> setexpr a ${loadaddr}
=> mw.l ${a} c33eebd3
=> setexpr a ${a} + 4
=> mw.l ${a} 9f4c336e
=> setexpr a ${a} + 4
=> mw.l ${a} c0e28c98
=> setexpr a ${a} + 4
=> mw.l ${a} 615459b8
=> setexpr a ${a} + 4
=> mw.l ${a} 86cf2b0d
=> setexpr a ${a} + 4
=> mw.l ${a} f24d8464
=> setexpr a ${a} + 4
=> mw.l ${a} c6e656ab
=> setexpr a ${a} + 4
=> mw.l ${a} e401b71b
=> md.b ${loadaddr} 0x20         # d3 eb 3e c3 6e 33 4c 9f ... 1b b7 01 e4
=> mmc rpmb key ${loadaddr}      # answer y
=> mmc rpmb counter              # the key works: prints the write counter
```

Type each line on its own rather than joining them with `;`, so each
`${a}` is expanded after the `setexpr` before it. U-Boot needs `CONFIG_CMD_MMC_RPMB` and
`CONFIG_SUPPORT_EMMC_RPMB`.

These are the bytes of `rpmb_test_key` in `core/tee/tee_rpmb_fs.c` of
OP-TEE. Check them against the OP-TEE version this gadget builds before you
program them.

To also exercise the roll-back protection of the pkcs11 tokens, build with
`CFG_REE_FS_INTEGRITY_RPMB=y` once the key is programmed. The tokens
survive: with no hash in RPMB yet, OP-TEE takes the existing `dirf.db` and
anchors it. `CFG_REE_FS_ALLOW_RESET=y` keeps the board safe to reflash then.

### After programming the key on an existing install

- **FDE keys:** v2 keys sealed before the key was programmed carry no
  counter. They unseal until the first v2 seal or reseal with RPMB arms the
  device. After that they are refused, along with v1 keys. A key that is not
  resealed before arming is lost, so a reinstall is the clean start.
- **The RPMB counter survives reflashing and reinstalls.** An installer has
  to read the counter (`TA_CMD_GET_COUNTER`) and seal at or above it.
  Otherwise the seal is refused ("refusing to seal below the counter").
  Resetting RPMB takes a one-off OP-TEE build with `CFG_RPMB_RESET_FAT=y`.

### What to exercise

Without a key:

- `TA_CMD_GET_COUNTER` reports no RPMB; `TA_CMD_RAISE_COUNTER` fails with
  `TEE_ERROR_STORAGE_NOT_AVAILABLE`.
- A v2 key unseals only while the register is one of its values, and a
  reseal is authorized by a value the register had earlier in the boot.
- Once the TA is locked, decrypts are refused and reseals still work.
- pkcs11 tokens are created and kept across reboots; a reflash starts a new
  store.

With the test key programmed:

- `TA_CMD_GET_COUNTER` reports RPMB present, unarmed before the first v2 seal
  and armed after it.
- Raising the counter retires the handles sealed below it. A seal below the
  counter is refused, and so is lowering the counter.
- Once armed, v1 decrypts and v2 handles sealed without the counter are
  refused.
- With `CFG_REE_FS_INTEGRITY_RPMB=y`, REE FS roll-back: copy `secure-storage/tee`,
  change a pkcs11 token, put the old copy back. The pkcs11 TA fails with
  `TEE_ERROR_SECURITY`. If you delete `secure-storage/tee` instead, a new, empty
  store starts (`CFG_REE_FS_ALLOW_RESET`).
- RPMB tampering: writing a block of the RPMB FS with the test key from
  U-Boot (`mmc rpmb write`) breaks its decryption. The TA then refuses every
  call until the reboot.
- With `CFG_FDE_V2_REQUIRE_RPMB=y` built in, the fail-closed paths of a
  production build run as well: every call that needs the counter fails when
  RPMB does not answer. The key must be programmed first, or the install
  fails.

## Production image

Change the following, in this order of importance.

1. **Close the device, and before the RPMB key is programmed.** Closing is
   what makes the signature of `imx-boot.bin` count, on both gadgets. On the
   A/B gadget the RPMB key is derived from the HUK, and has to come from the
   HUK of the closed part.
   - Closing, in this order: burn the SRK hash of the production PKI, boot a
     `-secure` image and check that `hab_status` / `ahab_status` reports no
     events, then close. A closed part boots only images signed with that
     PKI: a `-test` or `-nosign` `imx-boot.bin` no longer boots, and a mistake
     here leaves a board that does not boot at all.
   - i.MX 8M: enforce HAB with the production SRK (`hab_close`, SEC_CONFIG)
     and set the SNVS to secure. The HUK is the CAAM master key verification
     blob. On an open part the CAAM uses its non-secure test master key, so
     the HUK, and every key derived from it, is public, and it changes when
     the part is closed.
   - i.MX 9: enforce AHAB with the production SRK and move the lifecycle to
     OEM closed (`ahab_close`). The HUK is derived by the EdgeLock Enclave (OP-TEE
     `core/drivers/crypto/ele/ele.c`). Confirm with NXP whether it changes
     with the lifecycle; until then, treat it as if it does.
   - A key programmed into RPMB from a HUK that later changes no longer
     matches, and RPMB on that eMMC is lost for good. TA keys are derived
     from the HUK too, so keys sealed before it changes do not unseal after.
2. **(A/B)** **`CFG_RPMB_TESTKEY=n`.** The RPMB key is then derived from the HUK and the
   eMMC CID. A production device must never run an OP-TEE built with the test
   key. Check `CFG_RPMB_TESTKEY=n` in the built `out/conf.mk` as part of the
   release.
3. **(A/B)** **Program the RPMB key in the factory, not in the field.** OP-TEE cannot
   export a key derived from the HUK, so it has to program the key itself.
   Run a one-off provisioning OP-TEE with `CFG_RPMB_WRITE_KEY=y` from a
   factory image in which tee-supplicant is running before anything reaches
   RPMB, for example an image without FDE. The production OP-TEE then keeps
   `CFG_RPMB_WRITE_KEY=n`, so it stays on the kernel RPMB route the initrd
   needs. The provisioning build programs the first RPMB it finds, so it must
   never leave the factory.
   - OP-TEE programs the key only on a closed board on the i.MX 8M (SNVS), and
     on any board on the i.MX 9.
   - The factory flow: fuse and close, boot the provisioning image once, then
     flash the product image and let it install. The provisioning image is never
     flashed to the device; its `uuu` script sits next to the flashing one.
   - An alternative not written: a U-Boot command, proposed as `ucfde provision`,
     that makes the FDE TA reach RPMB from U-Boot, which serves the legacy RPMB
     path itself (`CONFIG_SUPPORT_EMMC_RPMB`), so no factory image is needed.
4. **(A/B)** **`CFG_FDE_V2_REQUIRE_RPMB=y`.**
   - Without RPMB, every call that needs the counter fails, a v1 unseal
     included, and v2 keys sealed without the counter are refused.
   - A normal world that blocks or fakes RPMB from the start of the boot can
     no longer downgrade the device to keys without the counter.
   - A device without a programmed key cannot install, which is what
     production wants.
   - v1 keys still unseal until the first v2 seal arms the device, so
     devices upgraded from v1 can move their keys over.
5. **(A/B)** **`CFG_REE_FS_INTEGRITY_RPMB=y`.** The development build turns it off so a
   board without an RPMB key keeps pkcs11. In production it anchors the
   pkcs11 tokens in RPMB, so an old copy of `secure-storage/tee` is refused. It
   needs the key from step 3: without one, pkcs11 fails to start.
6. **(A/B)** **`CFG_REE_FS_ALLOW_RESET`: decide.**
   - `n`: a missing `secure-storage/tee` with a hash in RPMB fails every REE FS
     open, so a factory reset or reinstall leaves pkcs11 unusable until RPMB
     is reset.
   - `y`: only a missing store is replaced by an empty one; an old store is
     still refused. The cost is that whoever can delete `secure-storage/tee` can
     wipe the tokens, which they can already do by making them unusable.
   - Keep `y` unless deleting the store must be detected.
7. **Production keys in place of `dev-pub-keys`.** The HAB/AHAB SRK PKI that
   signs `imx-boot.bin`, `TA_PUBLIC_KEY` (the signing key of TAs loaded from
   the REE FS), the FIT signing key in U-Boot, and the UEFI PK/KEK/db all come
   from the development repository today.
   - The production SRK PKI has no `TEST-KEY` next to it, so the gadget is
     versioned `-secure`. Check the suffix as part of the release: a closed
     device must never get a `-test` or `-nosign` gadget.
   - `imx-boot-sign` signs with keys on the build machine. Keeping the
     production keys in an HSM takes CST's PKCS#11 backend (`cst -b pkcs11`)
     and a change to the part.
   - Of the four SRKs one signs; keep the others offline, so a leaked SRK can
     be revoked by fuse and signing moved to the next.
   - The development and the production keys are two sets, and a device only
     ever takes one of them once its SRK hash is fused. Nothing signed with the
     production keys may be a development build: the measurements of TA v2 hold
     what U-Boot boots, not U-Boot or OP-TEE, so a signed U-Boot with a prompt,
     or a signed OP-TEE with the test key, opens the disk of every device of
     that PKI.
   - With `CFG_REE_FS_TA=y`, anyone holding the TA signing key can load a TA,
     so consider `CFG_REE_FS_TA=n` if every TA needed is an early TA (the FDE
     TA and pkcs11 are). The sealed keys do not depend on the TA signing key,
     only on the HUK and the TA's UUID, so replacing it costs no reinstall.
8. **Keep the defaults** `CFG_RPMB_RESET_FAT=n`, `CFG_RPMB_FS_DEBUG_DATA=n`
   and `CFG_TEE_CORE_DEBUG=n`.

9. **U-Boot verifies the FIT, and cannot be interrupted.**
   - The FIT signing key is a production key in U-Boot's device tree
     (`u-boot/ubuntu-core.dtsi`, the key from the `dev-pub-keys` part), with
     the signature required. U-Boot measures what it boots into TA v2's register; an
     unsigned FIT on a closed board would let anyone boot their own kernel and
     initrd, which can then extend the register with whatever unseals.
   - No prompt on a closed board, without a setting: U-Boot turns its console
     off, input and output, when the fuses enforce secure boot
     (`CONFIG_IMX_LOCK_CONSOLE`, on by default), by the same check that gives
     the kernel `panic=-1` instead of `dangerous`. An open board keeps its
     prompt. At one, anyone can change `bootargs`, or talk to the TA before
     Linux does. A closed board says "Device is closed, console off" after its
     version, then nothing until Linux does; the env ends a boot that fails with
     a `reset`.
   - U-Boot still waits `CONFIG_BOOTDELAY` seconds for a key it does not read:
     `CONFIG_BOOTDELAY=-2` in `u-boot/ubuntu-core.config` saves them, and the
     prompt of an open board with it.
   - **No commands over USB either:** `uuu` runs any command of U-Boot over
     fastboot (`UCmd`), on a closed board too. Whoever can set the boot switches
     to USB and has a signed `imx-boot.bin`, which the gadget snap carries, has
     a prompt that way. Add `# CONFIG_FASTBOOT_UUU_SUPPORT is not set` to the
     build that ships, and flash in the factory with one that has it, before
     the board is closed.
   - On a closed board, hold a key down on the serial console through a boot,
     and through one of a slot that does not start: neither may stop at
     `=>`.
   - Nothing to do for the boot gate: `fixup_secure_linux()` appends `panic=-1`
     instead of `dangerous` once the board is closed, and the initrd then
     refuses unasserted essential snaps.
   - U-Boot's `snapd_cmdline` env callback checks the shape of the variables
     snapd writes, and `ucfde args` passes snapd's kernel arguments only with
     TA v2, which measures them (ADR-0059 of core-base).

10. **Keep an older signed `imx-boot.bin` from booting.** Its signature stays
    good for ever: a U-Boot or OP-TEE with a hole that an update closed can be
    written back, and TA v2's counter, which only retires what the keys are
    sealed to, does not see it. What the SoC offers:
    - i.MX 8M: HABv4 compares no version. Only revoking the SRK that signed the
      old images shuts them out, by fuse (`SRK_REVOKE`), for three of the four
      SRKs, once a device runs an `imx-boot.bin` signed with the next one. Keep
      it for a hole that is worth a key.
    - i.MX 9: AHAB revokes SRKs as well. Its containers also carry a fuse
      version, `FUSE_VERSION` in mkimage's configuration, which this gadget
      leaves at 0. Ask NXP which fuses it is compared with, and who burns them,
      before relying on it: nothing here has tried it.
    - Burn either only once the new image has booted well: a device whose
      fuses are ahead of its images does not boot.
11. **An RTC without a battery: build its driver into the kernel.** As a module
    it registers after the initrd moved the clock forward, and sets it back to
    1970 while snapd checks the slot's assertions, which then do not verify. A
    built in driver registers first.

The register of TA v2 measures what U-Boot boots. It means something only
with steps 1, 7 and 9: a U-Boot that is not verified can feed the TA the
measurements of a boot it did not make. The classic gadget needs the same
three steps: FDE TA v1 measures nothing, and unseals for whatever booted it.

## The command line, storage and recovery

- **(A/B)** **U-Boot's own words of the command line are a contract for the
  life of a device:** the partitions and the console, which TA v2 keys are
  sealed to as the running boot passed them. A U-Boot update that changes them
  needs a migration that reseals first.
- **Set the console verbosity in U-Boot's default env before the first device
  ships.** At 115200 baud the kernel's log and systemd's status lines pace the
  boot, 2.5 to 3.5 s on the i.MX boards; `quiet` takes nearly all of it off, and
  `loglevel=4` about two thirds. As U-Boot's words are sealed to, adding `quiet`
  later takes the migration above; a device can still add it through
  `system.kernel.cmdline-append`, which snapd measures and reseals.
- **(A/B)** **TA v2 needs an eMMC boot.** Its counter lives in RPMB, which an
  SD card does not have.
- **(A/B)** **There is no recovery key on OP-TEE** (a decision of ADR-0059). A
  device whose boot the keys are not sealed to loses its data, and a factory
  reset recovers the device.

## Moving a classic device to the A/B gadget

- The disk layouts differ, and snapd does not change the partitions of an
  installed device on a gadget refresh, so the move is a reflash and a new
  install, not a refresh. Data in ubuntu-save and ubuntu-data does not carry
  over by itself.
- Nothing the move needs is fused: the SRK hash and the closed lifecycle are
  the same for both gadgets, so a closed classic device takes an A/B image
  signed with the same production keys.
- An RPMB key programmed on a classic device stays programmed. Program it
  from the HUK of the closed part (step 3) or not at all: an eMMC that has
  OP-TEE's test key can never move to a production A/B image.
- FDE keys sealed by TA v1 unseal under TA v2 until the first v2 seal arms the
  device, but a reinstall seals new keys anyway.

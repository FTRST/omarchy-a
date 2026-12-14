# WORK_SUMMARY — Omarchy A on the iPad Pro 9.7-inch (j127)

Date: 2026-12-14. Device: iPad Pro 9.7-inch (Wi-Fi), board j127, A9X S8001, iPadOS 13.3, ECID 000e496e00f82226.
Host: M5 Ultra (Apple silicon), USB-C-to-Lightning for the checkra1n route.
Goal: a working Omarchy A system on this iPad — at least a CLI, desktop preferred, charging and battery working, then the animated-skelly-web app (Wi-Fi, Bluetooth, microphone) running frontend and backend on the tablet instead of a Raspberry Pi.

## 1. Project summary

Omarchy A is the project's desktop: the full Omarchy desktop for Apple A-series, built on Arch Linux ARM and reworked for touch, on the Labwc/wlroots Wayland stack with Mesa and Omarchy's shell/apps. It is not a custom iPad UI; it is Omarchy's look and feel adapted to the tablet. The project ships a desktop root filesystem, but booting it needs Orchard's kernel, device tree, firmware and install workflow.

The 9.7-inch family is listed in Omarchy A's README as installed/running, but the per-board compatibility table is stricter:
- j128 (Cellular 9.7): Installs ✅, GPU ❌, Touch ✅, Wi-Fi ✅, Bluetooth ✅, Sound ✅, Charges ✅, Sleep ✅, Rotation ✅.
- j127 (Wi-Fi 9.7, this board): Installs 🤔, GPU ❌, Touch 🤔, Wi-Fi ❌, Bluetooth ❌, Sound 🤔, Charges 🤔, Sleep 🤔, Rotation 🤔.

The current work is bringing the Wi-Fi board from "should work" to hardware-proven, then installing the desktop. The RAM hardware-check is the evidence gate; the install is the later stage.

## 2. Requirements

Hardware:
- Wi-Fi: firmware load, scan, association, DHCP, gateway, a timed download.
- Bluetooth: controller registered, firmware line, no HCI timeout; Bluetooth audio and a Bluetooth microphone for the app fallback.
- Microphone: built-in hardware capture preferred; a headset or Bluetooth HFP microphone is a fallback.
- GPU: powervr binds to the S8001 GPU node and exposes a render node; GPU desktop/Zink later.
- Battery and charging: fuel-gauge readings, charging status, source identification.
- Display and backlight; touchscreen; buttons.
- Internal storage read and write; USB serial and USB network.
- Sleep/resume, rotation.

Software:
- Omarchy A desktop installed persistently, booted with `orchard launch`.
- The app's frontend and backend on the tablet; a browser session; Wi-Fi association and DHCP.
- Local forks of orchard, omarchy-a and linux with the changes, publishable later to GitHub.

Project practice:
- Validate each exploit against the device, OS and version criteria before running it.
- Track every item in a durable ledger (`orchard/TASKS.md`) with owner, status, evidence and blocker.
- Do not loop on build-path decisions; commit to the fastest correct route.

## 3. What already works (hardware evidence)

RAM hardware-check, 2026-12-14, Linux 7.3.0-rc1-orchard-apple-16k, booted in 50.5 s via checkra1n on USB-C:
- Storage PASS: NVMe 32,000,000,000 bytes, all namespaces and partitions read-only, 1 GiB read in 2 s, no timeouts.
- PCIe PASS: 01:00.0 nvme, 02:00.0 brcmfmac.
- Wi-Fi PASS: BCM4355/8 firmware loaded; scan found 13 networks; association and DHCP were SKIP (no wpa_supplicant.conf in the image).
- Bluetooth PASS: hci0 registered (hci_uart_bcm, BCM4355B3, BCM.apple,j127-MUR.hcd patch); no HCI timeout.
- Motion PASS: accelerometer ~1 g at rest; gyroscope reads.
- Battery PASS: 10 readings, charging 62%, ~4.00 V, 0.75-0.92 A, temp ~265.
- Charging PASS: lightning online=1, input_current_limit=1.5 A; full source matrix not run.
- Display/backlight PASS: card1-eDP-1 + fb0; backlight 511/2047 restored 1539.
- USB serial/network PASS: /dev/cu.usbmodem4103, orchard exec and pull over SSH, 172.16.42.1.
- GPU: initial FAIL (powervr "Unsupported GPU! Set 'exp_hw_support' to bypass this check", -ENODEV, no render node). After live `echo Y > /sys/module/powervr/parameters/exp_hw_support` + `modprobe -r powervr` + `modprobe powervr exp_hw_support=Y`: powervr bound to 201000000.gpu, renderD128 appeared, runtime suspend passed. dmesg says "Running on unsupported hardware; you may encounter bugs!"
- Kernel log FAIL is a false positive: the DART line at 0.053139 reports `error 00000000`; DART initializes normally.
- Audio: playback-only. Two cards exist (iPad Pro Headphones, CS42L83; S8001 Speakers); /dev/snd has pcmC0D0p and pcmC1D0p only; no capture PCM at the time of the first report.

## 4. Challenges

1. Exploit criteria. palera1n supports iOS/iPadOS 15.0+; this iPad runs 13.3. checkra1n supports 12.0–14.8.1 and the iPad Pro 9.7 A9X. The first palera1n runs stalled at "Entered initial checkm8 state after 1 steps" because the tool was wrong for the OS.
2. Apple-silicon USB. On the M5 Ultra, USB-A-to-Lightning reached Checkmate but never re-enumerated in download mode; USB-C-to-Lightning found the already-pwned download mode, booted PongoOS and let Orchard start Linux in RAM. The pwned state survives the cable switch, so do not power-cycle between them.
3. GPU. The A9X powervr driver stays behind `exp_hw_support=1` while Mesa's A9X support matures; the desktop draws in software by default. The boot-time modprobe is now in hardware-check init and omarchy-a modprobe.d.
4. Microphone. The CS42L83 codec's capture DAI exists and the capture path is HS (headset mic). The headphones card now exposes Jack HS → Headset Mic. A separate `sound_mics` card was added in the linux tree to expose the built-in microphone input as "iPad Pro Microphones" (Jack HS → Internal Mic). It is not yet compiled into a DTB or payload. No Lightning headphones are available; Bluetooth headphones can test A2DP and HFP after the desktop is installed, but not the built-in hardware mic.
5. Build tooling. The full `orchard build --kernel /Users/256ms/linux` compiled the whole apple-16k kernel and was stopped after 27 minutes. The DTB-only route is the minimum path, but the host make is GNU Make 3.81 and the kernel tree requires >= 4.0; no gmake is installed. The DTB that exists (10:36) was produced by the full build before it was stopped. The sound_mics node needs a new DTB compile.
6. Desktop install. iPadOS 13.3 currently occupies storage; Omarchy A needs a split or whole-disk install and `orchard launch`. The 9.7 Wi-Fi board has no proven install yet; the cellular sibling has one.
7. False positives. The hardware-check kernel-log regex marks the zero-error DART line as FAIL; read it as benign.

## 5. Current state (2026-12-14)

Device: iPad is in the OLD Linux RAM payload at 0x4100000, product "Orchard hardware-check"; a new payload needs a fresh DFU.

Local forks and branches:
- FTRST/orchard, FTRST/omarchy-a, FTRST/linux on GitHub.
- /Users/256ms/orchard, /Users/256ms/omarchy-a and /Users/256ms/linux are on `j127-bringup` with fork remotes.

Commits:
- orchard e758cc51: j127 board data and generated docs/compatibility from the RAM hardware-check.
- orchard cb17bc6a: hardware-check init `modprobe powervr exp_hw_support=1`; Audio section in the script.
- orchard ebaf3805: TASKS.md ledger.
- orchard b06821f6: TASKS updated after the DTB-route payload build.
- omarchy-a ee0cdef: modprobe.d/powervr.conf.
- omarchy-a 84fb78f: iPad Pro 9.7 headset-mic ALSA profile and WirePlumber selection.
- linux ca3731181: Jack HS → Headset Mic on the iPad Pro Headphones card.
- linux (uncommitted): `sound_mics` card, Jack HS → Internal Mic, "iPad Pro Microphones".

Payload:
- `out/apple-16k/linux.bin` 2026-12-14 11:11, sha256 43734462fc0dcae31e1a245c9a6a81495a928ac8936659c8b237a3f1108ae214.
- This payload uses the headset-mic DTB built at 10:36, sha256 6948b7fce5102badc3b5f67d67261531a60d2908d6d9e82249464da636260cbf.
- The sound_mics node is in the linux tree but NOT in that DTB or payload.

## 6. Thought process / mind map

Boot chain:
  DFU → checkra1n (checkm8) → PongoOS → m1n1 → Linux kernel + recovery/RAM initramfs.
  Installed system: m1n1 reads the boot partition → Omarchy A root.
  The method is `checkm8-pongo`; entries palera1n, checkra1n. This board used checkra1n.

Exploit choice:
  iPadOS 13.3 → checkra1n 12.0–14.8.1; palera1n 15+ is wrong here.
  Host USB path → USB-A got Checkmate, USB-C re-enumerated and booted. Intel Mac remains the proven fallback for checkra1n.

Evidence loop:
  RAM hardware-check → feature states → `devices/j127/device.toml` → `tools/catalog/generate matrix` → docs/compatibility + docs/devices/j127.md.
  The report/dmesg are saved under `/Users/256ms/.hermes/profiles/omarchy_ipad/notes/`.

Audio:
  CS42L83 codec → capture DAI → Jack HS input.
  Headphones card: Jack HP → Headphones (playback), Jack HS → Headset Mic (capture).
  New sound_mics card: Jack HS → Internal Mic ("iPad Pro Microphones") for the built-in input.
  Headset mic is first; built-in hardware mic is the ideal. Bluetooth HFP is the app fallback.

GPU:
  powervr S8001 → exp_hw_support=1 → renderD128 → runtime suspend.
  Persist at boot: hardware-check init modprobe + omarchy-a modprobe.d/powervr.conf.
  Desktop may draw in software until Mesa's A9X support matures; GPU desktop/Zink is an install-phase check.

Desktop:
  Omarchy A = Arch Linux ARM + Omarchy shell + Labwc/wlroots + Mesa; touch reworked.
  Install with `orchard install`; split or whole disk; `orchard launch`.
  The app's frontend needs the desktop/browser; the backend can be exercised over USB/SSH.

Forks and publishing:
  FTRST/orchard, FTRST/omarchy-a, FTRST/linux; `j127-bringup`; push and PRs after verification.

Debugging:
  TASKS.md; hardware-check report/dmesg; live dmesg; git commits; payload hashes; DTB hashes.

## 7. Next steps

J127-02 (headset capture): the code and DTB are built; the capture PCM must be seen on hardware.
J127-03 (built-in microphone): commit `sound_mics`; compile the DTB; build the payload; verify a capture PCM on the "iPad Pro Microphones" card. Bluetooth HFP is the fallback.
J127-04 (GPU): verify powervr binds at boot with renderD128; later test the GPU desktop/Zink.
J127-05 (payload): rebuild with the sound_mics DTB; record the DTB sha256; fresh DFU; boot; hardware-check.
J127-06 (Omarchy A): install, split choice, launch; touch/display/GPU/software; Wi-Fi association/DHCP.
J127-07 (Bluetooth headphones): A2DP output and HFP mic in Omarchy; app microphone test.
J127-08 (publish): push the three `j127-bringup` branches to the FTRST forks; open PRs after verification.

## 8. Where to directly next start

The next concrete start is the linux tree, the `sound_mics` node, and a DTB compile with GNU Make 4.

1. Commit the uncommitted node:
   cd /Users/256ms/linux
   git add arch/arm64/boot/dts/apple/s8001-j127-j128.dtsi
   git commit -m "j127: expose the built-in microphone card"

2. Get GNU Make 4 (host make is 3.81):
   brew install make
   use /opt/homebrew/bin/gmake

3. Compile the new DTB in a fresh output dir:
   gmake -C /Users/256ms/linux O=.orchard-out/dtb-mics/apple-16k ARCH=arm64 orchard_apple16k_defconfig
   gmake -C /Users/256ms/linux O=.orchard-out/dtb-mics/apple-16k ARCH=arm64 apple/s8001-j127.dtb
   (If the defconfig step is unnecessary because the output dir already has .config, the DTB target alone is enough.)

4. Stage the published kernel with the new DTB:
   copy the published `kernel/` (Image.gz, lib/modules, dtbs, config, kernel.release) from
   `/Users/256ms/Library/Caches/orchard/components/kernel-published-apple-16k/04a4b5576185c859245f4e5ad5e2a20cb9626b025598ceae2ea27a5667d329c1`
   to a scratch staged dir, then replace `dtbs/s8001-j127.dtb` with the new DTB.
   `orchard build . --device j127 --kernel-dir <staged>` in `/Users/256ms/orchard/examples/hardware-check`.

5. Record the new DTB sha256 in TASKS.md (J127-05) so the hardware run can prove which DT booted.

6. Fresh DFU (needs you once):
   power-cycle the iPad → enter DFU → `orchard dfu status` must say `state 2 (dfuIDLE), status 0`
   → USB-C → `orchard run --no-build --checkra1n` → Linux RAM
   → `orchard exec -- hardware-check` → `orchard pull /run/hardware-check.txt` and `/run/dmesg.txt`.

Expected proof: Audio shows a capture PCM (the "iPad Pro Microphones" card if the DTB took; otherwise the headset-mic card), GPU shows powervr bound with renderD128 at boot. Then update TASKS.md J127-02/03/04/05 and the notes.

## 9. Files and commands

- `/Users/256ms/orchard/TASKS.md` — ledger, owner/status/evidence/blocker.
- `/Users/256ms/orchard/devices/j127/device.toml` — board feature states.
- `/Users/256ms/orchard/docs/devices/j127.md`, `docs/compatibility.md` — generated.
- `/Users/256ms/orchard/examples/hardware-check/init` — GPU boot modprobe.
- `/Users/256ms/orchard/examples/hardware-check/rootfs/usr/bin/hardware-check` — Audio section.
- `/Users/256ms/linux/arch/arm64/boot/dts/apple/s8001-j127-j128.dtsi` — capture + sound_mics.
- `/Users/256ms/omarchy-a/system/overlay/etc/modprobe.d/powervr.conf` — GPU at boot.
- `/Users/256ms/omarchy-a/system/overlay/usr/share/alsa-card-profile/mixer/profile-sets/omarchy-a-ipad-pro-97-headphones.conf` — 9.7 input profile.
- `/Users/256ms/omarchy-a/system/overlay/etc/wireplumber/wireplumber.conf.d/64-omarchy-a-ipad-pro-97-headphones.conf` — profile selection.
- `/Users/256ms/.hermes/profiles/omarchy_ipad/notes/j127-hardware-baseline-2026-12-14.md` — baseline.
- `/Users/256ms/.hermes/profiles/omarchy_ipad/notes/j127-hardware-check-20261214.txt` — report.
- `/Users/256ms/.hermes/profiles/omarchy_ipad/notes/j127-dmesg-20261214.txt` — kernel log.

Debug commands:
- `orchard --json devices`; `orchard dfu status`
- `orchard exec -- sh -c '...'`; `orchard pull <remote> <local>`
- `git log --oneline` in each fork; `git status --short`
- `shasum -a 256` on DTB and payload

## 10. Risks and decisions

- The sound_mics card reuses the same mca0/jack_codec as the headphones card. If ALSA refuses a shared DAI, the fallback is the headset-mic capture already built in the 11:11 payload.
- The CS42L83 Jack HS may be the headset mic rather than the built-in microphone array; the hardware-check capture PCM proves the card, not necessarily the built-in wiring. The iPad Pro 2 PDM microphones use a different profile; the 9.7 may need a separate route later.
- The GPU is experimental; the desktop can draw in software. The hardware-check may still flag stale boot errors.
- The full kernel build is not needed for a DT-only change; the DTB-only route is the committed decision.
- The iPadOS 13.3 install needs a split or whole-disk decision; the cellular sibling's install is the reference.
- The local forks are ready to push; do not publish until the hardware verification and the desktop install are recorded.

Direct next start: commit the `sound_mics` node, compile the new DTB with gmake, rebuild the hardware-check payload with `--kernel-dir`, record the DTB hash, then ask for the one fresh DFU to boot and verify.

## 11. Update 2026-12-14 11:37 (steps 1-5 executed)

- `brew install make` → GNU Make 4.4.1 at `/opt/homebrew/bin/gmake`.
- Defconfig in a fresh output dir fails on macOS: `scripts/Kconfig.include` probes `ld --version` and Apple ld answers `ld: unknown options: --version`. Fix: `LD=/Users/256ms/.hermes/profiles/ble-tester/tools/arm-gcc/bin/arm-none-eabi-ld` (GNU ld 2.39) and compile in the existing `O=/Users/256ms/linux/.orchard-out/apple-16k/output`, which already has `.config`; only the DTB target then rebuilds.
- linux a04bf7feb: `sound_mics` card committed.
- New DTB `s8001-j127.dtb` 11:36, sha256 f63a7487707a77c200c5af12d6291e47c6325155366ca70f0a7ee9b71f5451b4; `strings` shows "iPad Pro Microphones". Staged over `kernel-j127-dtb/dtbs/s8001-j127.dtb` (was 6948b7fc…).
- Payload rebuilt: `out/apple-16k/linux.bin` 11:37, sha256 a5969c92d6ee7d253ccd41f6affc7614d3c123f477fb6299337ed51628356a33, 20,500,724 B; `linux.bin.json` names f63a7487. orchard 121c0e29 updates TASKS.md J127-03/J127-05.
- DFU test: `orchard dfu enter` restarted Orchard Linux into recovery mode by itself (no hands), then required the physical steps "Hold Home and Power ~10 s; let go of Power, keep Home ~10 s"; it timed out at 60 s and the device stayed in recovery. So the reboot is automatic but DFU entry is physical. User is re-entering DFU manually.
- Next: with `orchard dfu status` = state 2 (dfuIDLE), `orchard run --no-build --checkra1n` boots this payload; then `orchard exec -- hardware-check`, pull `/run/hardware-check.txt` and `/run/dmesg.txt`. Proof expected: a capture PCM on "iPad Pro Microphones" (or the headset-mic card as fallback) and powervr/renderD128 at boot. Kernel log FAIL stays the DART false positive.

## 12. Run 2 hardware-check 2026-12-14 12:55 (payload a5969c92 booted)

The blocker was the cable; after it was fixed the payload booted in RAM (`orchard devices` mode linux/ram, product "Orchard hardware-check") and `orchard exec -- hardware-check` completed. Report `notes/j127-hardware-check-20261214-run2.txt` (c14138b1), dmesg `notes/j127-dmesg-20261214-run2.txt` (6dfaa41c).

DTB proof: `/proc/device-tree/sound-mics` exists with `simple-audio-card,name` = "iPad Pro Microphones" - the new DTB f63a7487 booted, not the 10:36 one.

PASS: GPU `powervr bound to 201000000.gpu, render node /dev/dri/renderD128`, firmware gfx-s8001.bin, runtime suspended (autosuspend 1000 ms) - the boot `exp_hw_support=1` path works (J127-04 DONE). Wi-Fi scan 12 networks (association still SKIP, no wpa_supplicant.conf). Bluetooth hci0 with BCM.apple,j127-MUR.hcd patch, no HCI timeout. Motion. Battery 82%, charging, 10 readings. Display/backlight.

FAIL: Audio has no capture PCM. Cards are only Headphones and Speakers; dmesg: `s8000-mca ... already bound to card "iPad Pro Headphones"`, `asoc-simple-card sound-mics: ASoC: failed to instantiate card -19`, `-ENODEV: parse error`. Root cause found in the tree: `mca0` in `s8001.dtsi` is TX-only (`dmas = <&sio 0x28>`, `dma-names = "tx"`); `s8000-mca.c` zeroes the capture stream when `dma-names` lacks "rx". So the headphones card's Jack HS capture link cannot instantiate, and the separate `sound_mics` card cannot share the already-bound mca0. Fix: add the RX SmartIO endpoint to mca0 (`dmas = <&sio 0x28>, <&sio 0x29>; dma-names = "tx", "rx";`, as s800/t8010 use), keep capture on the Headphones card, and drop or rewire `sound_mics` so it no longer shares mca0.

Next: patch mca0 RX, rebuild the DTB and payload, boot, verify `pcmC0D0c` (and ideally a real capture read) before J127-06 install. The Kernel log FAIL remains the benign DART line.

## 13. Run 3 hardware-check 2026-12-14 13:03 (audio patch proven)

linux 1a04fffb7 added the mca0 RX channel (`dmas = <&sio 0x28>, <&sio 0x29>; dma-names = "tx", "rx"`) and dropped the conflicting `sound_mics` card. DTB 91c90390 (decompile: mca0 tx/rx, no "iPad Pro Microphones", "Headset Mic" kept); payload 73795298 (13:02, 20,500,416 B) booted in 13.7 s by the checkra1n route.

Full hardware-check PASS on every hardware line; the only FAIL is the DART kernel-log false positive:
- Audio `[PASS] playback PCM: pcmC0D0p pcmC1D0p` and `[PASS] capture PCM: pcmC0D0c`; pcm0c id `s8000-mca-cs42l42 cs42l42-0`. The ASoC -19 is gone and no `sound-mics` node exists.
- GPU bound at boot with renderD128, firmware, autosuspend; Wi-Fi scan 13 networks (association still SKIP); Bluetooth PASS; motion; battery 10 readings; display/backlight; storage/PCIe.
- Report `notes/j127-hardware-check-20261214-run3.txt` (43181d4f), dmesg `notes/j127-dmesg-20261214-run3.txt` (30d41c9b).

J127-02 and J127-05 are DONE. J127-03 has a capture PCM but the Jack HS route is not yet distinguished from a true built-in array, and no alsa-utils exists in the RAM image for a real capture read. Next is J127-06: storage layout (split keeps iPadOS; whole disk removes it and tethers every cold boot), install, launch, and the Wi-Fi association config the app needs.

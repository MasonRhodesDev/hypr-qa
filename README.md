# hypr-qa

QA for Hyprland apps, always in a VM. Built on
[vmkit](https://github.com/MasonRhodesDev/vmkit), which boots and drives the QEMU guest and records
its screen with every action on the same host clock. hypr-qa adds only the
Hyprland parts:

- **Guest profiles** (`profiles/`): cloud image + cloud-init that boot straight
  into a Hyprland session, always with QMP. `plain-hyprland` is one head with a
  saved session snapshot; `steam-two-head` adds Steam on two heads at scale 1.5
  and 1.0 (vmkit multi-head); `desktop-boot` is a UEFI guest with three heads
  for the whole boot chain (see below).
- **Session helpers**: push a binary, run commands inside the guest's Hyprland
  session, apply Hyprland options (`hyprctl eval 'hl.config({...})'`).
- **Scenarios**: TOML files of steps, where each step is an action
  plus checks on the frames recorded at set offsets after it. The run writes a
  report with a contact sheet per step, a pass/fail summary and the video.

Status: early. The scenario schema is a v0 draft, defined and checked by
`lib/hypr_qa/scenario.py` (`validate` prints its errors); the runner works end
to end on `plain-hyprland`.

## Running scenarios

```sh
bin/hypr-qa run examples/foot-smoke.toml    # -> runs/foot-smoke/<UTC>/, exit 0 pass / 1 fail / 2 error
bin/hypr-qa check runs/foot-smoke/<UTC>     # re-run only the checks on that recording
bin/hypr-qa check RUN --scenario tuned.toml # ... with edited checks
bin/hypr-qa validate SCENARIO.toml          # schema errors only, no VM
```

Every run gets its own directory. When `<UTC>` is already taken, the next run in
that second goes to `<UTC>-002`, then `<UTC>-003`.

`run` restores the profile's snapshot through `profiles/<name>/vm`, applies
`[guest] hyprland`, runs `[[setup]]`, starts `[hyprhands]` if set, requires the
`qa-cursor-plane` precheck to exit 0, records, performs the steps, and then has vmkit check
the frames and write `report.html`. `results.json` starts with the recorder's
timing (`degraded`). Options: `--runs-dir` (or `$HYPR_QA_RUNS`), `--down` to power
the VM off afterwards. vmkit is found through the profile (`$VMKIT` overrides it).
Run it niced (`nice -n 19 ionice -c3`) on the KVM host.

`[[setup]] push.src` may name host paths through `$VAR` or `${VAR}`, so a
scenario does not depend on where a binary was built: for example
`examples/hyprhands-overlay.toml` pushes `${HYPRHANDS_BIN}`, so run it as
`HYPRHANDS_BIN=/path/to/hyprhands bin/hypr-qa run examples/hyprhands-overlay.toml`.
An unset or empty variable is a setup error.

The code is stdlib Python 3.11+ in `lib/hypr_qa/`; tests: `python3 -m unittest`
(the end-to-end runner test uses a fake profile and needs vmkit at `$VMKIT` or
`~/repos/vmkit`). `tests/guest_fake_hyprhands.toml` exercises the hyprhands
protocol path in a real guest with a fake serve.

VMs need KVM, so runs happen on a KVM host, never on the desktop you're using.

## desktop-boot: the whole boot chain

`profiles/desktop-boot` is a UEFI guest with three virtio heads that boots
OVMF, GRUB, Plymouth, greetd with the vigil greeter, and a Hyprland session
through uwsm. It has no snapshot (QEMU cannot `savevm` OVMF's writable pflash),
so every run is a cold boot. The install hook builds desktop-boot, hypr-DE's
`hypr-de-scene` plugin (which covers the desktop while it assembles) and vigil
inside the guest, and configures desktop-boot through
`/etc/desktop-boot/config.env` and `desktop-boot apply`. Host needs: `qemu-img`, `xorriso`, OVMF
(`edk2-ovmf`), and `ffmpeg` and ImageMagick for the report.

```sh
nice -n 19 ionice -c3 profiles/desktop-boot/build
profiles/desktop-boot/vm up && profiles/desktop-boot/vm wait ssh 120
profiles/desktop-boot/install-desktop-boot --desktop-boot DIR --hypr-de DIR --vigil DIR
profiles/desktop-boot/vm down
nice -n 19 ionice -c3 examples/desktop-boot/full-boot --out RUN
```

`full-boot` records every head from power-on to the desktop and through a
reboot, and writes `RUN/report.html` (rows are moments on the host clock,
columns are heads), `RUN/marks.json`, `RUN/results.json` and per-head frames
under `RUN/rec/head<N>/`. Head modes, positions and transforms are in
`profiles/desktop-boot/profile.env`.

## License

MIT © Mason Rhodes

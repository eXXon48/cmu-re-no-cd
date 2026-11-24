# No CD

`cmu-re-no-cd` · Revised Store package · Mazda CMU150, firmware 74.00.324A

Turns off the CD service (jciCD) for cars without a CD drive. MMUI no longer waits for it at start-up; its CD screen waits for the service by itself.

## Why

For cars without a CD drive: the CD service starts at boot, and MMUI waits for it before it starts. MMUI's own CD screen already waits for the CD service by itself, so the MMUI-level wait can go once the service is off; this package changes both together.

## What it changes

| File | How | Why |
|---|---|---|
| `/jci/sm/sm.conf` | xml-node | CD service off at boot, it never resets the board; MMUI no longer waits for it |
| `/jci/sm/sm_WCP.conf` | xml-node | CD service off at boot, it never resets the board; MMUI no longer waits for it |

`xml-node` edits address single nodes by XPath; `3way` edits are small diffs against the stock file. The Store merges them with every other installed package, refuses a real clash, and takes them back out on uninstall. No stock file is replaced as a whole.

## Install and uninstall

Install from the Revised Store app on the unit, then restart. Uninstall the same way: after the restart the unit behaves as stock again.

Safety: every change is recorded in the Store's vanilla index, so the boot-loop tripwire reverts it on its own if the unit fails to boot several times in a row. No package edits the boot script above the tripwire line.

## Requires

- `cmu-re-store (>= 0.13.4)`

## Part of

- `cmu-re-speedup-boot-max`

## Develop

```sh
sh test/run.sh                                  # manifest and payload checks
sh tools/mkpkg.sh <version> <rvp-pack> out.rvp   # build the .rvp
```

Releases: a `dev/vN` tag on `develop` gives a dev prerelease, a `vN` tag on `main` a release; CI packs the `.rvp` and attaches it to the GitHub release.

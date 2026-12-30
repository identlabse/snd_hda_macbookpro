# Branch mbp14-2: fixes for the MacBookPro14,2

This branch is davidjo/snd_hda_macbookpro `master` (`1931615`, 14 Nov 2026) with fixes
from open pull requests to that repository and one of our own, put together while
upstream has not merged anything since November. Every commit keeps its original author.

**Tested on one machine only: MacBookPro14,2 (13", 2017, four Thunderbolt 3 ports, Touch
Bar, T1; codec subsystem `0x106b3600`), Fedora 45, kernel 7.3.11.** Other models share
parts of this code (0008 changes the SSM3515 amplifier path used by MacBookPro13,x and
14,x), but nothing here was run on them. Reports from other models are welcome.

| Commit | From | What |
|---|---|---|
| 1 | PR #238 | install script: strip a `+…` suffix from the kernel version |
| 2 | PR #238 | build on kernel 7.3.6+, where the jack table is a linked list |
| 3 | PR #262 | keep `.probe` in the Apple codec ops (re-probe no longer falls back to the generic driver) |
| 4 | PR #248 | keep all CS42L83 interrupt bits seen while clearing |
| 5 | PR #247 | headphone gone before plug-in detection completes = unplug |
| 6 | PR #249 | resume: run the boot setup again when the codec lost its GPIO setup |
| 7 | PR #245 | wake the codec before taking `i2ccodeblock_lock` |
| 8 | PR #263 | SSM3515 amps: DAC muted while not streaming |
| 9 | ours | `call_jack_callback` copy: gated jack gets its own table entry (as in the kernel's `jack.c`; no caller at the moment) |

## What was tested on the MacBookPro14,2 (30–31 Dec 2026)

- Builds without warnings with DKMS for kernels 7.2.15, 7.3.3 (old jack table) and 7.3.11
  (linked list); compile-only against 7.4.
- Speakers and the internal microphone: as with the previous driver.
- Hibernation (`HibernateMode=shutdown`): sound comes back; the kernel log shows commit 6
  at work: `codec lost its setup (GPIO mask 0x00 direction 0x00, after the boot setup
  0x0f 0x02), running the boot setup again`.
- Runtime power saving (`power_save` 10), 40 minutes idle, then playback and recording: fine.
- Opening and closing the device repeatedly (a tone, pauses of 1 s and 10 s): no clicks.

Not tested yet: headphones and the wired headset microphone (plug/unplug, commits 4 and 5),
suspend to RAM, other models.

## Building

The build process is upstream's (`install.cirrus.driver.sh`, `dkms.conf`): it downloads
the kernel sources for the running version from kernel.org. Our own installer for the
MacBookPro14,2 replaces that step with a signed, cached download; it is not part of this
branch.

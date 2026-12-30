# Branch mbp14-2: fixes for the MacBookPro14,2, tested on Fedora

This branch is [davidjo/snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro)
`master` at [`1931615`](https://github.com/davidjo/snd_hda_macbookpro/commit/1931615d723899f64b352e9e7ed2368c21c49728)
(14 Nov 2026) with fixes from open pull requests to that repository, put together and
tested on one machine while upstream has not merged anything since November. Every
commit keeps its original author; the credit for the fixes belongs to them.

**Tested on one machine only: MacBookPro14,2 (13", 2017, four Thunderbolt 3 ports, Touch
Bar, T1; codec subsystem `0x106b3600`), Fedora 45, kernels 7.2.15, 7.3.3 and 7.3.11.**
Other models share parts of this code (commit 8 changes the SSM3515 amplifier path used by
MacBookPro13,x and 14,x), but nothing here was run on them. Reports from other models and
distributions are welcome.

## Commits

| # | Pull request | Author | What |
|---|---|---|---|
| 1 | [#238](https://github.com/davidjo/snd_hda_macbookpro/pull/238) | Riccardo Setti | install script: strip a distribution suffix (`+…`) from the kernel version |
| 2 | [#238](https://github.com/davidjo/snd_hda_macbookpro/pull/238) | Riccardo Setti | build on kernel 7.3.6+, where the jack table is a linked list |
| 3 | [#262](https://github.com/davidjo/snd_hda_macbookpro/pull/262) | Carlos Piarpusan | keep `.probe` in the Apple codec ops: a re-probe no longer falls back to the generic driver |
| 4 | [#248](https://github.com/davidjo/snd_hda_macbookpro/pull/248) | lbonvarl | keep all CS42L83 interrupt bits seen while clearing |
| 5 | [#247](https://github.com/davidjo/snd_hda_macbookpro/pull/247) | lbonvarl | a headphone gone before plug-in detection completes counts as an unplug |
| 6 | [#249](https://github.com/davidjo/snd_hda_macbookpro/pull/249) | Daniel Betz | resume: run the boot setup again when the codec lost its GPIO setup (supersedes [#220](https://github.com/davidjo/snd_hda_macbookpro/pull/220)) |
| 7 | [#245](https://github.com/davidjo/snd_hda_macbookpro/pull/245) | Igor Araújo | wake the codec before taking `i2ccodeblock_lock` (runtime power saving) |
| 8 | [#263](https://github.com/davidjo/snd_hda_macbookpro/pull/263) | Daniel Wagner | SSM3515 amps: DAC muted while not streaming (pops and crackle) |
| 9 | new in this branch | MacBookPro14,2 review | `call_jack_callback` copy: a gated jack's callbacks get the gated jack, as in the kernel's `sound/hda/common/jack.c` (the copy has no caller at the moment, so no change at run time) |

Considered and not taken: [#243](https://github.com/davidjo/snd_hda_macbookpro/pull/243)
(conflicts with #245), [#251](https://github.com/davidjo/snd_hda_macbookpro/pull/251) and
[#260](https://github.com/davidjo/snd_hda_macbookpro/pull/260) (larger changes of
behaviour, waiting for upstream review), and the other fixes for 7.3.6
([#242](https://github.com/davidjo/snd_hda_macbookpro/pull/242),
[#250](https://github.com/davidjo/snd_hda_macbookpro/pull/250),
[#256](https://github.com/davidjo/snd_hda_macbookpro/pull/256),
[#258](https://github.com/davidjo/snd_hda_macbookpro/pull/258)), since commit 2 is one of them.

## What was tested (30–31 Dec 2026)

Machine and system: MacBookPro14,2, Fedora 45 (installed as Workstation, niri session,
PipeWire with WirePlumber), DKMS signing the module with its own key
(`/var/lib/dkms/mok.key`), LUKS + btrfs, hibernation with `HibernateMode=shutdown`.

- Builds without warnings through DKMS for kernels 7.2.15, 7.3.3 (old jack table) and
  7.3.11 (linked list); compile-only against 7.4 (defconfig).
- Speakers and the internal microphone: as with the previous driver.
- Hibernation: sound comes back; the kernel log shows commit 6 at work: `codec lost its
  setup (GPIO mask 0x00 direction 0x00, after the boot setup 0x0f 0x02), running the boot
  setup again`.
- Runtime power saving (`power_save` 10), 40 minutes idle, then playback and recording: fine.
- Opening and closing the device repeatedly (a generated tone, pauses of 1 s and 10 s):
  no clicks.

Not tested yet: headphones and the wired headset microphone (plug/unplug, commits 4 and
5), suspend to RAM, other models, other distributions.

## Building on Fedora

The tests above used the same driver sources, built by DKMS with an installer of our own
for the MacBookPro14,2 on Fedora: it downloads the kernel.org tarball for each kernel
version once, checks its signature (Greg Kroah-Hartman's and Linus Torvalds' keys) and
keeps only `sound/hda`. That installer is not part of this branch (yet).

With this branch's own scripts, as upstream's README describes (it lists the packages for
Fedora, Ubuntu, Arch and Void):

    sudo dnf install gcc kernel-devel-$(uname -r) make patch wget dkms
    git clone -b mbp14-2 https://github.com/identlabse/snd_hda_macbookpro.git
    cd snd_hda_macbookpro
    sudo ./install.cirrus.driver.sh -i      # through DKMS: rebuilt for new kernels
    sudo reboot

Then choose "Analog Stereo Duplex" as the sound profile. To remove:
`sudo ./install.cirrus.driver.sh -r`. `modinfo -n snd_hda_codec_cs8409` should then point to the DKMS module, not into
`kernel/sound/` (the stock driver).
Note that upstream's script downloads the kernel sources for every build without checking
a signature. This path with this branch was not run on the test machine.

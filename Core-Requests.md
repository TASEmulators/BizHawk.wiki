This page documents various emulator core candidates and specific user requests for systems.

TODO merge in [Yoshi's list on GitLab](https://gitlab.com/TASVideos/BizHawk/-/snippets/1890492)

## (3DO) 4DO
- https://sourceforge.net/p/fourdo/code/HEAD/tree/trunk http://fourdo.com
- C# (net40); GPLv2

## (3DS) Citra
- https://github.com/citra-emu/citra https://citra-emu.org
- C++; GPLv2+
- Issues:
	- [#3180](https://github.com/TASEmulators/BizHawk/issues/3180)
- Notes:
	- Citra has its own rerecording tools and Citra movies are acceptable on TASVideos.

## (Amiga) FS-UAE or WinUAE
- https://github.com/FrodeSolheim/fs-uae https://fs-uae.net (fork of http://winuae.net)
- C/C++; GPLv2
- Issues:
	- [#2003](https://github.com/TASEmulators/BizHawk/issues/2003)

## (Atari 2600) Atari2600Hawk or Stella
Tracking as [#2001](https://github.com/TASEmulators/BizHawk/issues/2001).

## (Atari 5200) Altirra or Atari800
Tracking as [#3317](https://github.com/TASEmulators/BizHawk/issues/3317).

## (Atari ST) Hatari
Tracking as [#3795](https://github.com/TASEmulators/BizHawk/issues/3795).

## (BBC Micro) beebjit or BeebEm or B-Em
Tracking as [#2031](https://github.com/TASEmulators/BizHawk/issues/2031).

## (Commodore 64) C64Hawk or VICE
Tracking as [#2002](https://github.com/TASEmulators/BizHawk/issues/2002).

## (Cave Story engine) NXEngine
- https://nxengine.sourceforge.io (source distributed as archives)
- C++; GPLv3

## (Coleco Adam) MAME subset
- can likely copy most Hawk-side code from MAME Arcade core

## (Dreamcast) Flycast or Reicast
Tracking as [#856](https://github.com/TASEmulators/BizHawk/issues/856).

## (Flash) Ruffle
Tracking as [#2032](https://github.com/TASEmulators/BizHawk/issues/2032).

## (IBM PC) 86Box or DOSBox

### 86Box
- https://github.com/86Box/86Box (fork of https://www.pcem-emulator.co.uk/)
- C/C++; GPLv2+
- Issues:
	- [#1673](https://github.com/TASEmulators/BizHawk/issues/1673)
- Notes
	- Standalone program seeing use for TASing already, see [these](https://tasvideos.org/Forum/Topics/20206) two [threads](https://tasvideos.org/Forum/Topics/22316) on TASVideos, and [this thread](https://tasvideos.org/Forum/Topics/23002) for 86Box specifically.

### DOSBox
- https://github.com/schellingb/dosbox-pure (fork of https://dosbox.com/)
- C/C++; GPLv2+
- Issues:
	- [#2547](https://github.com/TASEmulators/BizHawk/issues/2547)
- Core Analysis
	- Early attempts (2010 or so) to add rerecording suggesting it is highly sync unstable.  Situation may have changed since then.  Waterbox highly recommended.
	- In particular, according to Ilari it had a lot of reentrancy with HLE operations, so you could get to a "frame end" while servicing an x86 BIOS call in HLE code, requiring the ability to save and load with different call sequences on the stack.

## (MSX 2/2+) MSXHawk or openMSX
Tracking as [#1288](https://github.com/TASEmulators/BizHawk/issues/1288).

## (NEC PC-8801) QUASI88
- https://www.eonet.ne.jp/~showtime/quasi88/download.html (haven't translated it but this seems to be the original, source distributed as tarballs only)
- again haven't translated it, but GitHub mirrors say C-lang, and RetroArch says 3-clause BSD

## (NEC PC-9801) Neko Project II kai
(the "kai" part literally means mod or remix, we'd probably use "NG" or "X" in English; original emu was linked on [homepage](https://domisan.sakura.ne.jp/article/np2kai/np2kai.html))
- https://github.com/AZO234/NP2kai
- C/C++; MIT

## (Pokémon mini) GB Enhanced+ or PokeMini
Tracking as [#3162](https://github.com/TASEmulators/BizHawk/issues/3162).

## (PS2) PCSX2
Tracking as [#3318](https://github.com/TASEmulators/BizHawk/issues/3318).

## (PSP) PPSSPP
Tracking as [#3536](https://github.com/TASEmulators/BizHawk/issues/3536).

## (Symbian OS) EKA2L1
Tracking as [#3364](https://github.com/TASEmulators/BizHawk/issues/3364).

## (Wii U) Cemu
- https://github.com/cemu-project/Cemu https://cemu.info/
- C/C++; MPL2
- Notes:
	- Recently (August 2022) published as Free Software. Linux port [very much a WIP](https://github.com/cemu-project/Cemu/issues/1).

## (X68000) Virtual X86000
- https://bitbucket.org/kazssym/libvm68k/src https://www.vx68k.org/vx68k
- C++; GPLv3+
- Other emulators:
	- [PX68K](https://github.com/hissorii/px68k) (in Japanese) in C/C++; no license, though the author granted RetroArch distribution rights
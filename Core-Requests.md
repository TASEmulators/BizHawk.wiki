This page documents various emulator core candidates and specific user requests for systems.
Not listed are suggestions for systems we already cover; check [the `Request: New core/port/re-port` label](https://github.com/TASEmulators/BizHawk/labels/Request%3A%20New%20core%2Fport%2Fre-port) to see all discussions.

TODO merge in [Yoshi's list on GitLab](https://gitlab.com/TASVideos/BizHawk/-/snippets/1890492)

## (3DO) 4DO
Tracking as [#3865](https://github.com/TASEmulators/BizHawk/issues/3865).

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

## (CHIP-8) CubeChip-SDL or Cadmium
Tracking as [#4101](https://github.com/TASEmulators/BizHawk/issues/4101).

## (Coleco Adam) MAME subset
- can likely copy most Hawk-side code from MAME Arcade core

## (Dreamcast) Flycast or Reicast
Tracking as [#856](https://github.com/TASEmulators/BizHawk/issues/856).

## (DOOM) Chocolate Doom
Tracking as [#4149](https://github.com/TASEmulators/BizHawk/issues/4149).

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

## (older iOS) touchHLE
Tracking as [#3956](https://github.com/TASEmulators/BizHawk/issues/3956).

## (MSX 2/2+) MSXHawk or openMSX
Tracking as [#1288](https://github.com/TASEmulators/BizHawk/issues/1288).

## (NEC PC-8801) QUASI88
Tracking as [#3809](https://github.com/TASEmulators/BizHawk/issues/3809).

## (NEC PC-9801) Neko Project II kai
Tracking as [#3809](https://github.com/TASEmulators/BizHawk/issues/3809).

## (Pokémon mini) GB Enhanced+ or PokeMini
Tracking as [#3162](https://github.com/TASEmulators/BizHawk/issues/3162).

## (PS2) PCSX2
Tracking as [#3318](https://github.com/TASEmulators/BizHawk/issues/3318).

## (PSP) PPSSPP
Tracking as [#4179](https://github.com/TASEmulators/BizHawk/issues/4179).

## (RPG Maker 2000/2003) EasyRPG Player
Tracking as [#4306](https://github.com/TASEmulators/BizHawk/issues/4306).

## (SCUMM) ScummVM
Tracking as [#3857](https://github.com/TASEmulators/BizHawk/issues/3857).

## (Symbian OS) EKA2L1
Tracking as [#3364](https://github.com/TASEmulators/BizHawk/issues/3364).

## (TI-99/4) TI-99/Sim
Tracking as [#3592](https://github.com/TASEmulators/BizHawk/issues/3592).

## (Wii U) Cemu
- https://github.com/cemu-project/Cemu https://cemu.info/
- C/C++; MPL2

## (X68000) Virtual X68000
Tracking as [#3804](https://github.com/TASEmulators/BizHawk/issues/3804).
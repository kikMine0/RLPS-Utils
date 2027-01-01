# RLPS Utils

A small quality-of-life mod for the [Rayman Legends Private Servers](https://rlps.moonwar.eu).

## Features

- Original RLPS Utils ghost-duration and Ubisoft Connect friend-list patches.
- Original console VIP and DEV emblems in the PC interface, with console-style
  badge positioning and scrolling names. RLPS custom name colors are preserved.
  This is a client-side visual change, inspired by 2sneaky's icon patch.
- Ghosts in Invasion levels, also the ones added by level mods: your personal best
  and the next faster player on the leaderboard race with you (only your own ghost
  if you are first). Your run is
  uploaded when you finish it, and Retry downloads the ghosts again. Dark Rayman
  levels work too.

## Installation

Download the latest .zip from the [releases](https://github.com/kikMine0/RLPS-Utils/releases):
`RLPS-Utils-<version>.zip` for Ubisoft Connect, `RLPS-Utils-<version>-steam.zip` for Steam.
Each one only works with its own game executable. Mods that replace the executable with the
Ubisoft Connect one (such as DRM Removal) do not work together with the Steam .zip.

Open [Rayman Control Panel](https://github.com/RayCarrot/RaymanControlPanel), select
Rayman Legends, click **Manage mods**, then **Install from file** and choose the
.zip.

If you have the standalone Console VIP & DEV Restoration mod installed, remove
it before installing the integrated version. Native FPS is optional.

## FAQ

### Why does RCP warn that this mod modifies sensitive executable files?

The mod changes the game executable for its existing ghost-duration and
friend-list patches and for console-style emblem rendering. The emblem code
only changes local presentation; it does not change server-assigned roles,
player identity, scores or networking.

The Invasion ghosts add about 1.8 KB of code in unused space of the executable,
and the executable is set to load at its fixed address because that code uses
absolute addresses. Ghosts are uploaded to and downloaded from the RLPS server
like the challenge ghosts.

The changes target the Ubisoft Connect and Steam executables of version 1.3.140380, each
with its own .zip. The Steam one has had less testing. Other executable revisions have not
been verified.

### How do i see someone's ghost in an invasion level?

Currently you only see your ghost, and the one of the player after your score.
If the player after you doesnt have a ghost (mabye because of the different platform, or no ghost submitted with the mod) you will only see your ghost.

### Why does it crash when i start it?

Check that you installed the .zip made for your version (Ubisoft Connect or Steam, see Installation).
The Steam version is **tested but not fully supported**, and i do not provide support to pirated versions of the game.


## Authors

- [@kik](https://www.github.com/kikMine0)
- [@Kaan](https://github.com/kaanreal) & @Sneaky



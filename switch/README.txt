DX RUST for Nintendo Switch 0.2.0
=================================

DX RUST (https://github.com/Grissyelda/dx-rust) is Deus Ex rebuilt from the ground up on a modern engine (Rust and
Bevy), running on your own copy of the game. This is its port to a modded Nintendo Switch as homebrew, built with
bevy-horizon (https://github.com/JohnUzoka/bevy-horizon), on DX RUST v0.14.0 and its latest fixes. It needs your own
Deus Ex: Game of the Year Edition for PC (version 1.112fm); no game data is included.

Install
-------
1. Extract the archive to the root of the SD card: it puts dxview.nro, launcher.txt and this file in
   sdmc:/switch/dxview/.
2. Copy your Deus Ex folder (the one holding System, Maps, Textures, Music and Sounds; from Steam it is
   steamapps/common/Deus Ex) to sdmc:/switch/dxview/DeusEx/, so that sdmc:/switch/dxview/DeusEx/Maps/DX.dx is there.
   launcher.txt points the game there; change its GamePath= line if you put it elsewhere. A folder left under another
   name ("Deus Ex") or a level too deep is found too, and if the game finds none it says so on the screen.
3. Start it from the Homebrew Menu in title-override mode (hold R while starting a game) or from a forwarder. It
   needs a game's memory: started from the album it has too little.

Controls
--------
The face buttons go by their letters, as on the Switch: A confirms and B goes back in the menus.
  A jump            B crouch          X use / reload (hold: put away)    Y next weapon
  ZR fire           ZL aim            L / R lean                         Left stick click: walk
  Right stick click: third person (hold: change ammo)
  D-pad up: augmentation wheel (hold), down: flashlight, left / right: belt
  Minus: inventory (hold: goals)    Plus: menu
  B also closes a newspaper's, book's or datacube's text (so does opening the inventory or the menu).
  In a conversation the D-pad moves through the choices, and A or B picks one.
  A on a text box (a computer's login, an ATM, the new game's name) or on Add Note opens the Switch's keyboard.
Settings > Enhancements > Controller has the layout picture, the look sensitivity, the dead zone, Aiming Sensitivity
(the stick's speed through a scope: every choice but Unchanged slows it with the zoom, for sniping), and the new
Gyro Aim and Gyro Speed. Settings > Controls > Controller Bindings changes what each button does.

Touchscreen (handheld; Settings > Touch Controls)
-------------------------------------------------
The Switch's screen is touch-sensitive, and two switches decide what it does. Menu Touch is on to start: in a menu,
a finger moves the cursor to whatever is under it, and tapping again near the same spot presses it - so the screen
can drive the menus, the inventory, computers and save lists, while the controls still work beside it. The same
finger taps the HUD in the game: belt slots, augmentation icons, health, the compass, the ammo and the log.
On-Screen Buttons is off to start, because holding the console can press things on its own; the same screen sets it
to Move + Aim (a floating move stick on the left half, look and fire by dragging on the right, nothing drawn over
the belt) or Buttons (that plus Use, Jump, Crouch, Reload and Zoom drawn where the belt is). Docked, the touch
switches do nothing: the panel isn't the screen then.

Gyro aiming (Settings > Enhancements > Controller)
--------------------------------------------------
Gyro Aim turns the view by tilting the console, the way the big console games do it: a slow aim with the stick and
small corrections by hand, or aiming with the controls alone. Off to start; Gyro Speed sets how far the view turns
for a tilt, and the look follows the game's Invert Mouse Look switch. It works alongside the controls, the touch
screen or both.

Notes
-----
- The first launch compiles the game's shaders as it meets them, so the first minutes stutter; later launches load
  them from the SD card.
- The Switch starts with lean settings (Settings > Enhancements > Performance) and the UI at 150% (Settings >
  Display > UI Scale: 100%, 125% or 150%). HUD Scale Large is the biggest HUD that keeps the belt on screen. The FPS
  Counter is on the Performance list.
- log.txt beside the NRO records each run; include it with bug reports.
- options.txt beside the NRO is optional, for test switches only.

Updates
-------
A few seconds after it starts, the game asks GitHub for a newer release (through the console's internet connection)
and offers it over the menu. Say yes and it downloads while you play, counted at the bottom of the screen; the next
launch runs the new version. Only dxview.nro changes, after its size and checksum are checked; your Deus Ex folder,
settings and saves stay as they are. A no_update_check line in options.txt turns the check off. If you're coming
from 0.1.0, this download is a one-time manual step; from 0.2.0 on, updates come to you.

Known limits
------------
- Played on a Switch so far: the title, the intro, Liberty Island and UNATCO HQ. Other maps should work but are
  untested there.
- The Multiplayer menu opens and its screens work, but playing over the online services or a room is untested on a
  Switch. When the services can't be reached the game says so and offers offline play by address instead.
- Handheld, VSync on: the title and UNATCO HQ hold 60 fps. Liberty Island ran at about 42-48 fps on the previous
  release; not re-timed on this one.
- The intro flyby dips to 30-40 fps while it sweeps the island.

Source
------
This build is DX RUST's port branch, tag switch-v0.2.0 of https://github.com/JohnUzoka/dx-rust-nx (the port's code in
crates/dxview/src/horizon.rs and switch/: build script, patches), with bevy-horizon at commit 2b8a3de
(https://github.com/JohnUzoka/bevy-horizon, branch splash), whose patches/mesa-switch/ and nvk/BUILD_INFO name the
Mesa it carries. DX RUST is free software under the GNU GPL, version 3 or later (the LICENSE file in its repository).

Credits: DX RUST by Grissyelda and contributors; the Switch port and bevy-horizon by John Uzoka. Deus Ex is (c)
Eidos Interactive / Ion Storm; no game data is included.

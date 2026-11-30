MECHACRAFT - desktop build
==========================

This is the whole Mechacraft game as a stand-alone Windows program. Every part
model, texture, sound, font and map is packed inside MechacraftGame.exe, so the
game loads from your own disk instead of from the internet.

RUN IT
  Double-click MechacraftGame.exe. The game opens in its own window.

WHAT YOU NEED
  Windows 10 or 11 with the Microsoft Edge WebView2 runtime. It is already
  installed on current Windows systems; if the window stays blank, install
  "Microsoft Edge WebView2 Runtime" from Microsoft and start the game again.

PLAYING
  Single player, building and the tutorial work without an internet connection.
  Multiplayer and cloud features need internet: the game talks to mechacraft.io
  through a small built-in bridge. The files themselves always come from disk.

  Your worlds, blueprints and settings are kept in
  %APPDATA%\MechacraftDesktop - copy that folder to move your progress.

TROUBLESHOOTING
  Nothing appears          Install the WebView2 runtime (see above).
  Graphics look wrong      Update your graphics driver; the game uses hardware
                           WebGL inside WebView2.
  Window frozen            Close the game and start it again. A log from the
                           last self test is written next to the game if you ran
                           MechacraftGame.exe --selftest.
  Want the console         Run the game from a terminal; startup errors print
                           there when the window cannot be created.

FILES
  MechacraftGame.exe       the game (single file, nothing to install)
  README.txt               this file

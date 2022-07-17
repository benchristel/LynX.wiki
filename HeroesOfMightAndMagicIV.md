I'm using Wine to play the Windows version of Heroes of Might and Magic IV on Linux. Installation instructions:

- Buy the game on gog.com
- Download the "offline installer". It's two files, an .exe (which I think exists to prompt you to accept the gog.com TOS) and the actual game (a .bin file)
- `apt install wine`
- `wine --version` (I got `wine-5.0 (Ubuntu 5.0-3ubuntu1)`)
- Run the installer: `wine ~/Downloads/setup_heroes_of_might_and_magic_4_complete_3.0_\(25023\).exe`
- Run the game: `wine ~/.wine/drive_c/GOG\ Games/HoMM\ 4\ Complete/heroes4.exe`
- Problem: the game launches in fullscreen, cannot be switched to windowed mode, and there is a menu bar at the top of the window that pushes the actual game ~10px down, hiding crucial UI elements.
	- Fix: Run `winecfg`. In the "Graphics" tab, check the box for "Emulate a virtual desktop". Set the desktop size to 1024x768.
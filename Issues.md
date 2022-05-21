- Issue: trackpad right click is awkward
	- Fix: switch to two-finger right click in touchpad settings
		- Issue: holding two fingers on the trackpad and clicking with your thumb isn't recognized as a right click
			- Fix: Kludge a physical trackpad button
				- Issue: paper sucks; need wood/plastic and proper double-sided adhesives
- ~~Issue: tap-to-click detects my palm when I'm typing~~
	- Fix: disable tap-to-click - DONE
- ~~Issue: keyboard repeat is too slow~~
	- Fix: keyboard settings - DONE
- ~~Issue: trackpad two-finger scroll is inverted~~
	- Fix: touchpad settings - DONE
- Issue: UI is awkwardly large
	- Possible Solutions
		1. use fractional scaling
			- Issue: causes screen tearing, evident when moving windows around quickly.
				- Fix: wait for Cinnamon to implement fractional scaling.
		1. change display resolution to 1600x1024 or 1400x900 and set user interface scale to normal / 1x with `gsettings set org.cinnamon.desktop.interface scaling-factor 1`
			- Issue: the display is letterboxed
			- Issue: pixels aren't as sharp
	- Decision: change resolution to 1400x900. Once Cinnamon implements proper fractional scaling, use that.
- Issue: Graphics stuttering
	- Similar to this issue. I also have an Intel Iris graphics card: https://forums.linuxmint.com/viewtopic.php?f=59&t=361238
		- Possible solutions:
			1. As suggested in the forum post linked above, I could upgrade to the 5.14 kernel (I have 5.13 currently) by running `sudo apt install linux-oem-20.04d`. SMG suggested running `journalctl -b | grep FIFO` before upgrading. Not sure why, but here is the output:
			   `May 21 09:49:41 lyra systemd[1]: Listening on Device-mapper event daemon FIFOs.` It outputs only this single line.
- Issue: can't use macOS text navigation shortcuts (alt-arrows to move by words, super-arrows to fling)
	- Possible solutions:
		1. Just tolerate the Linux shortcuts. On the Framework laptop, they're not too different. Fn+arrow is like cmd+arrow on a mac. Ctrl+arrow is like option+arrow. The downside of this solution is that the resulting chords are not as comfortable/easy.
		2. Use xkeysnail or similar to remap the key combos. This has the downside that super and alt are physically swapped compared to Mac keyboards, so a solution that works with my muscle memory on the laptop keyboard will not work if I plug in an external Mac keyboard.
			- Fix: buy an external Windows keyboard instead of using my current Mac keyboard.
- Issue: power supply light is always on when the laptop is plugged in, which is annoying when I'm trying to sleep
	- Possible solutions:
		1. Put a sticker over the light
		2. Is there a way to control the light with software?
		3. Open the laptop case and physically disable the LED
		4. Unplug the laptop at night
		5. In BIOS 3.06 there is an option to change the LED brightness: https://knowledgebase.frame.work/en_us/framework-laptop-bios-releases-S1dMQt6F
- Issue: power cable is hard to unplug
	- Possible solutions:
		1. Just wait; it will probably loosen up over time
		2. Buy an Apple USB-C power adapter, or another third-party adapter?
			- Not sure this would help. USB-C cables are probably pretty standardized.
		3. Try plugging the straight-connector end of the power cable into the laptop.
- ~~Issue: can't bind super+space to open the Cinnamon menu~~
	- Possible solutions:
		1. Use a different keybinding?
		2. See this (partial?) fix: https://unix.stackexchange.com/questions/607728/linux-mint-20-cinnamon-how-to-disable-superspace
		3. Use alt+space and disable "window menu" shortcut in System Settings > Keyboard > Shortcuts > Windows > Activate Window Menu
	- Fix: Just tried to set super+space as the shortcut and it worked. It's possible that upgrading to the 5.14 OEM kernel fixed this, though that seems implausible. I am worried that this fix might not be reproducible.
- Issue: pressing `alt` opens the window menu in Firefox, and this interferes with keyboard navigation of text (alt+left and alt+right)
	- Possible solutions:
		1. Don't use Firefox (other apps will have the same problem, though)
		2. Firefox-specific fix: https://support.mozilla.org/en-US/questions/1278533
		3. This only happens with left-alt. I wonder if I could map left-alt to right-alt?
- Issue: two-finger scrolling isn't smooth in Firefox, even with "smooth scrolling" turned on in Firefox's settings. This is most apparent when scrolling slowly.
	- Possible solutions:
		- Don't use Firefox
- ~~Issue: Firefox uses 200% CPU to play a YouTube video, e.g. https://www.youtube.com/watch?v=pxE9jTx9BK4. I hear this depends on the codec. There's some kind of sandbox for the video decoding process that can be removed with an environment variable?~~
	- Fix: upgrading the kernel (`sudo apt install linux-oem-20.04d`) fixed this.
- ~~Issue: Clock uses 24h time format by default.~~
	- Fix: set to 12h format - DONE

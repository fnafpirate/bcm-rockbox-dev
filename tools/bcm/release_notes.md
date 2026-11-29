## bcm-rockbox v2

New ways in, fixes, and more languages.  **iPod exFAT Setup** is now 1.19.

* **Try it first:** Rockbox next to Apple's software on an iTunes-formatted (Windows) iPod -- nothing erased.  Hold
  MENU while the iPod starts for Apple's software; "Restore a backup..." takes Rockbox out again.
* **Keep your iTunes videos:** Convert (and Move to a bigger card) can keep the iPod's iTunes videos -- and music, if
  you like -- with their real names: `Videos/TV Shows/<show>/Season 1/S01E02 <title>.m4v`, `Videos/Movies`,
  `Music/<artist>/<album>`.  **Sort iTunes library...** does the same for an iPod you keep as it is.
* **Languages:** bcm-rockbox's own menus in Spanish, German, French and Japanese too.

* **Themes:** the Rockbox theme site now asks a web browser "are you a person?" before it sends anything, so the
  tool's theme list stopped with *"File contains no section headers"*.  Extras now has **Get themes in browser...**:
  it opens the iPod Video theme page, and each theme `.zip` you download there is offered for the iPod as soon as it
  has downloaded.  **Install from .zip...** installs one you already have.  See the
  [User Guide](../../blob/HEAD/GUIDE.md#10-updating).
* **On the iPod:** MENU three times now always brings back a white screen (or restarts the iPod if it cannot); the
  TV File Browser is gone (the menus stay on the iPod's screen, videos still go to the TV).
* Everything bcm-rockbox does: the [feature list](../../blob/HEAD/GUIDE.md#features-what-stock-rockbox-doesnt-do).

If you already have iPod exFAT Setup, it offers this update by itself the next time you open it.

**Which file do I need?**  Windows 10 / 11: `iPod-exFAT-Setup-win64.exe` -- Windows 7 / 8: `iPod-exFAT-Setup-win32.exe`
-- Linux: `ipod_exfat_setup.py` (Python 3.8+, run with sudo).  Mac is not supported.

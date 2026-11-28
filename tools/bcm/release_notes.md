## bcm-rockbox v2

A fix for **iPod exFAT Setup** (now 1.18).  Rockbox on the iPod is unchanged from v1.

* **Themes:** the Rockbox theme site now asks a web browser "are you a person?" before it sends anything, so the
  tool's theme list stopped with *"File contains no section headers"*.  Extras now has **Get themes in browser...**:
  it opens the iPod Video theme page, and each theme `.zip` you download there is offered for the iPod as soon as it
  has downloaded.  **Install from .zip...** installs one you already have.  See the
  [User Guide](../../blob/HEAD/GUIDE.md#10-updating).
* Everything else is as in v1: see the [feature list](../../blob/HEAD/GUIDE.md#features-what-stock-rockbox-doesnt-do).

If you already have iPod exFAT Setup, it offers this update by itself the next time you open it.

**Which file do I need?**  Windows 10 / 11: `iPod-exFAT-Setup-win64.exe` -- Windows 7 / 8: `iPod-exFAT-Setup-win32.exe`
-- Linux: `ipod_exfat_setup.py` (Python 3.8+, run with sudo).  Mac is not supported.

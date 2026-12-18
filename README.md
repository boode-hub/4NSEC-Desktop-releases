# 4NSEC Desktop: downloads

Windows forensic artifact analysis on your own computer. Portable: no
installer, nothing uploaded. This repository holds the releases only; the
source is kept elsewhere.

## Download

Open **[Releases](../../releases)** and download `4NSEC-portable.zip` from
the newest release (about 18 MB; 50 MB unzipped).

It reads event logs, registry hives, $MFT, $J, Prefetch, LNK, Jump Lists,
Amcache, ShimCache, ShellBags, SRUM, SQLite databases, IIS logs and more,
with output that matches Eric Zimmerman's tools row for row.

Unzip anywhere (a USB stick works) and run `fournsec.exe`. Windows 10 or
11, 64-bit. Works offline.

The programs are not code-signed yet: the first time, Windows may say
"Windows protected your PC". Click "More info", then "Run anyway". Each
release lists the zip's SHA-256 next to it.

## Updates

In the app: settings (the gear, top right), **Check for updates**. It reads
this page's releases, checks the download's SHA-256, replaces the program
and restarts it. Nothing is checked unless you click.

# 1025Dex local source snapshot

The mod manifest identifies this development copy as 1.2.17. Its original README still refers to 1.2.16. The [current project](https://github.com/Bentley734/1025Dex) has newer releases. Keep this snapshot separate from a current installation.

This archive includes Lua modules, data tables, tests, build scripts, notices, and the companion Windows importer source. It excludes all sprite artwork, cries, generated private ROM companion files and game data. Keep your local media backups for an exact restoration. The Windows importer has its own manifest under windows-importer so its Python tools use the exact inputs shipped alongside the GUI. Its build script uses Pillow and PyInstaller.

Run python tools/test_native_encounters.py with Python and Lupa (Lua 5.3) and the project directory named 1025Dex. Some historical package and integration checks expect an older release ZIP, a sibling Gen1Recomp 0.3.54 checkout, Hoennto or a local test harness. See the original tools and [credits](CREDITS.md) before reproducing the legacy setup.

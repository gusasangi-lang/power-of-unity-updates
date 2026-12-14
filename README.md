# Yu-Gi-Oh! The Power of Unity — updates

Unofficial fan project. Yu-Gi-Oh! is a trademark of Shueisha and Konami.

This repository hosts the **in-game updates** of The Power of Unity (PC and Android) and its
changelog. The game itself checks here and downloads small updates by itself:
main menu > the version in the bottom-left corner (What's New), or Options > Game version.

- `manifest.json` in the newest [release](../../releases/latest) tells the game which version is
  newest and where its update file is.
- Update files only contain the parts of the game that changed. The full game is not
  hosted here.
- [CHANGELOG.md](CHANGELOG.md) lists what changed in each version.
- Found a bug? Use **Report a bug** on the game's main menu, or open an
  [issue](../../issues/new?labels=bug) with your game version (shown on the main menu).

`bases/` holds the file lists of each full release, which the update builder compares against.

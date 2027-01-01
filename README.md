# The Temple of Love

**[Download v1.3 for Windows x64 · 185 MiB](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.3/The-Temple-of-Love.zip)**　·　[All releases](https://github.com/drawIG-Studios/The-Temple-of-Love/releases)　·　[Illustrated guide](guide/README.md)　·　[Report a bug](https://github.com/drawIG-Studios/The-Temple-of-Love/issues/new?template=bug_report.yml)

![The Temple of Love main menu](guide/images/menu.jpg)

Every time the temple bell rings, Maya forgets another face. At the pier, archaeologist Leo finds his own handwriting on the passenger list of a ferry buried for centuries.

Follow the spirit stag through the valley, learn Karate, Boxing or Judo, and fight your way through 30 gates. Choose three of 26 spells to take into battle. The choice you make at the pier changes the ending.

## Play on Windows

1. Download **The-Temple-of-Love.zip** from the links below. GitHub’s **Code → Download ZIP** and automatic source archives contain this repository’s pages and guides only.
2. Right-click the downloaded ZIP, choose **Extract All**, and open **The Temple of Love.exe**. Keep its PCK file in the same folder. The game runs offline.
3. Try **Practice Gate 1** to learn the controls, or choose **New Game** to start the story. Press **F1** for help.

The default renderer needs OpenGL 3.3. On integrated graphics, start with **Performance** and a **30 FPS** limit. In v1.3, open **Settings → Graphics → Advanced** to try Vulkan, then restart. If Vulkan fails to start, launch **OpenGL.cmd** from the game folder and select OpenGL again.

## Windows downloads

| Version | What changed | Game ZIP | Checksum |
|---|---|---|---|
| [v1.3](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/tag/v1.3) | The River Remembers, voiced memories and Vulkan | [Download · 184.6 MiB](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.3/The-Temple-of-Love.zip) | [SHA-256](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.3/The-Temple-of-Love.zip.sha256) |
| [v1.2](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/tag/v1.2) | Custom graphics, combat poses and the new opening | [Download · 180.5 MiB](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.2/The-Temple-of-Love.zip) | [SHA-256](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.2/The-Temple-of-Love.zip.sha256) |
| [v1.1](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/tag/v1.1) | Sera’s letters, save slots and parry counters | [Download · 180.5 MiB](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.1/The-Temple-of-Love.zip) | [SHA-256](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.1/The-Temple-of-Love.zip.sha256) |
| [v1.0](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/tag/v1.0) | The original 30-gate campaign and The Three Vows | [Download · 199.0 MiB](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.0/The-Temple-of-Love.zip) | [SHA-256](https://github.com/drawIG-Studios/The-Temple-of-Love/releases/download/v1.0/The-Temple-of-Love.zip.sha256) |

These are the original unsigned playtest builds. Older archives may contain their original private playtest wording. For a file integrity check, run `Get-FileHash .\The-Temple-of-Love.zip -Algorithm SHA256` in PowerShell in the download folder. Compare the result to the [matching version](SHA256SUMS).

## The River Remembers

![The temple across the lake](guide/images/sera.jpg)

Look for the ticket at the Witness Tree. After every fifth gate, visit the shrine to hear another memory from Sera. Open **Soundtrack** on the title screen for the three instrumental pieces and the story behind drawIG Studios.

[Listen to Leo and Maya](guide/Last-Ferry-Dialogue.mp3) · [Explore the valley map](guide/images/atlas.jpg) · [Download the player guide](guide/Temple-of-Love-Player-Guide.pdf) · [Release notes](CHANGELOG.md)

## Controls

| Action | Default key |
|---|---|
| Move, sprint, look | W A S D, Shift, drag the mouse |
| Strike, heavy attack, kick | J, K, F |
| Guard or parry, evade | L, Space |
| Change target, change camera | Tab, C |
| Cast spells, draw sword | 1 / 2 / 3, H |
| Open Leo’s journal, interact | I, Enter |
| Switch between road and valley, open valley map | F3, F4 |
| Pause or go back, help | Esc, F1 |

Use **Settings → Key bindings** to remap gameplay controls. The [illustrated guide](guide/README.md) covers the first gate, masters, inventory, spells and the dragon ward.

## Help improve the game

[Report a bug](https://github.com/drawIG-Studios/The-Temple-of-Love/issues/new?template=bug_report.yml) · [Suggest an improvement](https://github.com/drawIG-Studios/The-Temple-of-Love/issues/new?template=feedback.yml)

Include your version, gate, steps to reproduce the problem, and the settings you used. Remove personal details before posting screenshots or feedback files. GitHub issues are public.

## Credits

**Aadarsh Pandey** · Director, Founder and Developer · **drawIG Studios**

Made with Godot 4.4.1 and [drawIG](https://github.com/drawIG-Studios/drawIG-game-engine). Dialogue uses synthetic voices. Sera’s new English lines include English and Spanish captions. OpenAI Sound generated her performance, additional effects and the new instrumental score.

[Game credits](Credits.txt) · [Repository license](LICENSE)

Consult each archive’s Credits.txt and notices for its bundled materials. The repository license does not replace third-party terms. Model and voice redistribution permissions remain under review.

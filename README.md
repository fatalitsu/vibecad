# vibeCAD

Designs furniture in AutoCAD through Claude Code. You describe the piece in words, and vibeCAD builds the 3D solids, produces the 2D drawings (views, sections, details, dimensions, title block, parts list) and checks them against drafting rules.

The skill instructions, the rules and the text on the drawings are in Romanian.

## Requirements
- Windows 10 or 11, 64-bit
- AutoCAD 2026 (not LT), running
- Claude Code
- optional: FreeCAD 1.1, for STEP export

## Installation
1. Download the archive from [Releases](../../releases) and extract it to a folder of your own.
2. Open the `vibecad` folder in Claude Code and approve the `vibecad` server.
3. Ask for a piece, for example: `/vibeCAD nightstand 450 × 400 × 550, 18 mm chipboard, one drawer`.

The program is not digitally signed, so Windows may show a warning the first time it runs.

## Settings
Edit `setari.json` to change the names in the title block, the part codes and the font. With `"cod": "-"` all codes stay "-"; with `"cod": "auto"` they are numbered automatically.

## Limitations
- The rules are for guidance only. The drawings are not guaranteed to comply with any standard and must be checked by a person before manufacturing.
- Hardware is drawn in simplified form. Take the drilling positions from the data sheet of the product you buy.
- It cannot make parts inclined in two planes, turned shapes, or fronts drawn open.

AutoCAD is a registered trademark of Autodesk, and Claude belongs to Anthropic. This project is not affiliated with either company.

## Rights
© 2026 fatalitsu. All rights reserved.

The program may be downloaded and used free of charge. Redistributing, modifying or selling it is not permitted without the author's consent. It is provided as is, without any warranty.

The bundled libraries keep their own licences, included in the archive (`LICENTE.txt`).

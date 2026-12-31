# Origin of the files in this folder

| File | Origin | Licence |
|---|---|---|
| `DejaVuSans.ttf`, `DejaVuSans-Bold.ttf` | DejaVu fonts (https://dejavu-fonts.github.io/), copied on 2026-12-14 from `X360FrameWork/examples/demo/assets` (the same files the framework demo uses) | Bitstream Vera / DejaVu licence: free to use, embed and redistribute with the licence text; the fonts may not be sold on their own. Full text in `DejaVu-LICENSE.txt` |
| `DejaVu-LICENSE.txt` | Copyright file shipped with the fonts | |

Keep `DejaVu-LICENSE.txt` next to the fonts wherever they are distributed (`tools/build.sh xenon` copies the whole folder to
`builds/Replay/assets`).

The launcher draws every other picture (system logos, backgrounds) from Salvia's own `assets\` folder at run time; nothing
from RetroBat or EmulationStation is copied.

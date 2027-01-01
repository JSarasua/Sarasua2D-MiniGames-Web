# Mini Games

Two team games that run in the browser. **[Play here](https://jsarasua.github.io/Sarasua2D-MiniGames-Web/)**,
on a computer with a mouse. Nothing to install and no account.

- **Hero Line Wars**: lead a hero, hold your lane, and send enemies down the other team's.
- **Stronghold**: build towers against marchers, and send your own.

Play alone with computer players, or with up to 15 others.

Every match starts with 20 seconds to look around, learn an ability and shop. Press `Enter` to start sooner:
online, once everyone has. Nobody can send anyone in the first 20 seconds after that. `Escape` opens a menu with the size of the interface and the way out.

The page records how matches go, to balance the games: the heroes, levels, items, abilities, income, how
long it took and who won. It records no names, addresses or room codes. The results after a match have a **Review** page, where you can
say how it was and write a comment, which is only kept once you press Send. **Stop recording** in the first menu turns
it off.

## Playing with friends

1. Pick a game, then press **Host online**. You get a code of four letters.
2. The others pick the same game, type the code and press **Join**.
3. Everyone picks a side, and the host starts. The computer plays the empty places.

Whoever leaves can come back with the same code. If it says that a room has another version, everyone
should refresh the page.

## Hero Line Wars

The third page of enemies ends in game enders, which take most of a team's lives if they get through. After 40 minutes
all enemies get stronger every minute.

| | |
|---|---|
| Right-click | Walk there, or attack |
| `Q` `W` `E` `R` | Use an ability, then left-click a target if it needs one |
| `O`, then an ability or `T` | Learn it, or a little of every attribute, until your points are spent |
| `0`, or **Send enemies** | Enemies to send. Each raises your income for good |
| `Tab`, or a click on a shop | Buy items and training while your hero is near |
| `1` to `6` | Use an item |
| Right-click an item while a shop is open | Sell it |
| `A` / `S` / `H` | Attack on the way / stop / hold |
| `9`, or **Team** | Your teammates' level, income, kills and deaths, and how their income grew |
| Click a teammate's hero | Look at their stats, abilities and items |
| `Shift`-click Attributes | Spare points go there by themselves |
| Mouse over an ability, item, stat or enemy | What it does. Hold `Shift` for the details, or always show them, in the `Escape` menu |
| Click beside an open shop | Close it |
| `W` `A` `S` `D`, once chosen in the menu | Move the camera. Abilities are on `Q` `E` `R` `F` then, attack on `G` and stop on `,` |
| `Space` | Back to your hero. Hold it to stay with them |

## Stronghold

| | |
|---|---|
| `Z`, or **Send** | Send a marcher. Each raises your income for good |
| `X`, or **Raise** | Better stronghold, marchers and towers |
| A tower button, then a free place | Build it |
| Click a tower | Upgrade or remove it |

## Credits

Made by JSarasua. The font, heroes, most enemies and everything in the world are drawn by the game itself.

The icons are from [game-icons.net](https://game-icons.net), made by [Lorc](https://lorcblog.blogspot.com) and
[Delapouite](https://delapouite.com), under [Creative Commons BY 3.0](https://creativecommons.org/licenses/by/3.0/)
([what came with them](licenses/game-icons.txt)). The game recolors them and leaves out their background.

The bosses of Angel Arena are pictures by the artists of [Dungeon Crawl Stone Soup](https://crawl.develz.org), from
[github.com/crawl/tiles](https://github.com/crawl/tiles), under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

The sounds are by [Kenney](https://kenney.nl), [rubberduck](https://opengameart.org/users/rubberduck),
[StarNinjas](https://opengameart.org/users/starninjas), [artisticdude](https://opengameart.org/users/artisticdude),
[JaggedStone](https://opengameart.org/users/jaggedstone), [VishwaJai](https://opengameart.org/users/vishwajai) and
[Ogrebane](https://opengameart.org/users/ogrebane),
from [OpenGameArt.org](https://opengameart.org), under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).

The music is Another August, Lifewave 2k, November Snow and Vaporware by The Cynic Project
([cynicmusic.com](https://cynicmusic.com), [pixelsphere.org](https://pixelsphere.org)), from
[OpenGameArt.org](https://opengameart.org/users/cynicmusic) and also under CC0.

It is built with, and contains parts of:

| | License |
|---|---|
| [Emscripten](https://emscripten.org) | [MIT or University of Illinois/NCSA](licenses/emscripten.txt) |
| [musl](https://musl.libc.org) | [MIT](licenses/musl.txt) |
| [LLVM libc++ and compiler-rt](https://llvm.org) | [Apache 2.0 with LLVM exceptions](licenses/llvm.txt) |
| [stb_image and stb_image_write](https://github.com/nothings/stb) | [MIT or public domain](licenses/stb.txt) |
| [stb_vorbis](https://github.com/nothings/stb) | [MIT or public domain](licenses/stb-vorbis.txt) |
| [miniaudio](https://miniaud.io) | [MIT No Attribution or public domain](licenses/miniaudio.txt) |

The games themselves are free to play here. Their code is not open source.

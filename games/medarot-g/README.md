# Medarot G (Game Boy Advance) - English translation patch v1.0

**Medarot G** (メダロットG) is a 2002 Medabots robot-battling action game for the Game Boy Advance, released only in Japan in two versions, Kabuto and Kuwagata. Koishimaru goes to Densuke Land, teams up with a new Medabot and fights two-on-two robattles in its tournament. The English version calls it **Medabots G**.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. Nobody on the project is a professional translator. Please **don't upload it to romhacking sites** (romhacking.net and the like).

> **Most of the game has not been tested in normal play.** Normal play was tested only through the first qualifier. The ending was seen only in test copies with the battles skipped. Keep more than one save.

![Title screen, original and English](images/title.png)

![A story scene, original and English](images/story.png)

![The opening of Densuke Land, original and English](images/referee.png)

![Team setup, original and English](images/team.png)

![Medal select, original and English](images/medal.png)

**What is in English**

* Both versions: dialogue, menus, button hints, name labels, windows, story pictures, the title logo, the opening movie's names and the staff credits.
* Names follow the official English Medabots releases where one exists.

**How it was made**

* Claude translated the game from the Japanese. A separate reviewer compared it with the Japanese, and the problems found were fixed and checked again.
* The title logo was redrawn with Codex.
* The main naming choices and the title logo were decided by a person.

**How to patch**

1. Get your own copy of the original Japanese ROM for your version (8 MiB, revision 0):

   | Version | Game code | Original CRC32 | SHA-1 | Patch | Patched CRC32 |
   | --- | --- | --- | --- | --- | --- |
   | Kabuto | `AGHJ` | `B107C73D` | `cf0ab638d344ea74db39018163b12256583d556f` | `medarot-g-kabuto-en-1.0.bps` | `1D3EEC9E` |
   | Kuwagata | `AGIJ` | `14E3EBCC` | `4f54d7bd915aa90496725ea3928b8a0d93bc5e49` | `medarot-g-kuwagata-en-1.0.bps` | `F6855BCA` |

2. Apply the patch to the clean Japanese ROM with Floating IPS, beat or ROM Patcher JS.
3. Keep the `.gba` extension.

**Download:** [Kabuto patch](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/medarot-g-kabuto-v1.0) · [Kuwagata patch](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/medarot-g-kuwagata-v1.0).

**Known issues and limits**

* **Normal play was tested only through the first qualifier.** The finals, the ending, the staff credits, the second chapter and the scenes after it were seen only with test shortcuts that skip the battles. That shows those screens display, not that the game can be played through to them. Please report anything that stops you or looks wrong.
* The "Keep on robattling?" window was never seen in play.
* The scripted play test saw 55 of 1011 message pictures (5.4%).
* Link-cable play (robattles and parts trading) and real hardware have not been tested.
* The opening movie still scrolls MEDAROT in English letters, and the faint MEDAROT on the game over screen is unchanged.
* 18 part names are shortened to fit their boxes. The last staff heading reads "All Fighters" for "All Medafighters".
* Readings of some staff names in the credits may be wrong.
* Start a new game. Saves made with the Japanese game have not been tested.

**Secrets**

* The search for a developer menu or hidden button combinations was only partial; none was found.

**Changelog**

* **v1.0**: first release.

**Credits**

Original game by Imagineer and Natsume.

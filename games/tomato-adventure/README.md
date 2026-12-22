# Tomato Adventure (Game Boy Advance) - English translation patch v1.0.1

**Tomato Adventure** (トマトアドベンチャー) is AlphaDream's 2002 RPG, published by Nintendo only in Japan. In the Ketchup Kingdom, King Abira's Super Kara-Cooker is meant to let kids stay kids forever, and DeMille sets out through his country's towns, fighting with Gimmicks: toy-like weapons that each have their own timing game.

> **Please read:** this is a **revision of the English fan translation v1.1.1** by Unknown W. Brackets and contributors. The revision was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the revision is a professional translator. Please **don't upload it to romhacking sites** (romhacking.net and the like).

![Title screen, original and English](images/title.png)

![Opening broadcast, original and English](images/01-news.png)

![The king's speech, original and English](images/02-king.png)

![The Kara-Cooker, original and English](images/03-machine.png)

![The broken TV, original and English](images/04-tv.png)

![Button prompt, original and English](images/05-challenge.png)

![Load screen, original and English](images/06-load.png)

![Menu, original and English](images/07-menu.png)

![Gimmick screen, original and English](images/08-gimmicks.png)

![Items, original and English](images/09-items.png)

**What this revision does**

* Every dialogue, menu, item, enemy, battle and tutorial line was compared with the Japanese, and about 650 dialogue lines and 200 other entries were changed from v1.1.1.
* The museum shop sign was redrawn as MUSEUM SHOP. The engine and the other graphics, including the title logo, are v1.1.1's.
* The first Abira fight could freeze when both side puppets fell while Abira could not yet be targeted. The freeze is fixed.
* One five-safe puzzle had no answer that fit all its clues, and the first safe was always accepted. Each puzzle now has one answer.

**How it was made**

* Claude checked the fan translation against the Japanese line by line and edited it. A separate reviewer checked an early build, and the problems found were fixed.
* Screens were compared in an emulator, and the story's event scripts and scripted fights were run, many of them by jumping straight to the scene.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: Tomato Adventure (Japan), game code `AGLJ`, revision 0, 8 MiB, CRC32 `E37CA939`, SHA-1 `80f7968343e49e4d8a22afc2771ef26564506f17`.
2. Apply the patch to the clean Japanese ROM (not to an already patched one) with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `0DA9EAEB`.
3. Keep the `.gba` extension.

**Download:** `tomato-adventure-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/tomato-adventure-v1.0.1).

**Secrets**

* The ROM holds developer test content: a small test menu (easy, normal, hard and check entries) and test events. No button input that reaches them was found.
* No sound test, level select or cheat code was found. Button combinations at power-on and on the title screen were tried; other inputs were not tried exhaustively.

**Known issues**

* **The game has not been played through from start to finish.** The later chapters, from Oystown to the ending, were never walked: their scenes and fights were run by jumping to them. Their story scripts match the Japanese game apart from where the text is stored and the safe fix, but walking routes, puzzles and unlocks there have no play test. Keep more than one save, and please report anything that stops you.
* Link battles were tested with two emulators, not two consoles.
* The patch has not been tried on real hardware.
* Keep a separate save for this version and back up older saves. The Japanese game can misread names made in the English version. Emulator save states from other builds may not work, so load your in-game save.

**Changelog**

* **v1.0.1**: the villa greeting reads "Welcome to (name)'s villa!", "Droppers" is capitalised throughout one scene that had it in lower case, and four messages that scrolled away too early now fit their box.
* **v1.0**: first release of the revision.

**Credits**

Original game by AlphaDream and Nintendo. Based on [Tomato Adventure English v1.1.1](https://github.com/unknownbrackets/tomatotrans/releases/tag/v1.1.1) by Unknown W. Brackets and contributors, including DeMille's translation, CrazyMLC's graphics and Tomato's early work. Their license notice is in [Upstream-LICENSE.md](Upstream-LICENSE.md).

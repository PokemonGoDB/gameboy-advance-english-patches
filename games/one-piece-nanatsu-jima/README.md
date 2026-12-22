# One Piece: Nanatsu-jima no Daihihou (Game Boy Advance) - English translation patch v1.0.1

**From TV Animation One Piece: Nanatsu-jima no Daihihou** (ワンピース ナナツ島の大秘宝, "The Great Hidden Treasure of Nanatsu Island") is a One Piece RPG released by Banpresto only in Japan in 2002. Luffy's crew reaches the Grand Line and goes hunting for treasure across the islands of Nanatsu.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. Please **don't upload it to romhacking sites** (romhacking.net and the like).

![Title screen, original and English](images/title.png)

![Opening warning, original and English](images/warning.png)

![Prologue, original and English](images/prologue.png)

![Attack banners, original and English](images/banners.png)

![Camp menus, original and English](images/camp.png)

![Status effects, original and English](images/status.png)

**What is in English**

* Dialogue, signs, menus, battle text, item names and descriptions, parrot hints and recipes, maps, the title and prologue, status labels, attack banners and the staff credits.
* Kept in Japanese on purpose: the kana in the official ONE PIECE logo, the PSYGONG company logo, and the hiragana and katakana pages of the name keyboard.

**Manor parrot passwords**

The manor parrot event asks for a password. Type one of these on the ABC page, in either letter case. The Japanese passwords also still work.

| English | Japanese meaning |
| --- | --- |
| `7ISLES` | "to the Seven Isles" |
| `OKAMON` | the nickname Okamotocchi |
| `MELLO♡` | "mellorine love" (the heart is on the ABC page) |

**How it was made**

* Claude translated the game from the Japanese. A separate reviewer compared the menu, item, move, boot and staff text and every main message against the Japanese, and the problems found were fixed.
* Every main message was drawn in the game's dialogue box to check that it fits.
* The judgement calls were put on a decision page with screenshots, and I decided each one by hand.

**How to patch**

1. Get your own copy of the original Japanese ROM: game code `AO7J`, revision 0, 8 MiB, CRC32 `FD4CE9C8`, SHA-1 `7f1448b7f9d71e9701162749766cd3374b2965d8`.
2. Apply the patch to the clean Japanese ROM (not to an already patched one) with Floating IPS, beat or ROM Patcher JS. The patched ROM's CRC32 is `C7A96215`. It is 64 KiB larger than the original.
3. Keep the `.gba` extension.

**Download:** `one-piece-nanatsu-jima-en-1.0.1.bps` on the [release page](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/one-piece-nanatsu-jima-v1.0.1).

**Secrets**

* The game holds a developer menu (map, event, flag, item and more). It was opened by editing memory in an emulator. No button input that reaches it in normal play was found.

**Known issues**

* **The game has not been played through from start to finish.** All 423 story events were started from the developer event list, but many were not watched to the end: about 60% of their messages were seen in the scene itself. The final fight, the ending and the credits were run the same way, with fights won by editing memory. Every line of dialogue was also checked in the game's text box. Moving from one scene to the next in normal play has no play test. Keep more than one save, and please report anything that stops you.
* A serial card code, link play and real hardware have not been tested.
* Some graphics data (the first 2 MB of the game file and the field map tiles) was not drawn out and searched for leftover Japanese.
* Item sorting is unchanged from the Japanese game, so English item names are not sorted A to Z.
* Start from your in-game save or a new game. Emulator save states from other builds can show scrambled colors.

**Changelog**

* **v1.0.1**: a line of Sanji's reads correctly in its scene, the Eye of Xiquiripat has its proper name when obtained, and the capitals in Old Tunnel and the key and purse messages are consistent. The testing note above was corrected: v1.0's page overstated how much of the story events had been seen.
* **v1.0**: first release.

**Credits**

Original game by Banpresto. One Piece by Eiichiro Oda / Shueisha, Fuji TV and Toei Animation.

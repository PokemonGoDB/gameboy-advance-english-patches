# Game Boy Advance English patches

English translation patches for Japanese Game Boy Advance games.

> **Please read:** these translations were made or revised **with AI** (see individual game pages for credits), as a
> hobby project. A person (me) decided every judgement call (names, sensitive terms, departures from the literal
> text) before release. Nobody on the project is a professional translator. Please **don't upload these patches to
> romhacking sites** (romhacking.net and the like).

[Browse the full catalog on Retro Retold](https://retroretold.com/gameboy-advance/) to check compatible versions and apply patches in your browser.

Featured game guides · [Medarot G Kabuto](https://retroretold.com/gameboy-advance/medarot-g-kabuto/) · [Medarot G Kuwagata](https://retroretold.com/gameboy-advance/medarot-g-kuwagata/)

## Patches

| Game | System | Version | Patch | Original ROM (CRC32) | Patched ROM (CRC32) |
| --- | --- | --- | --- | --- | --- |
| [Black Black: Bura Bura](games/black-black/README.md) (Capcom's 2002 monster-raising dungeon RPG) | Game Boy Advance | [1.0.2](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/black-black-v1.0.2) | BPS | `05A4303E` | `264D9851` |
| [DemiKids: Book of Ice](games/devil-children-koori/README.md) (Atlus's 2003 demon-collecting RPG; most of the story is untested in play) | Game Boy Advance | [1.0](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/devil-children-koori-v1.0) | BPS | `AD80D5F9` | `C2CDD7D4` |
| [Medarot G](games/medarot-g/README.md) (Imagineer and Natsume's 2002 Medabots action game; Kabuto and Kuwagata; most of the game is untested in normal play) | Game Boy Advance | 1.0: [Kabuto](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/medarot-g-kabuto-v1.0), [Kuwagata](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/medarot-g-kuwagata-v1.0) | BPS | `B107C73D` / `14E3EBCC` | `1D3EEC9E` / `F6855BCA` |
| [One Piece: Nanatsu-jima no Daihihou](games/one-piece-nanatsu-jima/README.md) (Banpresto's 2002 One Piece RPG) | Game Boy Advance | [1.0.1](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/one-piece-nanatsu-jima-v1.0.1) | BPS | `FD4CE9C8` | `C7A96215` |
| [Tomato Adventure](games/tomato-adventure/README.md) (AlphaDream's 2002 RPG with Gimmick battles; a revision of the v1.1.1 fan translation) | Game Boy Advance | [1.0.1](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases/tag/tomato-adventure-v1.0.1) | BPS | `E37CA939` | `0DA9EAEB` |

Each game's page lists what's translated, how it was made, known issues and technical notes. The patch files are on
the [Releases](https://github.com/PokemonGoDB/gameboy-advance-english-patches/releases) page.

## How to patch

1. Get your own copy of the original ROM listed on the game page. Check its CRC32 against the table: a different revision won't work.
2. Apply the patch with [Floating IPS](https://www.smwcentral.net/?p=section&a=details&id=11474), beat, or
   [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). BPS patches check the source ROM and refuse the
   wrong one.
3. Keep the `.gba` extension.

No ROMs are distributed here.

## Bug reports

If you find leftover Japanese, cut-off text or a crash, open an issue that names the game, the version and where it
happened. A save state or screenshot helps.

## See also

The [Game Boy](https://github.com/PokemonGoDB/gameboy-english-patches) and
[WonderSwan](https://github.com/PokemonGoDB/wonderswan-english-patches) English patches, and
[retroretold.com/gameboy-advance](https://retroretold.com/gameboy-advance/), which lists who is translating which
Game Boy Advance game.

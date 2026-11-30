# White Diamond (PlayStation) English translation v1.0

An unofficial fan translation patch for **White Diamond** (ホワイトダイアモンド).
It contains only the changes to the game's disc image, not the game: you need your own
disc image of **White Diamond (Japan)**.

White Diamond is a fantasy romance action RPG with dating mechanics. Ralph, a newly made
knight, has two months in a neighbouring kingdom, a promise to his king to be home when they
end, and a legend of a Black Dragon coming back to life. How he spends those two months, and
with whom, decides how the story ends.

**[Download the patch (v1.0)](https://github.com/suddenlythis/white-diamond-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" height="300" alt="The title screen: the White Diamond logo, a heroine holding a sheaf of flowers, PUSH START BUTTON and the copyright lines.">
  <img src="screenshots/03-black-dragon.png" height="300" alt="The opening: the man in red armor who calls himself the Black Dragon.">
</p>

## Progress

Version 1.0: the script, the menus and the pictures with text are translated.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game had a narrow font for numbers and capitals. Lowercase letters were added to it and all English text is drawn with it, 26 letters to a line. Long lines continue on a further page of the same box, broken at the end of a clause |
| Dialogue and narration | Done | All of it: the main story, all eight heroines' events and endings, the townsfolk's day-by-day lines, the Guild jobs and the dungeons. About 41,400 text boxes |
| Menus and system text | Done | Status, equipment, items, options, the heroine profiles, save and load, shops, the Guild counter, the world map, the memory-card messages |
| Items, monsters and places | Done | Every item, weapon, armor and gem with its description, every monster and every place name. About 1,900 strings in all |
| Pictures with text | Done | 58 pictures redrawn in English: the title screen and its menu, the menu headings and tabs, the status page and profile labels, the hint lines, the date banner, the date card, and the staff roll with every heading and name |
| Memory card | Done | The save title shows in English in the console's memory card screen |
| Tested on | DuckStation | Not tested on real hardware. See [Technical](#technical) |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 25 November 1999, Japan only |
| Publisher | Escot |
| Developer | Dual (PlayStation version), from the 1997 Windows game by SystemSoft and Studio Tron |
| Character art | Kia Asamiya (character refinement, as the staff roll credits him) |
| Platform | PlayStation |
| Product code | SLPS-02352 |
| Disc | [Redump entry](http://redump.org/disc/45918/) |

It was never released outside Japan, and this is the first time it has been released in English.

**The story.** On the road to the Kingdom of Lancewell, the envoy party Ralph travels with is
cut down by a man in red armor who calls himself the Black Dragon and carries off their cargo,
a black orb. Ralph is left for dead and wakes three days later in the village of Maisforest.
He has two months in Lancewell ahead of him, the Month of the Lion and the Month of the Maiden,
and a promise to his king to be home when they end. Behind the attack lies an old legend: a
Black Dragon, a White Dragon, and the four knights who sealed one with the help of the other.

**How it plays.** Each day has a morning, an afternoon and a night, and the week has seven days
named after colours. What happens depends on the day and the time of day: people are in
different places and have different things to say, and events happen only on certain days and
at certain times. You walk the village, the castle town and the country around them, talk to
people, and take jobs from the Adventurers' Guild that send you into forests, ruins and caves
to fight in real time with sword and gem magic. Eight young women live their own lives on the
same calendar: who you visit, what you say and what you give them decide who comes to trust
you, and each of them has her own story and her own endings.

**The heroines.** Ristain of the flower garden, Claire the young archaeologist, Mell of the
vineyard, Syuna the swordswoman, Mue in the hospital, Elle the elf, Laila of the tower, and
Altina, the princess, who also goes about town as Tina. Their voices are Chisa Yokoyama,
Mifuyu Hiiragi, Hoko Kuwashima, Maria Kawamura, Shiho Kikuchi, Konami Yoshida, Kikuko Inoue and
Yuri Shiratori.

## Screenshots

| | |
|---|---|
| ![The title menu: Game Start, Continue, Options.](screenshots/02-title-menu.png) | ![The opening: Ralph shouts 'Wait, you!!' at the man in red armor.](screenshots/04-opening.png) |
| ![Mell in Maisforest: 'I really thought Mister Ralph would be the stronger one...'](screenshots/05-mell.png) | ![Ristain's morning greeting, with the choice 'I'm feeling great now.' / 'Not fully recovered yet.'](screenshots/06-choice.png) |
| ![The status page: Village of Maisforest, Lion 1, White; Ralph with 400 G, his levels and a Short Sword.](screenshots/07-status.png) | ![Ristain's profile, the DATA page: Born, Height, B/W/H, Ideal, Home, Family.](screenshots/08-profile.png) |
| ![The village of Maisforest with the date banner 'Day 1'.](screenshots/09-maisforest.png) | ![The date card shown when the time of day changes: Lion 22, White, p.m.](screenshots/10-date-card.png) |
| ![A gift: 'Gave Ristain a gift: Flower seedlings.'](screenshots/11-gift.png) | ![The Adventurers' Guild counter: 'What's Guild work?', 'What jobs are there?', 'Leave the Guild'.](screenshots/12-guild-counter.png) |
| ![Sophie at the Guild: 'A job you could manage... right now, the bandits are about it.'](screenshots/13-guild-offer.png) | ![The weapon shop's list, from Short Sword 400G to Leather Robe 1,500G, and 'Don't buy anything'.](screenshots/14-weapon-shop.png) |
| ![Ralph swings his sword at a Bandit on the mountain road, with the enemy's name plate 'Bandit'.](screenshots/15-battle.png) | ![The world map with its list: Lancewell castle town, Bridge city of Fayle, Village of Maisforest, Emerald Resort, Lancewell Castle.](screenshots/16-world-map.png) |
| ![Master Domingo at his desk in the trading post: 'Would you sell me your Experimental gem for 1,900 Gold?', with Sell / Never mind.](screenshots/17-master-domingo.png) | ![The staff roll: CHARACTER VOICES.](screenshots/18-staff-roll.png) |
| ![Ralph raises his sword against a Bandit.](screenshots/19-battle-bandits.png) | ![The boss Brun on the mountain road, with Ralph's HP running low.](screenshots/20-boss.png) |

## How to Patch

Short version: patch your `.bin` with the `.xdelta` file, keep the file name, and open your
usual `.cue`.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game, or load an in-game save from your memory card. A save state made on the
Japanese game keeps the old program and text in memory, so boot the game fresh instead.

## About this translation

**Tone.** The translation keeps the tone of the original: a light fantasy romance with gentle
humour and an earnest hero, which turns serious where the story does.

**Voices.** Each character keeps the voice the Japanese gives them, from Mell's "Mister Ralph"
and "Big Sis Ristain" to the princess's formal speech and Tina's freer one. Lines that echo or
answer earlier lines use the same words, so a promise made in the first week sounds the same
when it is kept in the last.

**Names.** The heroines' names are spelled as the game's manual and its own profile screen
spell them in Latin letters: Ristain, Claire, Mell, Syuna, Mue, Elle, Laila and Altina. Other
names are the patch's own readings.

| Name in the patch | Japanese | Note |
|---|---|---|
| Ralph | ラルフ | The hero, a knight of Robant |
| Lancewell, Robant | ランスウェル, ローバント | The kingdom of the stay, and Ralph's own country |
| Maisforest | マイスフォレスト | The village where Ralph wakes |
| Lucion, Sheel | ルシオン, シール | The captain of the Mage Guard and his fairy |
| Dick | ディック | The talkative half-elf |
| The Black Dragon, the White Dragon | 黒竜, 白竜 | The two dragons of the legend |

**The calendar.** The two months are the Month of the Lion and the Month of the Maiden, of 28
days each. The days of the week are named after colours, and the week starts on a White Day:
White, Purple, Red, Blue, Green, Yellow, Black.

**No honorifics.** There are no Japanese honorifics. How people address each other is carried
by the wording instead: "Sir Knight", "Mister Ralph", "Sir Ralph", "Big Sis Ristain".

**Voices.** The Japanese voice acting is kept.

AI was used to assist with the code and translation.

## What is in English

- All dialogue and narration: the main story, the eight heroines' events and endings, the
  townsfolk, the Guild jobs, shops, inns and the flea market.
- Menus and system messages: the status menu, equipment, items, options, the heroine
  profiles, save and load, and the memory-card messages.
- Item, weapon, armor and gem names and descriptions, monster names, place names and the
  date displays.
- Pictures with text, redrawn in English: the title screen's menu (the katakana subtitle under
  the logo was removed, since the logo already reads "White Diamond"), the headings and tabs of
  the status menu, the profile, option, save and load screens, the labels of the status page,
  the hint line "Cancel button: back", the date banner on the field screen, the date card shown
  when the time of day changes, and the staff roll with all its headings and names.
- The save title in the console's memory card screen.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game
stores and draws its text. Nothing about the rules, the story, the calendar or the content was
changed.

Text
- English text is drawn with the game's own narrow font, to which lowercase letters were
  added. A line of dialogue holds 26 letters, and a box three lines under the speaker's name.
- Text that comes out longer than the Japanese continues on a further page of the same box,
  with the speaker's name shown again, broken at the end of a clause.
- Text that no longer fitted its place was moved and the game's references to it updated. Map
  files that grew are stored in the unused filler file at the end of the disc, and the text of
  the main program that did not fit is kept in a small bank of memory loaded with it.

Interface
- The option, equipment, profile and dialog labels were realigned for the English words.
- The banner that names a map on entering it holds 28 letters, the monster name plate in battle
  17, and the world map's place list and label 25.
- The date banner on the field screen reads "Day 14" where the Japanese had the day number and
  the character for "day".
- After Tina's secret is out, her name label reads "Altina", as in the Japanese.
- The flea-market collector's prices are written in ordinary digits with a comma, like the
  shops'.

## Not translated

- The developers' scenario selector, which cannot be reached in normal play.
- The slot number that follows the save title in the console's memory card screen. The title
  itself reads "W.Diamond".
- The small handwritten captions on the concept sketches behind the staff roll, kept as
  artwork.

## Known issues

- The font is fixed-width: every letter has the same slot.
- The item list shows 19 letters of a name, so a few long names have a short form in the list:
  the five volumes of the Book of Alastor appear as "Book of Alastor 1" to "5". Dialogue keeps
  the full titles.
- An item's or a piece of equipment's description is a single line, as in the Japanese game.
- The slot tags on the status page read "Wpn", "Arm" and "Gem" for want of room.
- On the two holidays the status page shows 13 letters of the place name before the holiday's
  name, and a save slot shows 16 letters of the place name.
- The date card labels the halves of the day "a.m." and "p.m.".

If you find a problem, please open an issue and say where in the game and on which day it
happened.

## Technical

- The patch changes one file, the disc image's single data track. The patched image is the
  same size as the original.
- The patch is made against the Redump image and will not apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so boot the
  game fresh after patching. In-game saves on a memory card work.
- Tested on DuckStation. Not tested on real hardware.
- Seen in English: the opening and the first days, the menus, saving and loading, the shops, a Guild
  job from the offer to the payout, a battle with its two bosses, gifts, the flea market, the
  reveal in the castle, the fight in the tower, the endings of Ristain and Altina with the
  staff roll, and the last scenes of eight other endings.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-11-29 | First release. Full script, menus, item, monster and place names, pictures with text |

---

This is an unofficial, non-commercial fan work. White Diamond and everything in it belong to
their owners. The patch contains no game data that can be used without an original disc image.

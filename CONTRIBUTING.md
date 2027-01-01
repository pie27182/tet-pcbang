# Working on it

For all parts. What a part is for, and what does not belong into it, is at the top of its README.

## Rules

1. **The original is the measure.** What happens in a game, when, and what the players see is as in `Tet4.exe` 1.3.4.
   That program is never changed. Browser and desktop are equal: neither has anything that the other lacks.
2. **Nothing is made up.** A rule or a message needs evidence: the client first (an address such as 0x00459B20, a text, a
   picture), then old pages and recordings, if they leave no doubt. What is ours because nothing was found is marked
   *ours* in [RULES.md][rules].
3. **New things are off.** A season, an event or an option changes nothing for those who have not turned it on.
4. **The past stays.** What players have is counted from all records anew, in every server. So another number in the rules
   or another price changes what happened long ago, and servers with different rules disagree. A new rule holds from a
   date on, and every server has to have it by then.
5. **One thing, one place.** A rule is in one part, and the others use it. Parts use only what is above them in the
   [table](README.md#the-parts). Nothing is installed but Python or Node, and Pillow where pictures are made.
6. **Not into a repository:** files of the game, what is made of them (code, pictures, recordings), passwords, keys.
7. **Short.** Plain words, names that explain themselves, no comment on the obvious, nothing that is not needed now.

## Where to change what

| | |
|---|---|
| backgrounds, posters, blocks, sounds, layouts | a season: [tet-art/seasons][seasons] |
| twice the TP for an evening, a gift, news, a poll | no code: `./pcbang admin`, see [gate] |
| what a game brings, prices, goods, grades, missions | [naegong]: `settings.py`, `goods.txt`, RULES.md |
| another kind of event | [naegong]: `Event` and `bring` in `match.py` |
| how pieces turn, what a clear sends | [mino]: `tables.json`; [web]: `rules.js`, `items.js`, `modes.js` |
| a message or its order | [hgwire]: `messages.txt`, PROTOCOL.md |
| what a server answers | [gate]: `channel.py`, `game.py`, `friends.py`; what the client sees of it: `views.py` |
| how servers find each other and stay even | [bang] |
| the browser client | [web]; its English words: `english.js`, `words.js` |
| start, keys, friends and English for the original | [launch]; the words: `launch/english/` |
| the web site | [site]; what it asks for: `site.py`, `board.py` in [gate] |
| how the bot plays | [bot] |

## What the original cannot do without a change

- **Show what is not in its files.** A season may replace any picture, sound or layout that is there, in the same size. Words
  inside `Tet4.exe` and `HgKor3.dll`, new windows, modes, items and messages are program.
- **Sell new goods.** Their names and pictures are in the client's own catalogue, `ShopDataList.xml`. A season can replace
  that too, but its text is Hangame's, so do not publish it. Goods of the catalogue that the shop does not sell are in
  `[events]` of `goods.txt`.
- **Get a season from a server.** Each player lays it over a copy of the game. For browsers the operator does it once for all.

## More than one part at a time

    ./pcbang install bot launch site        all parts into parts/, each a git repository
    cd parts/naegong && git switch -c mine  change something; the others use it at once
    ./pcbang test naegong bang gate         the part and those that use it; no name: all
    ./pcbang run                            http://localhost:8080

The tests of a part on GitHub take the others from their `main`. So merge in the order of the table, from the top down.

A commit has a short subject in the imperative, then what changed and the evidence. To see what the original does, run it
against your own server: [DEBUGGING.md][debugging].

[mino]: https://github.com/pie27182/tet-mino
[hgwire]: https://github.com/pie27182/tet-hgwire
[naegong]: https://github.com/pie27182/tet-naegong
[bang]: https://github.com/pie27182/tet-bang
[gate]: https://github.com/pie27182/tet-gate
[launch]: https://github.com/pie27182/tet-launch
[web]: https://github.com/pie27182/tet-web
[bot]: https://github.com/pie27182/tet-bot
[site]: https://github.com/pie27182/tet-site
[rules]: https://github.com/pie27182/tet-naegong/blob/main/RULES.md
[seasons]: https://github.com/pie27182/tet-art/tree/main/seasons
[debugging]: https://github.com/pie27182/tet-hgwire/blob/main/DEBUGGING.md

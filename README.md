# tet-pcbang

PC방: Hangame Tetris of 2012 without Hangame, and without a main server. The original game, `Tet4.exe` 1.3.4, stays
as it is and is the measure for everything here. Who has a copy plays with it, who has not plays in the browser, in
the same rooms and with the same account.

Anybody may keep a server. All servers are equal, always connected, and each has everything: players, nicknames,
내공, TP, things, friends. If one goes, the others go on; if only one is left, everything works there.

**Here:** what the whole is, its rules, and the script that puts a server together. **Not here:** code of the parts.
Who wants to change something begins with [CONTRIBUTING.md](CONTRIBUTING.md): the rules for all parts, and where what is.

## The parts

Each is a repository of its own, `tet-` and its name, and does one thing. It uses only what is above it.

| | what it is | language | uses |
|---|---|---|---|
| [mino] | the field, the pieces, what a clear sends | Python | |
| [hgwire] | the messages of `Tet4.exe` and their cipher | Python | |
| [gibo] | 기보: the signed record of a game or a purchase | Python | mino |
| [naegong] | 내공, TP, shop, missions: what a player has, counted from records | Python | gibo |
| [bang] | 방: a server's records, and the links to all others | Python, SQLite | gibo, naegong |
| [gate] | the lobby, rooms, shop and friends, for the original and for browsers | Python | bang, hgwire |
| [launch] | starts the original, unchanged; `Tet4Launcher.exe` is built by GitHub | Python | |
| [web] | the game in the browser, nothing to download | JavaScript | |
| [art] | makes the browser's pictures and sounds of your copy of the game; seasons | Python | |
| [bot] | a player that is a program | Python | mino, hgwire |
| [site] | the page for players: play, download, rankings, schools, boards | JavaScript | |

    Tet4.exe ── launch ──┐                      ┌── gate, bang ── browsers
    bot ─────────────────┼── gate, bang ════════┤
    browsers ── web ─────┘                      └── gate, bang ── Tet4.exe

## Play

- In the browser: open the address of a server.
- With the original: [download the launcher](https://github.com/pie27182/tet-launch/releases/latest).

## Keep a server

On Linux with Python 3.10 or later, git and, for browsers, a copy of the original game:

    git clone https://github.com/pie27182/tet-pcbang && cd tet-pcbang
    ./pcbang install                        everything into this folder
    ./pcbang art /path/to/the/game          for browsers
    ./pcbang new play.example.org           a key, and the line for the others
    ./pcbang run --tls-cert cert.pem --tls-key key.pem

Without the last two options it listens for this computer only, to try it: `./pcbang new 127.0.0.1`.
`./pcbang update` gets what is new. What players have is in `place/`: keep a copy of it, and the key to yourself.

`./pcbang admin` has the commands of the operator, such as gifts and news.

To join others, give them your line. Everybody puts the same lines into `place/places`, in the same order, and the
servers find each other. Take only people whom you trust: a server says who won the games there. [bang] and [gate]
say more, also about ports.

## Seasons and events

Without them everything is as in the original.

A **season** is a folder of pictures, sounds and the like that take the place of the game's: a new background, a poster
in the shop. The same one is for both clients: `./pcbang art /path/to/the/game parts/art/seasons/winter` for browsers, and
the button **Season...** of the launcher for the original, on a copy, with the same `Tet4.exe`. [How to make one][seasons]

An **event** lets games bring more for a time, as the original did in the evenings. It goes to all servers by itself:

    ./pcbang admin event NICKNAME tp 2 2027-02-05T20:00 2027-02-05T23:00
    ./pcbang admin notice "Twice the TP until 11"

## Is it a blockchain?

Of it we have what a game needs. Every game and purchase is a record with a signature, each points to the last one of
every player in it, and anybody can count from the records who has what. What a blockchain adds is for strangers who
do not trust each other, and costs fees and waiting. There is nothing to sell here: 내공 and TP only come from
playing.

[ORIGINAL.md](ORIGINAL.md) has what we know about the original, and from where. No file of the original game is in any
of these repositories.

[mino]: https://github.com/pie27182/tet-mino
[hgwire]: https://github.com/pie27182/tet-hgwire
[gibo]: https://github.com/pie27182/tet-gibo
[naegong]: https://github.com/pie27182/tet-naegong
[bang]: https://github.com/pie27182/tet-bang
[gate]: https://github.com/pie27182/tet-gate
[launch]: https://github.com/pie27182/tet-launch
[web]: https://github.com/pie27182/tet-web
[art]: https://github.com/pie27182/tet-art
[bot]: https://github.com/pie27182/tet-bot
[site]: https://github.com/pie27182/tet-site
[seasons]: https://github.com/pie27182/tet-art/tree/main/seasons

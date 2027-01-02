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

- In the browser: open the address of a server, such as https://tet4server.duckdns.org. It shows the web site: log in there, with a new
  ID or your own, and press PLAY.
- With the original: [download the launcher](https://github.com/pie27182/tet-launch/releases/latest).

## Keep a server

On Linux with Python 3.10 or later, git and, for browsers, a copy of the original game:

    git clone https://github.com/pie27182/tet-pcbang && cd tet-pcbang
    ./pcbang install                        everything into this folder
    ./pcbang art /path/to/the/game          for browsers
    ./pcbang new play.example.org           the first server; to come to others see below
    ./pcbang run --tls-cert cert.pem --tls-key key.pem

Then the web site is at https://play.example.org and the game at https://play.example.org/play/, with no other web
server. `Tet4.exe` comes by the ports 10455 and 15000 to 15010. All of them and 443 have to be open. Only root and the
service below may listen on 443; `--web-port 8080` takes another port, and `--site FOLDER` another web site.

`art` takes the English words on the pictures from [launch], which needs Pillow 10.1 or later. It also fetches the
pictures of the original web site, once, and keeps them in `original-site/`: keep a copy of it, or put yours there, and
nothing is fetched.

Without the two `--tls-` options it listens for this computer only, to try it: `./pcbang new 127.0.0.1`, then
http://localhost:8080. `git pull && ./pcbang update` gets what is new; if [art] or [launch] has changed, run `art` again.
What players have is in `place/`: keep a copy of it, and the key to yourself.

`./pcbang admin` has the commands of the operator, such as gifts and news.

### More servers

One line brings in a new server. On any that is there already, while it runs:

    ./pcbang invite                         a line, good once and for a week: send it to one person

and that person, after `install` and `art`, in place of `new`:

    ./pcbang join LINE play.friend.example
    ./pcbang run --tls-cert cert.pem --tls-key key.pem

All servers hear of it, connect to the new one by themselves, and it gets everything that they have. Nobody keeps a list.
Each server was let in by another, back to the first, and `./pcbang places` shows it.

- **The first one is gone?** Nothing has to be done. What it has signed stays true, the next one takes over the channel, and
  each server may still invite others. If a single one is left, everything works there, and who comes back catches up.
- **One channel for all.** Players of all servers meet in it. It is with the server that came first of those that are
  there. The next channel is shown when 1,500 are in.
- **Invite only whom you trust.** A server says who won the games there, and with its records one can try passwords.
  So there is no way in without an invitation.
- **Somebody cheats, or is gone for good?** `./pcbang doubt PLACE`: it is out, and whom it let in. With a day after it, such as
  `2027-02-01`, what it has sealed since then does not count either. This holds if it came in through you, directly or not.
  Otherwise it holds once most of those say so whom the same server let in, two at least. `./pcbang trust PLACE` takes it back.
- **Another address?** `./pcbang move new.example.org`, and the others hear it.

Keep a copy of `place/key` of the first server somewhere safe. With that alone in `place/`, and an invitation from any
other, `join` brings it back as what it was, with all the records. Who steals the key can throw out everybody. Servers from before, with the same lines in `place/places`, go on as they are: they have all been there
from the start. `place/arenas` is not needed any more. Update all of them before the first invitation.

[bang] has the rules and why they are so, [gate] the ports.

### As a service

It starts with the computer, and certbot renews the certificate. With the folder above in `/srv/tet`, the home of a user
`tet`, and as root:

    NAME=play.example.org
    cp /srv/tet/tet-pcbang/tet.service /etc/systemd/system/ && systemctl daemon-reload
    certbot certonly --standalone -d $NAME
    cat > /etc/letsencrypt/renewal-hooks/deploy/tet.sh <<END
    #!/bin/sh
    install -d -o tet -m 700 /srv/tet/tls
    install -o tet -m 600 /etc/letsencrypt/live/$NAME/fullchain.pem /etc/letsencrypt/live/$NAME/privkey.pem /srv/tet/tls
    systemctl try-restart tet
    END
    chmod +x /etc/letsencrypt/renewal-hooks/deploy/tet.sh && /etc/letsencrypt/renewal-hooks/deploy/tet.sh
    systemctl enable --now tet

Certbot needs port 80 for a moment each time, so it has to be open and nothing else may use it. The server starts again
with a new certificate, about every two months, and games that are going on then are lost.

### Bots

So that somebody is always there to play with. A bot waits in the lobby for an invitation, or in a room of its own
for whoever comes in, and plays about as well as that player. Needs Python 3.11 or later. As root, with the service above:

    runuser -u tet -- /srv/tet/tet-pcbang/pcbang install bot
    cp /srv/tet/tet-pcbang/tet-bot@.service /etc/systemd/system/ && systemctl daemon-reload
    systemctl enable --now tet-bot@Robo1 tet-bot@Robo2

The name after the `@` is its nickname, 3 to 12 letters and digits, which nobody has on any of the servers. It makes its
account by itself. In the game, on the channel of this server, everybody can have it as a friend and invite it to a room.
To give it a room of its own, where it waits for whoever comes: `/w Robo1 create`, then `/w Robo1 release`, so that others can
tell it what to do, too. [bot] has the other commands. Options for all bots can be in `place/bots`; with
`--controller NICKNAME` there they listen to you alone.

`systemctl status 'tet-bot@*'` shows them, `systemctl disable --now tet-bot@Robo2` takes one away. They start again with the
server, so `./pcbang update` and a restart of `tet` is all for them, too; but then they are in the lobby and have to be
told again. Without the service: `./pcbang bot Robo1`.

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

# The original

What the new parts lean on. *client*: read in `Tet4.exe`. *site*: pages of tetris.hangame.com in the
copy of January 2012 (`tetris-season2-20120125`), with the day the Wayback Machine took them.
*press*: found on the web. The full rules are in [tet-naegong](https://github.com/pie27182/tet-naegong/blob/main/RULES.md),
the protocol is in [tet-hgwire](https://github.com/pie27182/tet-hgwire/blob/main/PROTOCOL.md).

| Fact | Source | Used in |
|---|---|---|
| A day begins at 06:00 | client, text 5260; site, `event/attendance.nhn`, 2011-02-08; `rank/multirank.nhn` updates at six | `gibo`: days |
| A bar of pure gold in the shape of a block was the prize for turning up every day | site, `event/attendance.nhn`, 2011-02-08 | |
| 26 grades, 초보 to 절대신 at 80,000 | site, `guide/exgrade.nhn`, 2012-01-25 | `naegong` |
| Up to 고수 nobody loses, up to 초인 in part, from 패왕 fully | the same page | `naegong` |
| A school gets 1% of what its players gain, losses do not count, new on the 1st | site, `rank/schoolrank.nhn?tabinfo=intro`, 2009-03-27 | |
| The school contest was monthly from March 2009, with trophies for the first three | the same page; [press](https://www.etoday.co.kr/news/view/214006), 2009-03-11 | |
| In a PC방 one played with more: super host, unlimited hold, six next pieces | site, `event/pcbang.nhn`, 2012-01-25 | the name |
| The league of 2009 held its qualifiers in PC방 of eight regions, for 고수 and 300 games | site, `league/` | later: tournaments |
| The client judges a game itself, and its host's client says whether it counts | client, `CTetJudge`, 0x005721F3 | `gate`: whose figures count |
| A bag has one of each of the seven | client, 0x004e7840 | `mino` |
| TP buy items, clubs of thirty days, emblems and titles; what was sold for real money could be given to others | client, `ShopDataList.xml` | `naegong`: the shop |
| A combo of 10 or 13, a thousand or ten thousand wins open an emblem and a title | client, its pictures | `naegong`: missions |
| Who clears two lines at once with a Happy Cube in them wins it, and a hammer opens it | client | `naegong` |
| The profile shows a school, and the player's place in it | client, 0x0047C1D0 | `gate` |
| 타임이벤트: every evening from 8 to 11 twice the 내공 or twice the TP, as the player chose | client, `Images/event_5month/popup_02.PNG`, `Tet4Channel/images/popup/doubleevent/` | `naegong`: events |
| 타임서비스: at the same hours 2 to 4 times the 내공 by a throw of darts; later 1.2 to 3 times and more TP, by the games of the day, 10 to 60 | client, `Images/timeservice/PopupTimeServiceBG.png`, `…BG3.png`, `PieBoard.png` | |
| For the lunar new year, 10 to 24 February, fifty games brought emblems and a title for 0 TP | client, `Tet4Channel/images/Event/1223_Popup.png`, `ShopDataList.xml` | `naegong`: goods of events |
| A click on a poster in the shop does what a text file says: nothing, a web page, or an offer | client, `Shop/Banner/BannerAction.ini`, 0x0052A3F0 | `art`: seasons |
| Friends and whispers were with Hangame's messenger, `gms.hangame.com` | client, `CasualComm.dll`, 0x004D4D90 | `launch` and `gate` |

**The date of Season 2.** The copy's README says 19 November 2011. NHN's own
[press release](https://navercorp.com/media/pressReleasesDetail?seq=27804) about the update, with
Painting, TP, emblems and the Happy Cube, is of **23 November 2009**.

The Wayback Machine could not be reached while this was written, so the site's pages were checked only
in the copy.

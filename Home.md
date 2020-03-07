Welcome to the quake-stats wiki!

A start to plot down the roadmap, and what do release in what order, and when.

## MVP1 - Release later half of March(?)
* 2 pagetypes: **list page** (players) + **player page** (detailed stats).
* Select list in header to change view range (seasons)
* Filter out dmm4 games
* Flags - how do we assign a country flag to a ![](https://www.quakeworld.nu/wiki/images/c/ce/Flag_pl.gif) player? Talked about manually assigning, possibly even via an open form for anyone to assign flag to anyone.

### List page 
* Daily activity chart showing amount of games per day past ~30 days. Interactive header element. 
* Main table with sortable columns for `Flag, Player, # of Games, # of Opponents, Win%, FPG%, LG ACC%, Last recorded game`

### Player page
* Top level stats: `# of Games, # of Opponents, winrate%, frags-per-game%, lg acc%, most played map`
* Medals in 6 categories and 4 unlockable tiers ([Overview](http://blaps.se/qw/stats/header.html) | [Definitions](https://docs.google.com/spreadsheets/d/1MtQ4TF3g6XuyTUSiPRXAMdRMo1TNdlhjRzY3nLNS1j8/edit#gid=0)) 
* Recent games table (8 rows) - how to navigate to older games?
* Opponents table (all rows)
* Maps table (all rows)

## MVP2 - Release May(?)
* 'Yesterdays breaking news' ticker flashing highlights from yesterday.
* TBD

## MVP3 - Release fall 2020
* Ability to toggle dmm3/dmm4
* TBD

# Links
**Data demo**:
http://stats.blaps.se:3020/

**Design spec** - interactive prototype (2 pages):
https://projects.invisionapp.com/share/AFVJG0P8WG7#/screens/400615946

**Animated SVG medals and icons:**
http://blaps.se/qw/stats/header.html

**Fonts**
http://blaps.se/qw/stats/qwstats-fonts.zip

**Font sizes and colors**
http://blaps.se/qw/stats/gfx_wad.png

# Backlog
* Global selector to filter games on matchtag ('How many of these games were tourney games?')
* winrate over time: in opponents table, in player row you see say Jan winrate: 44%, Dec winrate: 43%, Nov winrate: 40%. Or instead of this a little bar chart with winrate over time, or just +4% in the last 6 months
# powerPlay
## Ressources
* ```/rankings/{countryCode}/powerplay/seasons/{seasonId}``` -> Get power play rankings for a country or global rankings.

⚠ You can't call the current ```seasonId```, the season has to be finished ⚠

* ```/rankings/{countryCode}/powerplay/seasons``` -> Get list of power play seasons for a country or global rankings.

> https://developer.brawlstars.com/#/documentation

## URL
* https://api.brawlstars.com/v1/rankings/global/powerplay/seasons
* https://api.brawlstars.com/v1/rankings/global/powerplay/seasons/105

## Events
Duelinggs Beetles

## Output
* Seasons
```yaml
---
items:
- id: '56'
  startTime: 20191028T180000.000Z
  endTime: 20191111T180000.000Z

[...]

- id: '104'
  startTime: 20210830T180000.000Z
  endTime: 20210913T180000.000Z
- id: '105'
  startTime: 20210913T180000.000Z
  endTime: 20210927T180000.000Z
paging:
  cursors: {}
...
```

* Season 104
```yaml
---
items:
- tag: "#LVRRYPV"
  name: "STMN | bobby\U0001F3AD"
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000005
  trophies: 1945
  rank: 1
  club:
    name: "Inner Mortis\U0001F608"

[...]

- tag: "#20CCR0R98"
  name: Tamicake
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000014
  trophies: 1638
  rank: 200
  club:
    name: 举糕糕
paging:
  cursors: {}
...
```

## Stats
XXX games from the global ranking are powerPlay games:
* YYY are soloRanked
* ZZZ are teamRanked

AAA different teams are in the battlelogs of the global ranking.
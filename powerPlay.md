# powerPlay
## Ressources
* ```/rankings/{countryCode}/powerplay/seasons/{seasonId}``` -> Get power play rankings for a country or global rankings.

⚠ You can't call the current ```seasonId```, the season has to be finished ⚠

* ```/rankings/{countryCode}/powerplay/seasons``` -> Get list of power play seasons for a country or global rankings.

> https://developer.brawlstars.com/#/documentation

## URL
* https://api.brawlstars.com/v1/rankings/global/powerplay/seasons
* https://api.brawlstars.com/v1/rankings/global/powerplay/seasons/105
## Output
* Seasons
```yaml
---
items:
- id: '56'
  startTime: 20191028T180000.000Z
  endTime: 20191111T180000.000Z
- id: '57'
  startTime: 20191111T180000.000Z
  endTime: 20191125T180000.000Z
- id: '58'
  startTime: 20191125T180000.000Z
  endTime: 20191209T180000.000Z
- id: '59'
  startTime: 20191209T180000.000Z
  endTime: 20191223T180000.000Z
- id: '60'
  startTime: 20191223T180000.000Z
  endTime: 20200106T180000.000Z
- id: '61'
  startTime: 20200106T180000.000Z
  endTime: 20200120T180000.000Z
- id: '62'
  startTime: 20200120T180000.000Z
  endTime: 20200203T180000.000Z
- id: '63'
  startTime: 20200203T180000.000Z
  endTime: 20200217T180000.000Z
- id: '64'
  startTime: 20200217T180000.000Z
  endTime: 20200302T180000.000Z
- id: '65'
  startTime: 20200302T180000.000Z
  endTime: 20200316T180000.000Z
- id: '66'
  startTime: 20200316T180000.000Z
  endTime: 20200330T180000.000Z
- id: '67'
  startTime: 20200330T180000.000Z
  endTime: 20200413T180000.000Z
- id: '68'
  startTime: 20200413T180000.000Z
  endTime: 20200427T180000.000Z
- id: '69'
  startTime: 20200427T180000.000Z
  endTime: 20200511T180000.000Z
- id: '70'
  startTime: 20200511T180000.000Z
  endTime: 20200525T180000.000Z
- id: '71'
  startTime: 20200525T180000.000Z
  endTime: 20200608T180000.000Z
- id: '72'
  startTime: 20200608T180000.000Z
  endTime: 20200622T180000.000Z
- id: '73'
  startTime: 20200622T180000.000Z
  endTime: 20200706T180000.000Z
- id: '74'
  startTime: 20200706T180000.000Z
  endTime: 20200720T180000.000Z
- id: '75'
  startTime: 20200720T180000.000Z
  endTime: 20200803T180000.000Z
- id: '76'
  startTime: 20200803T180000.000Z
  endTime: 20200817T180000.000Z
- id: '77'
  startTime: 20200817T180000.000Z
  endTime: 20200831T180000.000Z
- id: '78'
  startTime: 20200831T180000.000Z
  endTime: 20200914T180000.000Z
- id: '79'
  startTime: 20200914T180000.000Z
  endTime: 20200928T180000.000Z
- id: '80'
  startTime: 20200928T180000.000Z
  endTime: 20201012T180000.000Z
- id: '81'
  startTime: 20201012T180000.000Z
  endTime: 20201026T180000.000Z
- id: '82'
  startTime: 20201026T180000.000Z
  endTime: 20201109T180000.000Z
- id: '83'
  startTime: 20201109T180000.000Z
  endTime: 20201123T180000.000Z
- id: '84'
  startTime: 20201123T180000.000Z
  endTime: 20201207T180000.000Z
- id: '85'
  startTime: 20201207T180000.000Z
  endTime: 20201221T180000.000Z
- id: '86'
  startTime: 20201221T180000.000Z
  endTime: 20210104T180000.000Z
- id: '87'
  startTime: 20210104T180000.000Z
  endTime: 20210118T180000.000Z
- id: '88'
  startTime: 20210118T180000.000Z
  endTime: 20210201T180000.000Z
- id: '89'
  startTime: 20210201T180000.000Z
  endTime: 20210215T180000.000Z
- id: '90'
  startTime: 20210215T180000.000Z
  endTime: 20210301T180000.000Z
- id: '91'
  startTime: 20210301T180000.000Z
  endTime: 20210315T180000.000Z
- id: '92'
  startTime: 20210315T180000.000Z
  endTime: 20210329T180000.000Z
- id: '93'
  startTime: 20210329T180000.000Z
  endTime: 20210412T180000.000Z
- id: '94'
  startTime: 20210412T180000.000Z
  endTime: 20210426T180000.000Z
- id: '95'
  startTime: 20210426T180000.000Z
  endTime: 20210510T180000.000Z
- id: '96'
  startTime: 20210510T180000.000Z
  endTime: 20210524T180000.000Z
- id: '97'
  startTime: 20210524T180000.000Z
  endTime: 20210607T180000.000Z
- id: '98'
  startTime: 20210607T180000.000Z
  endTime: 20210621T180000.000Z
- id: '99'
  startTime: 20210621T180000.000Z
  endTime: 20210705T180000.000Z
- id: '100'
  startTime: 20210705T180000.000Z
  endTime: 20210719T180000.000Z
- id: '101'
  startTime: 20210719T180000.000Z
  endTime: 20210802T180000.000Z
- id: '102'
  startTime: 20210802T180000.000Z
  endTime: 20210816T180000.000Z
- id: '103'
  startTime: 20210816T180000.000Z
  endTime: 20210830T180000.000Z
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
- tag: "#PCPRPJV"
  name: "AQM|Bad Kaoss\U0001F430"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000011
  trophies: 1844
  rank: 2
  club:
    name: TreborVGX
- tag: "#9PCV9L982"
  name: PS | Darkangel
  nameColor: '0xffffce89'
  icon:
    id: 28000050
  trophies: 1843
  rank: 3
  club:
    name: Russian Elite
- tag: "#QUYCVC2"
  name: cutesans
  nameColor: '0xffff8afb'
  icon:
    id: 28000044
  trophies: 1842
  rank: 4
  club:
    name: Humble Grinders
- tag: "#28L89J2CG"
  name: "Kechie❤️‍\U0001F525"
  nameColor: '0xfff9c908'
  icon:
    id: 28000073
  trophies: 1842
  rank: 5
  club:
    name: AFGM GENESIS
- tag: "#8CQURRJJY"
  name: Sergeant Clash
  nameColor: '0xffff8afb'
  icon:
    id: 28000004
  trophies: 1842
  rank: 6
  club:
    name: Chiku Op
- tag: "#QURVLPG"
  name: ezlivi
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000063
  trophies: 1842
  rank: 7
  club:
    name: THE CLAN
- tag: "#QGYYVQC"
  name: OKA|Geoka
  nameColor: '0xffcb5aff'
  icon:
    id: 28000045
  trophies: 1842
  rank: 8
  club:
    name: GoodVibeTribe
- tag: "#22R0YC8RJ"
  name: pandabeer
  nameColor: '0xfff9775d'
  icon:
    id: 28000073
  trophies: 1842
  rank: 9
- tag: "#GYV90U"
  name: Alec26
  nameColor: '0xfff9775d'
  icon:
    id: 28000047
  trophies: 1842
  rank: 10
  club:
    name: Humble Grinders
- tag: "#2LG8QJ9L"
  name: wha da dog doin
  nameColor: '0xfff05637'
  icon:
    id: 28000055
  trophies: 1842
  rank: 11
  club:
    name: Humble Grinders
- tag: "#9GRYQYGU"
  name: eKoVy|Rajče
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000018
  trophies: 1842
  rank: 12
- tag: "#9PQQ8GQQ"
  name: Filippo
  nameColor: '0xffff8afb'
  icon:
    id: 28000003
  trophies: 1842
  rank: 13
  club:
    name: No Life
- tag: "#LQRC28G"
  name: slash
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000065
  trophies: 1842
  rank: 14
  club:
    name: slashYT
- tag: "#2JLVRQ9"
  name: STMN | Zhar
  nameColor: '0xfff9c908'
  icon:
    id: 28000018
  trophies: 1842
  rank: 15
  club:
    name: "Inner Mortis\U0001F608"
- tag: "#2YYJYPCL"
  name: Tom
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000061
  trophies: 1842
  rank: 16
  club:
    name: "<c5>Just Us</c>"
- tag: "#RLLRJ2"
  name: Patchy
  nameColor: '0xffcb5aff'
  icon:
    id: 28000071
  trophies: 1842
  rank: 17
  club:
    name: Humble Grinders
- tag: "#8L02JU9JV"
  name: ᴬᴺᴮᵁGavo 丸
  nameColor: '0xfff9c908'
  icon:
    id: 28000061
  trophies: 1842
  rank: 18
  club:
    name: Game.Tv ITA
- tag: "#QLVP829R"
  name: ":/"
  nameColor: '0xffffffff'
  icon:
    id: 28000073
  trophies: 1742
  rank: 19
  club:
    name: A Few Good Men
- tag: "#8RUV8QCJ"
  name: BIG | Lars
  nameColor: '0xff4ddba2'
  icon:
    id: 28000050
  trophies: 1742
  rank: 20
  club:
    name: QuesoCup EU1
- tag: "#JUYYJG0"
  name: "Daca\U0001F981"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000025
  trophies: 1742
  rank: 21
  club:
    name: "<c5>Just Us</c>"
- tag: "#90RCQQJ"
  name: bobbys teammate
  nameColor: '0xfff9c908'
  icon:
    id: 28000073
  trophies: 1742
  rank: 22
  club:
    name: Humble Grinders
- tag: "#82RCQCVG"
  name: Lxffy
  nameColor: '0xfff05637'
  icon:
    id: 28000073
  trophies: 1742
  rank: 23
- tag: "#2PR2QRCC"
  name: RT | Raz
  nameColor: '0xffcb5aff'
  icon:
    id: 28000018
  trophies: 1741
  rank: 24
  club:
    name: Revenge Tour
- tag: "#99JY99"
  name: "RealCanadian\U0001F5FC"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000066
  trophies: 1741
  rank: 25
  club:
    name: Bellus Airways
- tag: "#2U9UCRL2"
  name: "Nisso\U0001F988"
  nameColor: '0xffffffff'
  icon:
    id: 28000029
  trophies: 1741
  rank: 26
  club:
    name: 'YT: Nisso'
- tag: "#VJUQ0Y"
  name: Madison
  nameColor: '0xffcb5aff'
  icon:
    id: 28000041
  trophies: 1741
  rank: 27
  club:
    name: Humble Grinders
- tag: "#VG8CRGGR"
  name: Tribe | Tom
  nameColor: '0xffcb5aff'
  icon:
    id: 28000073
  trophies: 1741
  rank: 28
  club:
    name: Code Tom
- tag: "#PVQ9QUY"
  name: second❤️mikasa
  nameColor: '0xffa8e132'
  icon:
    id: 28000000
  trophies: 1741
  rank: 29
- tag: "#898R8GLV"
  name: Naruto ❦
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000000
  trophies: 1741
  rank: 30
- tag: "#28PPLLJ8U"
  name: "\U0001F5A4Sam\U0001F5A4"
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000000
  trophies: 1741
  rank: 31
- tag: "#2CYJ0Q99Q"
  name: tostilocos
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000038
  trophies: 1741
  rank: 32
  club:
    name: Humble Grinders
- tag: "#8Y02VRGR"
  name: trash | vSxolar
  nameColor: '0xffffce89'
  icon:
    id: 28000061
  trophies: 1741
  rank: 33
  club:
    name: Icy Tribe ™️
- tag: "#90PQQJ2GU"
  name: chaewon❤️
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000006
  trophies: 1741
  rank: 34
- tag: "#YL00RULR"
  name: BD | bobby
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000000
  trophies: 1741
  rank: 35
  club:
    name: QUESO CUP NA
- tag: "#GRY88QGP"
  name: Sumsar
  nameColor: '0xffff8afb'
  icon:
    id: 28000018
  trophies: 1741
  rank: 36
  club:
    name: SpenLC Youtube
- tag: "#P92R9L28G"
  name: IX |YeezyG
  nameColor: '0xffcb5aff'
  icon:
    id: 28000005
  trophies: 1741
  rank: 37
- tag: "#2JPCRVQ8"
  name: Ariana Grande
  nameColor: '0xffcb5aff'
  icon:
    id: 28000038
  trophies: 1741
  rank: 38
- tag: "#YQGRC"
  name: IX | Chepo
  nameColor: '0xffcb5aff'
  icon:
    id: 28000005
  trophies: 1741
  rank: 39
- tag: "#P8R9CRQUC"
  name: Yde
  nameColor: '0xffffffff'
  icon:
    id: 28000037
  trophies: 1741
  rank: 40
  club:
    name: XO|Yde
- tag: "#GJU2P028"
  name: PS | SweetFear
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000020
  trophies: 1740
  rank: 41
  club:
    name: Russian Elite
- tag: "#PJGGV2Q80"
  name: Nothing special
  nameColor: '0xffcb5aff'
  icon:
    id: 28000018
  trophies: 1740
  rank: 42
  club:
    name: Humble Grinders
- tag: "#8PLJP2GV"
  name: cute minwoong
  nameColor: '0xfff9c908'
  icon:
    id: 28000049
  trophies: 1740
  rank: 43
- tag: "#Q2YGR8Q8"
  name: Eric ✰
  nameColor: '0xffffce89'
  icon:
    id: 28000065
  trophies: 1740
  rank: 44
  club:
    name: Havoc
- tag: "#CRVYQC8"
  name: "✳️ESK✳️"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000017
  trophies: 1740
  rank: 45
  club:
    name: Thunder Palace
- tag: "#J2JULY82"
  name: "☆DANKER☆"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000008
  trophies: 1740
  rank: 46
  club:
    name: Проф.
- tag: "#GV9GRLJJ"
  name: Counter
  nameColor: '0xffffffff'
  icon:
    id: 28000000
  trophies: 1740
  rank: 47
  club:
    name: "Inner Mortis\U0001F608"
- tag: "#90QUR2QY"
  name: "BD | RaaFa❤️‍\U0001F525"
  nameColor: '0xfff05637'
  icon:
    id: 28000038
  trophies: 1740
  rank: 48
  club:
    name: A Few Good Men
- tag: "#8G998PCP2"
  name: UNI | Reliable
  nameColor: '0xff4ddba2'
  icon:
    id: 28000047
  trophies: 1740
  rank: 49
  club:
    name: ChillOut
- tag: "#9JQ9Y02J"
  name: Bilal
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000014
  trophies: 1740
  rank: 50
  club:
    name: slashYT
- tag: "#2QYLYGYR"
  name: raulderp7
  nameColor: '0xfff05637'
  icon:
    id: 28000012
  trophies: 1740
  rank: 51
- tag: "#PQJCVQ8"
  name: Tribe | Cori
  nameColor: '0xffff8afb'
  icon:
    id: 28000064
  trophies: 1740
  rank: 52
  club:
    name: QUESO CUP
- tag: "#2CUG9L2"
  name: "Guerrerof\U0001F5A4ᴺʸᵃ"
  nameColor: '0xfff05637'
  icon:
    id: 28000029
  trophies: 1740
  rank: 53
- tag: "#98VJVL9CJ"
  name: XeNo???
  nameColor: '0xffcb5aff'
  icon:
    id: 28000018
  trophies: 1740
  rank: 54
- tag: "#LYR0Q9C"
  name: El King Zoulan
  nameColor: '0xfff9c908'
  icon:
    id: 28000033
  trophies: 1740
  rank: 55
  club:
    name: QUESO CUP NA
- tag: "#2G82CGU"
  name: Zee
  nameColor: '0xffff9727'
  icon:
    id: 28000019
  trophies: 1740
  rank: 56
- tag: "#PPP0V92YY"
  name: SuperGhostT
  nameColor: '0xfff05637'
  icon:
    id: 28000073
  trophies: 1740
  rank: 57
- tag: "#2C9LUVVGQ"
  name: OSUSHI
  nameColor: '0xffcb5aff'
  icon:
    id: 28000018
  trophies: 1740
  rank: 58
- tag: "#PRJR8RY"
  name: Legend X
  nameColor: '0xfff05637'
  icon:
    id: 28000004
  trophies: 1740
  rank: 59
  club:
    name: Renegades
- tag: "#28LUY98"
  name: STMN | OG
  nameColor: '0xfff9c908'
  icon:
    id: 28000070
  trophies: 1740
  rank: 60
  club:
    name: Bellus
- tag: "#28VYUG9C2"
  name: "LaWin❤️\U0001F525✨"
  nameColor: '0xffff8afb'
  icon:
    id: 28000073
  trophies: 1740
  rank: 61
  club:
    name: 'YT : LaWinBS'
- tag: "#YLP2Q99"
  name: KC
  nameColor: '0xffa8e132'
  icon:
    id: 28000047
  trophies: 1740
  rank: 62
  club:
    name: A Few Good Men
- tag: "#92C8PUJGV"
  name: PL_elole
  nameColor: '0xffcb5aff'
  icon:
    id: 28000032
  trophies: 1740
  rank: 63
  club:
    name: 파워리그 해적단
- tag: "#2JGVVPY"
  name: Omega❤️Alone
  nameColor: '0xffffce89'
  icon:
    id: 28000008
  trophies: 1740
  rank: 64
  club:
    name: "Inner Mortis\U0001F608"
- tag: "#99LYCUU92"
  name: よったん
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000045
  trophies: 1740
  rank: 65
  club:
    name: よたむはうす
- tag: "#200VQUPRP"
  name: "BD | Blaksxyᶜ\U0001F498"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000018
  trophies: 1740
  rank: 66
  club:
    name: cøld
- tag: "#2VQU8QJG"
  name: HK
  nameColor: '0xffffffff'
  icon:
    id: 28000014
  trophies: 1740
  rank: 67
  club:
    name: KEBAB
- tag: "#YGU20CRG"
  name: PS | VitalShark
  nameColor: '0xfff9775d'
  icon:
    id: 28000054
  trophies: 1740
  rank: 68
  club:
    name: Russian Elite
- tag: "#LYGVVLQ"
  name: "Iluntza\U0001F349"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000003
  trophies: 1740
  rank: 69
  club:
    name: A Few Good Men
- tag: "#V8VY0VLU"
  name: MBC|TøxicWin
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000068
  trophies: 1740
  rank: 70
  club:
    name: MBC Esports
- tag: "#GR8YLQ0P"
  name: tr1k
  nameColor: '0xffffffff'
  icon:
    id: 28000014
  trophies: 1740
  rank: 71
  club:
    name: Russian Elite
- tag: "#2YLCGPR9"
  name: "elit is trash\U0001F5D1"
  nameColor: '0xffffffff'
  icon:
    id: 28000033
  trophies: 1740
  rank: 72
  club:
    name: Dark Roots
- tag: "#PJQGLQPP"
  name: "『Depre\U0001F430』"
  nameColor: '0xffffffff'
  icon:
    id: 28000018
  trophies: 1740
  rank: 73
  club:
    name: searching 4 lov
- tag: "#P9P008Y"
  name: Ye❦
  nameColor: '0xffff8afb'
  icon:
    id: 28000072
  trophies: 1740
  rank: 74
  club:
    name: "(•\U0001F43D•)"
- tag: "#29URRCYLY"
  name: "OM|Bogdan\U0001F621"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000045
  trophies: 1740
  rank: 75
  club:
    name: QLASH Serbia
- tag: "#PR0P8QVQ"
  name: Kristian❤️Sleep
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000012
  trophies: 1740
  rank: 76
- tag: "#289VGLP"
  name: BKR | Achille
  nameColor: '0xfff9775d'
  icon:
    id: 28000013
  trophies: 1740
  rank: 77
- tag: "#YQUCCJ2"
  name: SK|Symantec
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000073
  trophies: 1740
  rank: 78
  club:
    name: SK Germany
- tag: "#2UGPY0U"
  name: zhar is cool
  nameColor: '0xfff9c908'
  icon:
    id: 28000025
  trophies: 1740
  rank: 79
  club:
    name: STMN Esports
- tag: "#GUPLJYC"
  name: ɴꜰ|FeLiX
  nameColor: '0xffcb5aff'
  icon:
    id: 28000069
  trophies: 1740
  rank: 80
  club:
    name: SK Germany
- tag: "#LJCL8P0"
  name: IDarkJoker
  nameColor: '0xfff9c908'
  icon:
    id: 28000061
  trophies: 1740
  rank: 81
  club:
    name: AFGM GENESIS
- tag: "#Y0RY2GR9"
  name: PL_기자라인
  nameColor: '0xfff9c908'
  icon:
    id: 28000044
  trophies: 1740
  rank: 82
  club:
    name: OPEN MIND
- tag: "#28000G2GU"
  name: "NS|Gospar•\U0001F43C愛"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000065
  trophies: 1740
  rank: 83
  club:
    name: Circus
- tag: "#8C8RY8PLL"
  name: Nona
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000071
  trophies: 1740
  rank: 84
  club:
    name: BS SQUAD
- tag: "#QCYJCVP"
  name: MaTz :D
  nameColor: '0xffffffff'
  icon:
    id: 28000016
  trophies: 1740
  rank: 85
  club:
    name: No<c5>H</c>ype
- tag: "#288LRR8UV"
  name: Tribe|Jinglai
  nameColor: '0xffff8afb'
  icon:
    id: 28000005
  trophies: 1740
  rank: 86
- tag: "#2LR298QP"
  name: gerardo101
  nameColor: '0xff4ddba2'
  icon:
    id: 28000016
  trophies: 1740
  rank: 87
  club:
    name: "`White Lotus"
- tag: "#9YV0QVC22"
  name: toast fanboy
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000038
  trophies: 1740
  rank: 88
- tag: "#RPG29JCQ"
  name: PPS|Fofko
  nameColor: '0xffff9727'
  icon:
    id: 28000073
  trophies: 1740
  rank: 89
  club:
    name: LA Snow
- tag: "#CPGYRQLR"
  name: H.Collado
  nameColor: '0xffff9727'
  icon:
    id: 28000006
  trophies: 1740
  rank: 90
  club:
    name: "Chapulines \U0001F997"
- tag: "#GQUC0LGG"
  name: BKR | Darkoum
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000033
  trophies: 1740
  rank: 91
  club:
    name: A Few Good Men
- tag: "#89CVL0RR"
  name: 卂几ᗪ尺乇(づ ◕‿◕ )づ
  nameColor: '0xffff9727'
  icon:
    id: 28000073
  trophies: 1740
  rank: 92
  club:
    name: Church Albert
- tag: "#YJP0P880"
  name: elole
  nameColor: '0xffff8afb'
  icon:
    id: 28000006
  trophies: 1740
  rank: 93
  club:
    name: ㅋㅋㅋ야임마 전설 못가쥬?
- tag: "#L8PVYUQV"
  name: "Andrey\U0001F34A"
  nameColor: '0xffff9727'
  icon:
    id: 28000072
  trophies: 1739
  rank: 94
  club:
    name: A Few Good Men
- tag: "#20L88L2J"
  name: "AQM|LeNain\U0001F986"
  nameColor: '0xffff8afb'
  icon:
    id: 28000014
  trophies: 1739
  rank: 95
  club:
    name: A Few Good Men
- tag: "#8CC0RYL2"
  name: Granit|Adry147
  nameColor: '0xffcb5aff'
  icon:
    id: 28000059
  trophies: 1739
  rank: 96
  club:
    name: A Few Good Men
- tag: "#UV0Y9G8U"
  name: Instînct
  nameColor: '0xffa8e132'
  icon:
    id: 28000021
  trophies: 1739
  rank: 97
  club:
    name: REGAINED
- tag: "#208V908QL"
  name: Trol
  nameColor: '0xffff8afb'
  icon:
    id: 28000037
  trophies: 1739
  rank: 98
  club:
    name: BS SQUAD
- tag: "#2YRPRU9Y9"
  name: "TurtleMan\U0001F422"
  nameColor: '0xffa8e132'
  icon:
    id: 28000057
  trophies: 1639
  rank: 99
  club:
    name: Balkan Riders
- tag: "#GRL00Q8G"
  name: 企鵝 AngelYou
  nameColor: '0xffcb5aff'
  icon:
    id: 28000008
  trophies: 1639
  rank: 100
  club:
    name: Hecho En México
- tag: "#GCV8YCVL"
  name: 狼|killer¹⁷
  nameColor: '0xfff9c908'
  icon:
    id: 28000018
  trophies: 1639
  rank: 101
  club:
    name: "Chapulines \U0001F997"
- tag: "#8J9PRP2C"
  name: ZharVGX ✦
  nameColor: '0xfff9c908'
  icon:
    id: 28000000
  trophies: 1639
  rank: 102
  club:
    name: STMN Esports
- tag: "#CJV2PJ0R"
  name: AQM|BD|Chop825
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000000
  trophies: 1639
  rank: 103
  club:
    name: TreborVGX
- tag: "#2RVV0RPLL"
  name: KIX | Hiroshii
  nameColor: '0xfff05637'
  icon:
    id: 28000037
  trophies: 1639
  rank: 104
  club:
    name: 30 members
- tag: "#22L20GPL8"
  name: PTG|KarmaDavid
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1639
  rank: 105
  club:
    name: No Life
- tag: "#98Q9UQJ9G"
  name: Bot | torchy
  nameColor: '0xfff05637'
  icon:
    id: 28000060
  trophies: 1639
  rank: 106
- tag: "#VPVLG2"
  name: Tribe | Tyrant
  nameColor: '0xffcb5aff'
  icon:
    id: 28000073
  trophies: 1639
  rank: 107
  club:
    name: Tribe Gaming NA
- tag: "#8PY0VJCQ"
  name: loren:)
  nameColor: '0xffff8afb'
  icon:
    id: 28000054
  trophies: 1639
  rank: 108
  club:
    name: 'YT: Nisso'
- tag: "#J9VP09L2"
  name: "Wx_lk\U0001F43A"
  nameColor: '0xffa8e132'
  icon:
    id: 28000021
  trophies: 1639
  rank: 109
  club:
    name: Mini Me’s
- tag: "#9CLJV9"
  name: ƅon:~
  nameColor: '0xff4ddba2'
  icon:
    id: 28000018
  trophies: 1639
  rank: 110
- tag: "#2Y9082UV8"
  name: "꧁zSiebz꧂ シ"
  nameColor: '0xffff8afb'
  icon:
    id: 28000006
  trophies: 1639
  rank: 111
  club:
    name: "Inner Dyna\U0001F608"
- tag: "#QUG9RP9"
  name: OS|Frixi
  nameColor: '0xff4ddba2'
  icon:
    id: 28000031
  trophies: 1639
  rank: 112
  club:
    name: "Inner Mortis\U0001F608"
- tag: "#UVU08Y00"
  name: "Man i love \U0001F351"
  nameColor: '0xffffffff'
  icon:
    id: 28000005
  trophies: 1639
  rank: 113
- tag: "#Q90VJCU"
  name: "xBan\U0001F3AD"
  nameColor: '0xffffffff'
  icon:
    id: 28000037
  trophies: 1639
  rank: 114
  club:
    name: ChillOut
- tag: "#GLG8L02J"
  name: "\U0001F5A4|まMr.Cone\U0001F615"
  nameColor: '0xffffffff'
  icon:
    id: 28000038
  trophies: 1639
  rank: 115
  club:
    name: QLASH Serbia
- tag: "#2LQU9QULV"
  name: UNI|AngelTense
  nameColor: '0xffff9727'
  icon:
    id: 28000069
  trophies: 1639
  rank: 116
  club:
    name: Russian Elite
- tag: "#2YC9RVYQC"
  name: КоролевскийУсик
  nameColor: '0xffffffff'
  icon:
    id: 28000072
  trophies: 1639
  rank: 117
  club:
    name: "\U0001F4A5{GŪ$$|ÃRMŶ}\U0001F4A5"
- tag: "#2LUPGQ8C"
  name: MCES FK
  nameColor: '0xffffffff'
  icon:
    id: 28000073
  trophies: 1639
  rank: 118
  club:
    name: A Few Good Men
- tag: "#Y0LLLGV"
  name: "\U0001F52EHaoCheng♻️"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000000
  trophies: 1639
  rank: 119
  club:
    name: "<c4>Ayk|BS</c>"
- tag: "#CVJ2LRPY"
  name: KPD|k0cm0n@vt
  nameColor: '0xffa8e132'
  icon:
    id: 28000035
  trophies: 1639
  rank: 120
  club:
    name: Космонавт YT
- tag: "#8R2V0P0"
  name: Lukibar❤️mikasa
  nameColor: '0xffffffff'
  icon:
    id: 28000008
  trophies: 1639
  rank: 121
  club:
    name: Orange Pulp
- tag: "#2LL892UU"
  name: "Betuchiz \U0001F351"
  nameColor: '0xffff9727'
  icon:
    id: 28000061
  trophies: 1639
  rank: 122
- tag: "#LRG0G2PJ"
  name: artemio=)
  nameColor: '0xffffffff'
  icon:
    id: 28000073
  trophies: 1639
  rank: 123
  club:
    name: "Clan Wars\U0001F6E1️"
- tag: "#P0PULRC"
  name: "Trebor\U0001F423\U0001F49B"
  nameColor: '0xffff9727'
  icon:
    id: 28000046
  trophies: 1639
  rank: 124
  club:
    name: TreborVGX
- tag: "#UU8JV8VC"
  name: "LAZR|Alex \U0001F98A"
  nameColor: '0xfff05637'
  icon:
    id: 28000014
  trophies: 1639
  rank: 125
  club:
    name: "<c5>Just Us</c>"
- tag: "#82U0L9CC"
  name: "༻༼།DILOS།༽༺"
  nameColor: '0xfff05637'
  icon:
    id: 28000050
  trophies: 1639
  rank: 126
  club:
    name: Moroccan Union
- tag: "#2VP902JRL"
  name: Child Ken-G
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000044
  trophies: 1639
  rank: 127
  club:
    name: レッサーダックス
- tag: "#GRC9RRJR"
  name: BD | Javi
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000072
  trophies: 1639
  rank: 128
  club:
    name: A Few Good Men
- tag: "#2YLP98UUR"
  name: ᴀᴄᴛ | BOMI
  nameColor: '0xffffffff'
  icon:
    id: 28000058
  trophies: 1639
  rank: 129
- tag: "#20GVG9CJ"
  name: Barca
  nameColor: '0xffff8afb'
  icon:
    id: 28000038
  trophies: 1639
  rank: 130
  club:
    name: Tempest
- tag: "#QUVVJ08C"
  name: Nils Holgêrsson
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000004
  trophies: 1639
  rank: 131
  club:
    name: "`White Lotus"
- tag: "#GGJVQGY8"
  name: LAZR|Jcertoro
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000014
  trophies: 1639
  rank: 132
  club:
    name: "<c5>Just Us</c>"
- tag: "#PR9U2JL"
  name: VTR|JuanCarlos
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000013
  trophies: 1639
  rank: 133
  club:
    name: The X-Pendables
- tag: "#2008LVGQV"
  name: "Evil | Gatsby \U0001F3A9"
  nameColor: '0xfff05637'
  icon:
    id: 28000073
  trophies: 1639
  rank: 134
  club:
    name: NOMOLESTAR
- tag: "#9LPJQPP"
  name: Flz☻
  nameColor: '0xffffffff'
  icon:
    id: 28000010
  trophies: 1639
  rank: 135
  club:
    name: CraZe Clan II
- tag: "#8P99C8VC"
  name: CrySoul
  nameColor: '0xfff05637'
  icon:
    id: 28000064
  trophies: 1639
  rank: 136
  club:
    name: Russian Elite
- tag: "#LURCPPRC"
  name: Stef
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1639
  rank: 137
  club:
    name: AFGM GENESIS
- tag: "#28JQYRL0"
  name: XO | SunBentley
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000020
  trophies: 1639
  rank: 138
- tag: "#29UGLJV2G"
  name: "♞愛love┃よたむ\U0001F49E"
  nameColor: '0xffff8afb'
  icon:
    id: 28000046
  trophies: 1639
  rank: 139
  club:
    name: "♞愛love"
- tag: "#VLQPVPY"
  name: Hyra
  nameColor: '0xffcb5aff'
  icon:
    id: 28000003
  trophies: 1639
  rank: 140
  club:
    name: No Life
- tag: "#9Q0LLY2RR"
  name: S☆N|Stepa 15
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1639
  rank: 141
  club:
    name: Aqua Hope
- tag: "#CC8PULJP"
  name: TTM | BresanoR7
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000032
  trophies: 1639
  rank: 142
- tag: "#2QV8Q89LC"
  name: TrashBot
  nameColor: '0xffff9727'
  icon:
    id: 28000000
  trophies: 1639
  rank: 143
- tag: "#2GURCR2P9"
  name: "FloX\U0001F620"
  nameColor: '0xffffffff'
  icon:
    id: 28000047
  trophies: 1639
  rank: 144
  club:
    name: TreborVGX
- tag: "#LUJV8R9"
  name: "GL|JokAEst\U0001F54A"
  nameColor: '0xff4ddba2'
  icon:
    id: 28000012
  trophies: 1639
  rank: 145
  club:
    name: "Nothing\U0001F98B"
- tag: "#J29VYY0"
  name: DontMessWithGum
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000062
  trophies: 1639
  rank: 146
  club:
    name: trash randoms
- tag: "#9GR2JVLYV"
  name: "Syme\U0001F331"
  nameColor: '0xff4ddba2'
  icon:
    id: 28000021
  trophies: 1639
  rank: 147
  club:
    name: Tismayanosymax
- tag: "#80PVPCC29"
  name: Enraged 被
  nameColor: '0xffa8e132'
  icon:
    id: 28000058
  trophies: 1639
  rank: 148
- tag: "#28YQQLY0V"
  name: 1nDex_SIMPLE☄
  nameColor: '0xffffffff'
  icon:
    id: 28000065
  trophies: 1639
  rank: 149
- tag: "#PGPR2VPU9"
  name: "Настоящий \U0001F468‍\U0001F680"
  nameColor: '0xffa8e132'
  icon:
    id: 28000010
  trophies: 1639
  rank: 150
  club:
    name: Космонавт YT
- tag: "#29CJYQJ0"
  name: Code AshBS
  nameColor: '0xffff9727'
  icon:
    id: 28000018
  trophies: 1639
  rank: 151
  club:
    name: 'Code: AshBS'
- tag: "#2UQCRP90"
  name: "ZETA|Mameshi\U0001F43F️"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000044
  trophies: 1639
  rank: 152
  club:
    name: GAMBLER
- tag: "#RC0P8VL"
  name: Genji ❀
  nameColor: '0xffcb5aff'
  icon:
    id: 28000045
  trophies: 1639
  rank: 153
  club:
    name: Genji & Bots
- tag: "#9RV8P28L"
  name: Scared
  nameColor: '0xffffffff'
  icon:
    id: 28000067
  trophies: 1639
  rank: 154
  club:
    name: ESL Benelux NC
- tag: "#22G8299"
  name: "mw \U0001F995"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000000
  trophies: 1639
  rank: 155
- tag: "#82RGU8PR"
  name: TTM|Maury 丸
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000038
  trophies: 1638
  rank: 156
  club:
    name: QuesoCup EU1
- tag: "#28LVPCLLU"
  name: "\U0001F340| ʟᴜᴋᴇ ᵗᵐ ♥️"
  nameColor: '0xffff9727'
  icon:
    id: 28000042
  trophies: 1638
  rank: 157
- tag: "#LUGQ9UPC"
  name: SRL|Guest♡
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000029
  trophies: 1638
  rank: 158
  club:
    name: TreborVGX
- tag: "#PLLQYRQ"
  name: Josh❤️R34
  nameColor: '0xffffffff'
  icon:
    id: 28000047
  trophies: 1638
  rank: 159
  club:
    name: Tribe Gaming NA
- tag: "#8UP8L9CL2"
  name: "CupsDontCount\U0001F9A7"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000018
  trophies: 1638
  rank: 160
  club:
    name: AFGM GENESIS
- tag: "#VQQ00PJL"
  name: "\U0001F578️Dêly\U0001F577️"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000071
  trophies: 1638
  rank: 161
  club:
    name: No Life
- tag: "#JRGJQP0R"
  name: "Pri_xme\U0001F9F8"
  nameColor: '0xfff05637'
  icon:
    id: 28000058
  trophies: 1638
  rank: 162
  club:
    name: Insurgence
- tag: "#GRJRUGUR"
  name: Hatice kaz ∆
  nameColor: '0xffff8afb'
  icon:
    id: 28000073
  trophies: 1638
  rank: 163
  club:
    name: BarbaFantastico
- tag: "#2YR9PPYUY"
  name: "DzønDzøn\U0001F34C"
  nameColor: '0xffff9727'
  icon:
    id: 28000061
  trophies: 1638
  rank: 164
  club:
    name: A Few Good Men
- tag: "#GCL9Y0PQ"
  name: "$te&en"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1638
  rank: 165
  club:
    name: "..."
- tag: "#9VU9R2LY"
  name: BSK_TERI
  nameColor: '0xffcb5aff'
  icon:
    id: 28000029
  trophies: 1638
  rank: 166
  club:
    name: 꾸니
- tag: "#RU8UUYJ"
  name: "Ruby\U0001F940"
  nameColor: '0xffff8afb'
  icon:
    id: 28000023
  trophies: 1638
  rank: 167
  club:
    name: A Few Good Men
- tag: "#J8LLL"
  name: Blazing
  nameColor: '0xfff05637'
  icon:
    id: 28000071
  trophies: 1638
  rank: 168
  club:
    name: Russian Elite
- tag: "#9ULYPV8"
  name: ZETA | Tensai
  nameColor: '0xfff9c908'
  icon:
    id: 28000020
  trophies: 1638
  rank: 169
- tag: "#2JL0RC2PV"
  name: CRZ | Overload
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000064
  trophies: 1638
  rank: 170
  club:
    name: "<c5>Just Us</c>"
- tag: "#R02Y8JR"
  name: Jairo
  nameColor: '0xff4ddba2'
  icon:
    id: 28000067
  trophies: 1638
  rank: 171
- tag: "#P9YCRRRVL"
  name: SP |Zeͥleͣpͫh☔
  nameColor: '0xffffffff'
  icon:
    id: 28000037
  trophies: 1638
  rank: 172
  club:
    name: BLITZ Titans
- tag: "#JQ2Y89L"
  name: Kashxr
  nameColor: '0xffcb5aff'
  icon:
    id: 28000002
  trophies: 1638
  rank: 173
  club:
    name: Frost Spartans
- tag: "#QL0UU9U"
  name: Composure ❦ YT
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000029
  trophies: 1638
  rank: 174
  club:
    name: Dank of England
- tag: "#JJGLLLP"
  name: YG|Flαike
  nameColor: '0xffcb5aff'
  icon:
    id: 28000002
  trophies: 1638
  rank: 175
  club:
    name: AFGM GENESIS
- tag: "#9C9JYR0P"
  name: no one
  nameColor: '0xffcb5aff'
  icon:
    id: 28000062
  trophies: 1638
  rank: 176
- tag: "#9CYYLLRYL"
  name: "๓คгเ๏\U0001F5A4\U0001F340"
  nameColor: '0xffffffff'
  icon:
    id: 28000072
  trophies: 1638
  rank: 177
  club:
    name: Bedmar☠️
- tag: "#29VVV2GC"
  name: "ADH|Melon\U0001F349"
  nameColor: '0xffffffff'
  icon:
    id: 28000023
  trophies: 1638
  rank: 178
  club:
    name: "Pop-Corn Time\U0001F37F"
- tag: "#9P2Q2YR8P"
  name: "\U0001F43F\U0001F43F\U0001F43F"
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000065
  trophies: 1638
  rank: 179
  club:
    name: "\U0001F43F\U0001F43F\U0001F43F"
- tag: "#8Y9Q2G9J2"
  name: 움$aμlxX™
  nameColor: '0xffff9727'
  icon:
    id: 28000019
  trophies: 1638
  rank: 180
  club:
    name: MBC Esports
- tag: "#82JPG02"
  name: "Sebas49\U0001FA90"
  nameColor: '0xfff9c908'
  icon:
    id: 28000018
  trophies: 1638
  rank: 181
- tag: "#P8P20Y8"
  name: SnowCrow
  nameColor: '0xffffffff'
  icon:
    id: 28000017
  trophies: 1638
  rank: 182
- tag: "#VYPQ8JP"
  name: XO | Yde
  nameColor: '0xfff9c908'
  icon:
    id: 28000061
  trophies: 1638
  rank: 183
  club:
    name: A Few Good Men
- tag: "#UR2UL8YR"
  name: Mde
  nameColor: '0xfff9c908'
  icon:
    id: 28000041
  trophies: 1638
  rank: 184
  club:
    name: 꾸니
- tag: "#L28QP898"
  name: "Violent\U0001F494"
  nameColor: '0xffff8afb'
  icon:
    id: 28000018
  trophies: 1638
  rank: 185
  club:
    name: AFGM GENESIS
- tag: "#GGRP8C0Y"
  name: "Zeratu\U0001F984"
  nameColor: '0xffa2e3fe'
  icon:
    id: 28000014
  trophies: 1638
  rank: 186
  club:
    name: x6tence
- tag: "#U2PRPLP"
  name: "鸥\U0001F978OU"
  nameColor: '0xffffffff'
  icon:
    id: 28000069
  trophies: 1638
  rank: 187
- tag: "#UYQGG92U"
  name: "Meliodas\U0001F43Aᵀᴿ"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1638
  rank: 188
  club:
    name: Crown
- tag: "#8GPJLGU"
  name: '"ニャンニャン"'
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000072
  trophies: 1638
  rank: 189
- tag: "#LU2G8U"
  name: SK|Jeton
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000033
  trophies: 1638
  rank: 190
  club:
    name: QuesoCup EU1
- tag: "#VYQQRYQY"
  name: 시로☁️|しろ[白]
  nameColor: '0xff1ba5f5'
  icon:
    id: 28000071
  trophies: 1638
  rank: 191
  club:
    name: OPEN MIND
- tag: "#GYL9V8J"
  name: "ᴳᵒᵈꜰᴏʀᴛᴜɴᴇ\U0001F3AD"
  nameColor: '0xffffffff'
  icon:
    id: 28000016
  trophies: 1638
  rank: 192
  club:
    name: Invisible Squad
- tag: "#8J8PVCRQ8"
  name: ANAAN
  nameColor: '0xfff05637'
  icon:
    id: 28000020
  trophies: 1638
  rank: 193
  club:
    name: "`White Lotus"
- tag: "#80QY0820"
  name: "wizard\U0001F940"
  nameColor: '0xffff9727'
  icon:
    id: 28000039
  trophies: 1638
  rank: 194
  club:
    name: "<c5>Just Us</c>"
- tag: "#GUCGLPR9"
  name: KSL | white
  nameColor: '0xffffffff'
  icon:
    id: 28000038
  trophies: 1638
  rank: 195
  club:
    name: 萌新玩吃鸡，腾讯笑死你！
- tag: "#89YR80VYV"
  name: "\U0001033Cค☥ค~\U0001F608⁶⁶⁶"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000014
  trophies: 1638
  rank: 196
  club:
    name: "<3"
- tag: "#2GV8LVVL"
  name: "\U0001D43D\U0001D44E\U0001D460\U0001D45C\U0001D45B（ \U0001F425"
  nameColor: '0xffffffff'
  icon:
    id: 28000069
  trophies: 1638
  rank: 197
- tag: "#GV99RYU9"
  name: "5月|Tobi\U0001F319"
  nameColor: '0xffcb5aff'
  icon:
    id: 28000037
  trophies: 1638
  rank: 198
- tag: "#CQVC2CJ"
  name: Sheriff ツ Surya
  nameColor: '0xfff05637'
  icon:
    id: 28000013
  trophies: 1638
  rank: 199
  club:
    name: KFChikenPopcon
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
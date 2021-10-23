```
players_list = function GET_PLAYERS(countries_list)
    players_list = dict
    for country in countries_list
        players_json = API_GET(url_ranking, country)
        players_list[country] = JSON_2_LIST(players_json)
    return players_list
```

```
battlelogs_list = function GET_BATTLELOGS(players_list)
    for country in player_list
        for player in country
            battlelogs = API_GET(url_battlelogs, player)
            STORE_BATTLELOGS(battlelogs)
```
```
players_list = function GET_PLAYERS(countries_list)
    players_list = list
    for country in countries_list
        players_json = API_CALL(url_ranking, country)
        players_list = players_list + JSON_2_LIST(players_json)
    return players_list

battlelogs_list = function GET_BATTLELOGS(players_list)
   for player in players_list
        battlelogs
```
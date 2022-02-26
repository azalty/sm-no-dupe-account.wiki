## ConVars explanation

`nda_database 1` enables the database system. It will connect to the database config named `no_dupe_account`, see [this guide](https://github.com/azalty/sm-no-dupe-account/wiki/Database-guide) to learn how to set it up.

`nda_database_refresh X` forces a total refresh if the last total refresh was done more than X minutes ago for that player.

`nda_database_expire X` deletes player data if last total refresh was done more than X days ago.

## Advanced: how it works
The player has a DB status, stored on the variable `g_iClientDatabaseStatus[client]` (integer)

Status list:\
0 = Awaiting check\
1 = Checked\
2 = Checked and should be updated\
3 = Checked and doesn't exist

Stored values: `steamid, csgo_level, csgo_coin, prime, csgo_playtime, steam_level, steam_age, last_check`

### Status 1
Don't do web requests, use stored values.\
NOTE: It will still do csgolevel, csgocoin requests, since it was a pain in the ass to config

If stored values are not sufficient to pass a check or a kick method, do web requests, and keep the best value.

Example: if DB's playtime value is 15, and web request returns -1 (private profile), 15 will be kept as the best value.\
Example 2: if DB's playtime value is -1 (no data), and web request returns 30, 30 will be kept as the best value, and it will be set as the new DB's playtime value. This will **NOT** count as a full refresh, and will not update last_check time.

### Status 2, 3
Always do all requests, and use stored values if available & better than the requests' ones.

If requests' values are better, update DB's ones with these ones. This will count as a full refresh.

### Special note
If someone equips a coin, and they remove it, the DB will store the last coin equipped, and the player will ALWAYS pass the coin check in the future, as long as his data isn't deleted.

Players highest csgo level will be stored, example: if someone is level 40, and then prestige, the DB will store `40` as level, meaning this player will ALWAYS pass the level check in the future, as long as his data isn't deleted.

This behaviour is the same for all the other methods: the best value will always be kept.
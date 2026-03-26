<br></br>

> [!NOTE]
> Imagine we need to create a DM arena where we will record the number of kills, deaths, and damage dealt. At the end of the round, we need to sort the list, display the data, and clear the map for the next round.

<br></br>
> [!NOTE]
> In this map, we use playerid as the key.

```pawn
enum e_dm_zone
{
    Kills,
    Death,
    Float:Damage
}
new PawnMap:MapDmZone;

public OnGameModeInit()
{
    // Create the map when the gamemode starts
    MapDmZone = Map_Create();
    return 1;
}

public OnPlayerTakeDamage(playerid, issuerid, Float:amount, weaponid, bodypart)
{
    // Check if the player is in the DM zone
    static data[e_dm_zone];

    // Retrieve current player data to update it
    Map_Get(MapDmZone, playerid, data);

    data[Damage] += amount;

    // Update only the damage field
    Map_Set(MapDmZone, playerid, data);
    return 1;
}

public OnPlayerDeath(playerid, killerid, reason)
{
    // Check if the player is in the DM zone

    static data[e_dm_zone];

    // Update deaths
    Map_Get(MapDmZone, playerid, data);
    data[Death] += 1;
    Map_Set(MapDmZone, playerid, data);

    // Update kills
    if(killerid != INVALID_PLAYER_ID)
    {
        Map_Get(MapDmZone, killerid, data);
        data[Kills] += 1;
        Map_Set(MapDmZone, killerid, data);
    }
    return 1;
}

stock DmZoneRoundFinish()
{
    // Sort in descending order (players with the most kills first)
    Map_SortByField(MapDmZone, e_dm_zone:Kills, MAP_SORT_DESC);

    static data[e_dm_zone];
    new string[144];

    mapfor(MapDmZone, i)
    {
        Map_Get(MapDmZone, i, data);

        format(string, sizeof(string),
            "[DM ZONE] playerid %d | kills %d | death %d | damage %.2f",
            i,
            data[Kills],
            data[Death],
            data[Damage]
        );
        SendClientMessageToAll(-1, string);
    }
    
    // Clear data for the next round
    Map_Clear(MapDmZone);
    return 1;
}
```

<br></br>

> [!NOTE]
> Представим, что нам нужно сделать ДМ арену, на которой мы будем записывать количество убийств, смертей и урона. В конце раунда нам нужно отсортировать список, вывести данные и очистить мапу для следующего раунда.

<br></br>
> [!NOTE]
> В данной мапе мы используем playerid как ключ.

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
    // Создаем мапу при старте мода
    MapDmZone = Map_Create();
    return 1;
}

public OnPlayerTakeDamage(playerid, issuerid, Float:amount, weaponid, bodypart)
{
    // Проверка находится ли игрок на дм зоне
    static data[e_dm_zone];

    // Получаем текущие данные игрока, чтобы обновить их
    Map_Get(MapDmZone, playerid, data);

    data[Damage] += amount;

    // Обновляем только урон
    Map_Set(MapDmZone, playerid, data);
    return 1;
}

public OnPlayerDeath(playerid, killerid, reason)
{
    // Проверка находится ли игрок на дм зоне

    static data[e_dm_zone];

    // Обновляем смерти (Death)
    Map_Get(MapDmZone, playerid, data);
    data[Death] += 1;
    Map_Set(MapDmZone, playerid, data);

    // Обновляем убийства (Kill)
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
    // Сортировка по убыванию (сначала те, у кого больше киллов)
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
    
    // Очищаем данные для следующего раунда
    Map_Clear(MapDmZone);
    return 1;
}
```

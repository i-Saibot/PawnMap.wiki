<br></br>

> Представим, что нам необходимо реализовать простой инвентарь с базовым набором функций. В данной архитектуре мы используем ID слота в качестве уникального ключа (Key), а структуру предмета — в качестве значения (Value). Это позволяет эффективно управлять ячейками, перемещать предметы и быстро проверять заполненность сумки.

<br></br>

> В данной системе мы используем ID слота как ключ (Key), а структуру предмета — как значение (Value).

```pawn
const INVENTORY_MAX_SLOTS = 15;

enum e_inventory
{
    Item,
    Amount,
    Name[24]
}
new PawnMap:MapInventory[MAX_PLAYERS] = {INVALID_MAP_ID, ...};

public OnPlayerConnect(playerid)
{
    // Создаем мапу для каждого игрока при подключении
    MapInventory[playerid] = Map_Create();
    return 1;
}

public OnPlayerDisconnect(playerid, reason)
{
    new PawnMap:mapid = MapInventory[playerid];

    // Проверяем на валидность перед удалением
    if (Map_IsValid(mapid))
    {
        // Полностью удаляем мапу и освобождаем память в плагине
        Map_Destroy(mapid);
        
        // Сбрасываем переменную в исходное состояние
        MapInventory[playerid] = INVALID_MAP_ID;
    }
    return 1;
}

stock GiveInventoryItems(playerid, itemid, amount, const name[])
{
    new PawnMap:mapid = MapInventory[playerid];
    // Ищем, есть ли уже такой предмет в инвентаре (по полю Item)
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    static data[e_inventory];

    if (slotid != INVALID_MAP_KEY_ID)
    {
        // Если предмет найден — увеличиваем количество
        Map_Get(mapid, slotid, data);
        data[Amount] += amount;
        Map_Set(mapid, slotid, data);
    }
    else
    {
        // Если предмет новый — проверяем лимит слотов
        if (Map_GetKeyCount(mapid) >= INVENTORY_MAX_SLOTS)
        {
            SendClientMessage(playerid, -1, "Нет свободного слота для предмета.");
            return 0;
        }

        new free_slotid = Map_GetFreeKey(mapid);
        if (free_slotid == INVALID_MAP_KEY_ID)
        {
            SendClientMessage(playerid, -1, "Ошибка при поиске свободного слота.");
            return 0;
        }

        data[Item] = itemid;
        data[Amount] = amount; // Исправлено: присваиваем amount, а не itemid
        format(data[Name], 24, name); // Используем format для записи строки в массив

        Map_Set(mapid, free_slotid, data);
    }
    SendClientMessage(playerid, -1, "Инвентарь обновлен.");
    return 1;
}

stock RemoveInventoryItems(playerid, itemid)
{
    new PawnMap:mapid = MapInventory[playerid];
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    if (slotid == INVALID_MAP_KEY_ID)
    {
        SendClientMessage(playerid, -1, "Ошибка: предмет не найден.");
        return 0;
    }

    Map_RemoveKey(mapid, slotid); // Добавлен mapid в аргументы
    SendClientMessage(playerid, -1, "Предмет удален.");
    return 1;
}

stock UseInventoryItems(playerid, itemid, amount)
{
    new PawnMap:mapid = MapInventory[playerid];
    new slotid = Map_FindKeyByField(mapid, e_inventory:Item, MAP_TYPE_INT, itemid);

    if (slotid == INVALID_MAP_KEY_ID)
    {
        SendClientMessage(playerid, -1, "Ошибка: предмет не найден.");
        return 0;
    }

    static data[e_inventory];
    Map_Get(mapid, slotid, data); // Исправлено: используем slotid вместо free_slotid

    data[Amount] -= amount;

    if (data[Amount] <= 0)
    {
        Map_RemoveKey(mapid, slotid);
    }
    else
    {
        Map_Set(mapid, slotid, data);
    }
    return 1;
}

stock SwapInventoryItems(playerid, slot_1, slot_2) // Исправлено название и добавлен playerid
{
    new PawnMap:mapid = MapInventory[playerid];

    if (Map_Swap(mapid, slot_1, slot_2))
    {
        SendClientMessage(playerid, -1, "Предметы успешно перемещены.");
    }
    else
    {
        SendClientMessage(playerid, -1, "Ошибка перемещения.");
    }
    return 1;
}

stock ShowInventory(playerid)
{
    new PawnMap:mapid = MapInventory[playerid];
    new string[1024]; // Увеличен размер для списка предметов
    
    mapfor(mapid, slotid)
    {
        static data[e_inventory];
        Map_Get(mapid, slotid, data); // Исправлено: используем slotid

        format(string, sizeof(string),
            "%s№%d\t%s\tКол-во: %d\n",
            string,
            slotid,
            data[Name],
            data[Amount]
        );
    }
    ShowPlayerDialog(playerid, 1000, DIALOG_STYLE_LIST, "Инвентарь", string, "Выбрать", "Закрыть");
    return 1;
}

public OnDialogResponse(playerid, dialogid, response, listitem, inputtext[])
{
    if (dialogid == 1000)
    {
        if (!response) return 1;

        new slotid = listitem;
        new PawnMap:mapid = MapInventory[playerid];

        static data[e_inventory];
        if (Map_Get(mapid, slotid, data))
        {
            new string[144];
            format(string, sizeof(string),
                "Вы выбрали — Название: %s | ID: %d | Кол-во: %d",
                data[Name], data[Item], data[Amount]
            );
            SendClientMessage(playerid, -1, string);
        }
    }
    return 1;
}
```
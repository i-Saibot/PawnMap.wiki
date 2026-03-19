<br></br>
```pawn
mapfor(mapid, key)
```
<br></br>
> Цикд который позволяет быстро перебрать все существующие ключи в мапе.

<br></br>
```pawn
mapfor(mapid, key)
{
    // Код, который выполнится для каждого ключа
}
```
<br></br>
Пример:

```pawn

enum inventory_struct
{
    ItemId,
    Amount
}

// Перебираем все заполненные слоты (ключи) в мапе

mapfor(PlayerInv, slotid)
{
    //Для чтения данных можно использовать static вместо new
	static data[inventory_struct];

	if (Map_Get(PlayerInv, slotid, data))
	{
		printf("Слот %d: Предмет ID %d в количестве %d шт.", slotid, data[ItemId], data[Amount]);
	}
}
```

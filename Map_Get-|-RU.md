<br></br>
```pawn
native bool:Map_Get(PawnMap:mapid, key, AnyTag:data_array[], const size = sizeof(data_array));
```
<br></br>
> Извлекает данные, хранящиеся под указанным ключом в мапе, и записывает их в переданный массив.

<br></br>
Параметры
| Тип данных | Параметр | Описание |
| :--- | :--- | :--- |
| `PawnMap` | `mapid` | Идентификатор мапы. |
| `int` | `key` | Целочисленный идентификатор ключа для записи данных. |
| `array` | `data_array` | Массив (структура), в который будут записаны извлечённые данные. |
| `int` | `size` | Размер передаваемого массива (определяется автоматически). |

<br></br>
Возвращаемое значение
| Тип данных | Значение | Описание |
| :--- | :--- | :--- |
| `bool` | `true` | Данные успешно с читаны и записаны в переменные. |
| `bool` | `false` | Ошибка (невалидный mapid, ключ не найден). |

<br></br>
> [!CAUTION]
> Название для enum всегда должно начинаться с `маленькой буквы`.

<br></br>

Пример:

```pawn

enum weapons_struct
{
    Amount,
    Float:Strength,
    Description[21]
}

public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();
    new keyid = 0; // Ключ для записи и чтения

    // 1. Записываем данные
    new data[weapons_struct];

    data[Amount] = 150;
    data[Strength] = 80.0;
    // Map_SetString — вспомогательная функция для работы со строками в массивах.
    Map_SetString(data[Description], "Огнестрельное оружие");

    Map_Set(mapid, keyid, data);

    // 2. Читаем данные обратно
    // Для чтения рекомендуется static - выделяется один раз.

    static read_data[weapons_struct];

    Map_Get(mapid, keyid, read_data);

    printf("ID: %d | Кол-во: %d | Состояние: %.2f | Описание: %s", keyid, read_data[Amount], read_data[Strength], read_data[Description]);
}
```
<br></br>
Пример: если нам нужно обновить данные в мапе 

```pawn
public OnGameModeInit()
{
    new PawnMap:mapid = Map_Create();
    new keyid = 0; // Ключ для записи и чтения

    static data[weapons_struct];

    Map_Get(mapid, keyid, data);

    data[Amount] += 150; //Дабавляем

    Map_Set(mapid, keyid, data); // Обновляем
}
```
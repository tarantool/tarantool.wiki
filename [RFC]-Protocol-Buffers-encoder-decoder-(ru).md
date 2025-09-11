Автор документа: Alexander Turenko

Задача: https://github.com/tarantool/tarantool/issues/9844

### Ревьюеры

- [x]  Developer: Ilya Ostanevich
- [x]  Main reviewer: Oleg Jukovec
- [x]  Team lead: Igor Munkin
- [x]  CTO: Sergey Ostanevich

Status: *Implementation* 

Approved at: 2024-04-05

Completed at: *TBD*

Target version (if applicable, mention CE or EE): CE

## ToC

## Summary

В рамках лаборатории Tarantool в МГУ предлагается реализовать encoder/decoder для протокола [Protocol Buffers](https://protobuf.dev/programming-guides/proto3/) из/в Lua.

Ценность:

- Возможность сделать вызов из тарантула по gRPC в другой сервис (используя встроенный http-клиент).
- Небольшой задел под возможность в будущем принимать gRPC-запросы в тарантул (но там нужно будет думать над http2-сервером).
- Погрузить студента в тему сериализаторов (json, yaml, msgpack) и в будущем заняться [работами](https://github.com/tarantool/tarantool/issues?q=is%3Aopen+is%3Aissue+label%3Aserializers) в этом направлении.

Этот документ описывает предлагаемый формат описания схемы и API.

Энкодер/декодер планируется к реализации в CE в виде встроенного в тарантул модуля.

Парсер `.proto`-файлов планируется как отдельная задача. В рамках этого документа рассматриваются энкодер и декодер со схемой, описанной в виде Lua-таблиц.

Модуль реализует семантику `proto3`.

В качестве первичной цели рассматриваем возможность сделать запрос в etcd по протоколу gRPC (подробнее в разделе «[приоритезация фич](#user-content-feature-priority)»).

## API

Этот раздел описывает API модуля.

Он не содержит обзора формата `.proto`-файлов и бинарного представления: с ними можно ознакомиться в документации на [protobuf.dev](http://protobuf.dev).

- [Language Guide (proto 3)](https://protobuf.dev/programming-guides/proto3/)
- [Encoding](https://protobuf.dev/programming-guides/encoding/)

### Модуль

Модуль называется `protobuf`.

```lua
local protobuf = require('protobuf')
```

### Message

Запрос, ответ или его часть описывается в виде объекта `message` (то же, что `struct` в C или `record` в avro-schema).

В `.proto`-файле `message` задается в следующем виде.

```protobuf
message KeyValue {
  bytes key = 1;
  int64 create_revision = 2;
  int64 mod_revision = 3;
  int64 version = 4;
  bytes value = 5;
  int64 lease = 6;
}
```

Для Lua мы предлагаем следующий интерфейс.

```lua
protobuf.message('KeyValue', {
--                ^^^^^^^^ message name
    key = {'bytes', 1},
--  ^^^     ^^^^^   ^
--  |       |       |
--  |       |       field ID
--  |       field type
--  field name
    create_revision = {'int64', 2},
    mod_revision = {'int64', 3},
    version = {'int64', 4},
    value = {'bytes', 5},
    lease = {'int64', 6},
})
```

- Функция `protobuf.message` возвращает следующую таблицу (под крутилкой).

  <details>
  <summary>(крутилка)</summary>

    ```lua
    {
        type = 'message',
        name = 'KeyValue',
        field_by_name = {
            key = {
                type = 'bytes',
                name = 'key',
                id = 1,
            },
            create_revision = {
                type = 'int64',
                name = 'create_revision',
                id = 2,
            },
            mod_revision = {
                type = 'int64',
                name = 'mod_revision',
                id = 3,
            },
            version = {
                type = 'int64',
                name = 'version',
                id = 4,
            },
            value = {
                type = 'bytes',
                name = 'value',
                id = 5,
            },
            lease = {
                type = 'int64',
                name = 'lease',
                id = 6,
            },
        },
        field_by_id = {
            [1] = {
                type = 'bytes',
                name = 'key',
                id = 1,
            },
            [2] = {
                type = 'int64',
                name = 'create_revision',
                id = 2,
            },
            [3] = {
                type = 'int64',
                name = 'mod_revision',
                id = 3,
            },
            [4] = {
                type = 'int64',
                name = 'version',
                id = 4,
            },
            [5] = {
                type = 'bytes',
                name = 'value',
                id = 5,
            },
            [6] = {
                type = 'int64',
                name = 'lease',
                id = 6,
            },
        },
    }
    ```

    NB: Реализация может переиспользовать одну и ту же таблицу для field definition в массивах `field_by_name` и `field_by_id`. Ниже приведен код для иллюстрации этой идеи.
    
    ```lua
    function protobuf.message(name, message)
        local field_by_name = {}
        local field_by_id = {}
        for field_name, field in pairs(message) do
            local field_def = {
                type = field[1],
                name = field_name,
                id = field[2],
            }
            field_by_name[field_def.name] = field_def -- !!
            field_by_id[field_def.id] = field_def     -- !!
        end
        return {
            type = 'message',
            name = name,
            field_by_name = field_by_name,
            field_by_id = field_by_id,
        }
    end
    ```
  </details>

### Enum

Перечислимый тип (`enum` в C, `enum` в avro-schema) задается следующим образом в `.proto`-файлах.

```protobuf
enum EventType {
  PUT = 0;
  DELETE = 1;
}
```

API для Lua:

```lua
protobuf.enum('EventType', {
    ['PUT'] = 0,
    ['DELETE'] = 1,
})
```

- Функция `protobuf.enum` возвращает такую таблицу (под крутилкой).

  <details>
  <summary>(крутилка)</summary>

    ```lua
    {
        type = 'enum',
        name = 'EventType',
        id_by_value = {
            ['PUT'] = 0,
            ['DELETE'] = 1,
        },
        value_by_id = {
            [0] = 'PUT',
            [1] = 'DELETE',
        },
    }
    ```
  </details>

### Вложенный `message`

В `.proto`-файлах поле, содержащее `message`, задается следующим образом.

```protobuf
message Event {
  EventType type = 1;
  KeyValue kv = 2;
  KeyValue prev_kv = 3;
}
```

В Lua мы тоже позволяем в качестве имени типа указать `message`.

```lua
protobuf.message('Event', {
    type = {'bytes', 1},
    kv = {'KeyValue', 2},
    prev_kv = {'KeyValue', 3},
})
```

- Функция возвращает следующую таблицу (под крутилкой).

  <details>
  <summary>(крутилка)</summary>

    ```lua
    {
        type = 'message',
        name = 'Event',
        field_by_name = {
            type = {
                type = 'bytes',
                name = 'type',
                id = 1,
            },
            kv = {
                type = 'KeyValue',
                name = 'kv',
                id = 2,
            },
            prev_kv = {
                type = 'KeyValue',
                name = 'prev_kv',
                id = 3,
            },
        },
        field_by_id = {
            [1] = {
                type = 'bytes',
                name = 'type',
                id = 1,
            },
            [2] = {
                type = 'KeyValue',
                name = 'kv',
                id = 2,
            },
            [3] = {
                type = 'KeyValue',
                name = 'prev_kv',
                id = 3,
            },
        },
    }
    ```
  </details>

### Массивы (ключевое слово `repeated`)

В `.proto`-файлах массивы задаются с помощью ключевого слова `repeated`.

```protobuf
message RangeResponse {
  ResponseHeader header = 1;
  repeated mvccpb.KeyValue kvs = 2; // !!
  bool more = 3;
  int64 count = 4;

```

Интерфейс для Lua тоже использует ключевое слово `repeated`.

```lua
protobuf.message('RangeResponse', {
    header = {'ResponseHeader', 1},
    kvs = {'repeated KeyValue', 2}, -- !!
    more = {'bool', 3},
    count = {'int64', 4},
})
```

- Возвращает следующую таблицу (под крутилкой).

  <details>
  <summary>(крутилка)</summary>

    ```lua
    {
        type = 'message',
        name = 'RangeResponse',
        field_by_name = {
            header = {
                type = 'ResponseHeader',
                name = 'header',
                id = 1,
            },
            kvs = {
                type = 'KeyValue',
                name = 'kvs',
                id = 2,
                repeated = true,                        -- !!
            },
            more = {
                type = 'bool',
                name = 'more',
                id = 3,
            },
            count = {
                type = 'int64',
                name = 'count',
                id = 4,
            },
        },
        field_by_value = {
            [1] = {
                type = 'ResponseHeader',
                name = 'header',
                id = 1,
            },
            [2] = {
                type = 'KeyValue',
                name = 'kvs',
                id = 2,
                repeated = true,                        -- !!
            },
            [3] = {
                type = 'bool',
                name = 'more',
                id = 3,
            },
            [4] = {
                type = 'int64',
                name = 'count',
                id = 4,
            },
        },
    }
    ```
  </details>

### Определение протокола

Объект `protocol` в нашем API примерно соответствует `.proto`-файлу — это набор сообщений и перечислимых типов.

```lua
protobuf.protocol({
    protobuf.message(<...>),
    protobuf.message(<...>),
    protobuf.enum(<...>),
    protobuf.enum(<...>),
})
```

- Функция `protobuf.protocol` возвращает следующую таблицу (под крутилкой).

  <details>
  <summary>(крутилка)</summary>

    ```lua
    {
        ['MessageName_1'] = {
            type = 'message',
            name = 'MessageName_1',
            field_by_name = <...>,
            field_by_id = <...>,
        },
        ['EnumName_1'] = {
            type = 'enum',
            name = 'EnumName_1',
            value_by_name = <...>,
            value_by_id = <...>,
        },
    }
    ```
  </details>

Функция проверяет, что все используемые сообщения и перечислимые типы были определены, а также что не было двух определений с одним именем.

### Методы объекта `protocol`

Объект `protocol` предоставляет методы `encode` и `decode`.

```lua
local proto = protobuf.protocol(<...>)

proto:encode('MessageName', <..data..>)
proto:encode('EnumName', <..data..>)
proto:encode('int64', <..data..>)
proto:encode('bytes', <..data..>)
-- <...>

proto:decode('MessageName', <string>)
proto:decode('EnumName', <string>)
proto:decode('int64', <string>)
proto:decode('bytes', <string>)
-- <...>
```

## Преобразования различных типов данных

### `float`

`:encode()` принимает `number`. НЕ принимает `cdata<int64_t>` и `cdata<uint64_t>`.

`:decode()` возвращает `number`.

Возможна потеря точности на `:encode()`.

<details>
<summary>Мотивация</summary>

По поводу `cdata<int64_t>` и `cdata<uint64_t>` было размышление, что мы можем их получить из источника, не различающего целые числа и числа с плавающей точкой. Скажем, из `json.decode()`. Но даже в JSON энкодеры пишут числа с плавающей точкой с `.0` в конце (проверил `json.dumps()` в Python), а тарантульный `json.decode()` декодит такие числа в `number` (даже большие).
    
Кажется, что значения типа `cdata<float>` и `cdata<double>` не должны возникать в приложении/модуле, если `ffi.cast()` не сделан намеренно. А делать его мотивация [пропала](https://github.com/tarantool/doc/issues/3561).
</details>    

### `double`

`:encode()` принимает `number`. НЕ принимает `cdata<int64_t>` и `cdata<uint64_t>`.

`:decode()` возвращает `number`.

Мотивация: см. выше для `float`.

### `int32`, `uint32`, `sint32`, `fixed32`, `sfixed32`

`:encode()` принимает `number`, `cdata<int64_t>`, `cdata<uint64_t>`.

`:decode()` возвращает `number`.

Ошибка на `:encode()` от `number` с ненулевой дробной частью.

Ошибка на `:encode()` на значение за пределами области определения целевого типа.

`:decode()` тоже выдает ошибку на значение за пределами области определения типа.

<details>
<summary>Мотивация</summary>

Одно дело, когда неизвестные поля, которые мы не будем обрабатывать за исключением передачи в ответе или других запросах, складываются в `_unknown_fields` (см. раздел «[Маршаллинг новых данных по старой схеме](#user-content-marshalling)»). Другое дело, когда данные, которые мы потенциально будем обрабатывать, оказываются за пределами указанной области определения. Кажется, что лучше в этом случае выдать явную ошибку.
</details>

| Тип protobuf | Соответствует типу C | Область определения |
| --- | --- | --- |
| `int32` | `int32_t` | [-2^31; 2^31-1] |
| `uint32` | `uint32_t` | [0, 2^32-1] |
| `sint32` | `int32_t` | [-2^31; 2^31-1] |
| `fixed32` | `uint32_t` | [0, 2^32-1] |
| `sfixed32` | `int32_t` | [-2^31; 2^31-1] |

### `int64`, `uint64`, `sint64`, `fixed64`, `sfixed64`

`:encode()` принимает `number`, `cdata<int64_t>`, `cdata<uint64_t>`.

`:decode()` возвращает `number`, `cdata<int64_t>`, `cdata<uint64_t>` в зависимости от величины значения и типа в схеме (примерно как `msgpack.decode()`).

Ошибка на `:encode()` на `number` с ненулевой дробной частью.

Ошибка на `:encode()` на значение за пределами области определения целевого типа.

| Тип protobuf | Соответствует типу C | Область определения |  |
| --- | --- | --- | --- |
| `int64` | `int64_t` | [-2^63; 2^63-1] |  |
| `uint64` | `uint64_t` | [0, 2^64-1] |  |
| `sint64` | `int64_t` | [-2^63; 2^63-1] |  |
| `fixed64` | `uint64_t` | [0, 2^64-1] |  |
| `sfixed64` | `int64_t` | [-2^63; 2^63-1] |  |

Нюансы:

- `:encode()` принимает целочисленные значения типа `number` на всей области определения целевого типа, включая значения за диапазоном [-2^53; 2^53].
  <details>
  <summary>Мотивация</summary>
        
  Если число целое и укладывается в целевой диапазон (скажем, 2^53+2), то мы не можем знать, произошла ли ранее потеря точности. Сам `:encode()` точность не теряет. Наше дело закодировать — кодируем.
  </details>
      
- `:decode()` возвращает `number` для чисел в диапазоне [-10^14+1; 10^14-1]. Для чисел вне этого диапазона `cdata<uint64_t>` или `cdata<int64_t>` в соответствии со знаковостью типа в схеме.
  <details>
  <summary>Мотивация</summary>
        
  Подход соответствует `msgpack.decode()`, который для больших по модулю чисел выбирает signed/unsigned тип в соответствии с тегом из msgpack (0xcf — uint 64, 0xd3 — int 64).
        
  В отличии от подхода с выбором signed/unsigned на основе значения (либо сравнение с нулем, либо сравнение с 2^63), здесь мы можем по схеме предсказать, какого типа будет значение.
        
  С другой стороны, подход с `cdata<int64_t>` для всех значений меньше 2^63 позволил бы без [проблем](https://github.com/tarantool/tarantool/issues/4089) сравнивать/сортировать значения из разных полей, пока они не выходят за 2^63.
        
  И так, и так есть нюансы. Но в подходе на основе схемы, кажется, несколько больше предсказуемости.
  </details>      

### `bool`

`:encode()` принимает `boolean`.

`:decode()` возвращает `boolean`.

### `string`, `bytes`

`:encode()` принимает `string`.

`:decode()` возвращает `string`.

Проверку на валидность UTF-8 не выполняем.

### `repeated`

`:encode()` принимает `table` с числовыми ключами от 1 до N без пропусков.

`:decode()` возвращает `table` с числовыми ключами от 1 до N без пропусков.

`:encode()` дает ошибку на нечисловые ключи или дырки (`nil` или `box.NULL`).

### `message`

`:encode()` принимает `table` со строковыми ключами.

`:decode()` возвращает `table` со строковыми ключами.

`:encode()` дает ошибку на нестроковые и неизвестные ключи.

`:encode()` добавляет к сообщению содержимое `_unknown_fields` (см. раздел «[Маршаллинг новых данных по старой схеме](#user-content-marshalling)»).

`:decode()` складывает неизвестные поля в `_unknown_fields` (см. там же).

Отсутствие всех или части описанных в схеме ключей — ОК (и на `:encode()`, и на `:decode()`).

### Field presence discipline

Основная статья [тут](https://protobuf.dev/programming-guides/field_presence/).

Краткая суть: есть два поддерживаемых порядка интерпретации полей: `no presence` и `explicit presence`.

`no presence` означает, что различить отсутствие поля и дефолтное значение поля нельзя, `explicit presence` — обратное.

[Дефолтные значения](https://protobuf.dev/programming-guides/proto3/#default) следующие.

| **Protobuf type** | **Protobuf default** | **Lua default** |
| --- | --- | --- |
| `string` | `''` (пустая строка) | `''` |
| `bytes` | `''` (ноль байт) | `''` |
| `bool` | `false` | `false` |
| numeric types | `0`, `0.0`, `-0.0` | `0`, `0.0`, `-0.0`, `0LL`, `0ULL` |
| `enum` | Первое значение (обязано иметь идентификатор 0) | Первое значение (в виде строки) или `0` (в одной из форм) |
| `message` | Отсутствие поля | `nil` или `box.NULL` |

NB: Пустой `message` (`{}`) — не дефолтное значение.

NB 2: Про `repeated` далее.

С точки зрения метода `encode` интерпретация полей следующая.

- Отсутствующее поле **не кодируется** в бинарное представление.
- Недефолтное значение **кодируется** в бинарное представление.
- Дефолтное значение:
    - **не кодируется** в бинарное представление при `no presence`,
    - **кодируется** при `explicit presence`.

С точки зрения метода `decode` интерпретация полей следующая.

- Отсутствующее в бинарном представлении поле:
    - `nil`/дефолт[^1] при `no presence`,
    - `nil` при `explicit presence`.
- Недефолтное значение в бинарном представлении — декодируется.
- Дефолтное значение в бинарном представлении:
    - `nil`/дефолт[^1] при `no presence`,
    - декодируется при `explicit presence`.

[^1]: Предлагается добавить опцию (`set_default` = `<boolean>`, `false` по умолчанию), чтобы запросить результат с проставленными дефолтами для `no presence` полей. Это соответствует [рекомендациям](https://protobuf.dev/programming-guides/proto3/#json) по декодированию `protobuf` в `JSON` (декодирование в Lua-таблицы идейно очень похоже).

Таким образом, при `no presence` дефолтное значение эквивалентно отсутствию поля как на кодировании, так и на декодировании. А при `explicit presence` всегда можно различить эти ситуации после маршаллинга (кодирования-декодирования).

Сведем в таблицу.

| Поле в `message` | `no presence` | `explicit presence` |
| --- | --- | --- |
| Отсутствует | `encode` → нет значения
`decode` → `nil`/дефолт[^1] | `encode` → нет значения
`decode` → `nil` |
| Дефолтное | `encode` → нет значения
`decode` → `nil`/дефолт[^1] | `encode` → есть значение
`decode` → есть значение |
| Недефолтное | `encode` → есть значение
`decode` → есть значение | `encode` → есть значение
`decode` → есть значение |

У типов `protobuf` следующее [поведение](https://protobuf.dev/programming-guides/field_presence/#presence-in-proto3-apis) в `proto3`.

| **Protobuf type** | **Presence discipline** |
| --- | --- |
| `string` | `no presence` |
| `bytes` | `no presence` |
| `bool` | `no presence` |
| numeric types | `no presence` |
| `enum` | `no presence` |
| `message` | `explicit presence` |

`repeated`-поле всегда подразумевает `no presence` в том смысле, что отсутствие поля эквивалентно дефолту — пустому списку.

Тип `Map` подразумевает `no presence`.

Ключевое слово `oneof` включает `explicit presence` для всех полей в блоке.

Также можно включить `explicit presence` с помощью ключевого слова `optional` (неприменимо к полям `oneof`, `repeated`, `Map`).

NB: В `proto2` были ключевые слова `optional` и `required`, в `proto3` в версии [v3.0.0](https://github.com/protocolbuffers/protobuf/releases/tag/v3.0.0) их убрали. Но потом вернули `optional` в [v3.12.0](https://github.com/protocolbuffers/protobuf/releases/tag/v3.12.0) (под CLI-опцией, включили без CLI-опций в [v3.15.0](https://github.com/protocolbuffers/protobuf/releases/tag/v3.15.0)). Поскольку в `proto3` все поля и так опциональные, это ключевое слово только включает `explicit presence`.

Теперь можно составить более полную таблицу (оригинал [тут](https://protobuf.dev/programming-guides/field_presence/#presence-in-proto3-apis)).

| **Protobuf type** | **Default presence discipline** | **`optional`** |
| --- | --- | --- |
| `string` | `no presence` | `explicit presence` |
| `bytes` | `no presence` | `explicit presence` |
| `bool` | `no presence` | `explicit presence` |
| numeric types | `no presence` | `explicit presence` |
| `enum` | `no presence` | `explicit presence` |
| `message` | `explicit presence` | `explicit presence` |
| `repeated <anything>` | `no presence` | N/A |
| `oneof <anything>` | `explicit presence` | N/A |
| `Map<...,...>` | `no presence` | N/A |

### Производительность

Сейчас целимся не в производительность, а в минимально необходимую функциональность, чтобы получить первый фидбек от пользователей. См. также раздел «[приоритезация фич](#user-content-feature-priority)».

В предложенном API результатом `encode` и входными данными для `decode` является Lua-строка. Этот API можно расширять до чтения/записи из/в ibuf (модуль `buffer`) или `cdata<[const] char *>` (как в модуле `msgpack`). Сейчас этого делать не планируем.

Паттерн аллокаций в `encode` хорошо подходит для использования `ibuf` или region allocator. Но на первом этапе мы ограничимся Lua-строками, разве что немного оптимизируем конкатенацию с помощью простого аналога string buffer:

```lua
local acc = {}
for <...> do
    table.insert(acc, <..chunk..>)
end
return table.concat(acc)
```

## Детали реализации

### proto3

Метод `encode` следует формату `proto3`. Это представление более [компактно](https://protobuf.dev/programming-guides/encoding/#packed) по сравнению с `proto2` (`packed` включен по дефолту для `repeated`-полей). В будущем, при необходимости, можно реализовать кодирование в формате `proto2` под опцией (но вполне возможно, что такой необходимости мы не увидим).

### Разбивка по файлам

Вспомогательный внутренний модуль `internal.protobuf_wireformat` реализует поддержку кодирования [четырех низкоуровневых типов](https://protobuf.dev/programming-guides/encoding/#structure): `varint`, `i64`, `len`, `i32`.

Публичный модуль `protobuf` оперирует [protobuf-типами](https://protobuf.dev/programming-guides/proto3/#scalar): `string`, `float`, `int64` и т. д.

<a name="marshalling"></a>
### Маршаллинг новых данных по старой схеме

Перечислимый тип будем трактовать в семантике [open enums](https://protobuf.dev/programming-guides/enum/) (введенной в `proto3`). Неизвестные значения `enum` декодируются в числовой идентификатор (без перевода в строковое представление). `encode` должен принимать числовые значения для `enum`, чтобы можно было раскодировать и закодировать сообщение без потери данных, даже если мы работаем по более старой схеме.

[Неизвестные поля](https://protobuf.dev/programming-guides/proto3/#unknowns) `message` при декодировании сохраняются в поле `_unknown_fields` (тип и содержимое — детали реализации). На кодировании содержимое `_unknown_fields` добавляется в бинарное представление. Цель та же: чтобы можно было раскодировать и закодировать сообщение без потери данных по старой схеме.

[Мотивация](https://github.com/protocolbuffers/protobuf/issues/272#issuecomment-99582374) для этих двух фич такая: хочется добавлять поля в клиент (например, для эксперимента) и получать их обратно без обновления сервера.

## Приоритеты и шаги реализации

<a name="feature-priority"></a>
### Приоритезация фич

Критерием промышленной применимости считаем возможность дать команду etcd по протоколу gRPC с помощью встроенного http-клиента с сообщением, закодированным с помощью модуля `protobuf`.

Приоритезируем функциональность protobuf в соответствии с этим критерием: то, что нужно для общения с etcd, то считаем более важным.

В будущем можем усилить критерий поддержкой gRPC-протоколов других популярных инструментов.

### Планируем сделать, но попозже

На первом шаге делаем энкодер (метод `encode`), а декодер — после него отдельным PR’ом.

Первым шагом реализуем поддержку стандартных Lua-типов + cdata 64 bit numbers. Поддержка специфичных тарантульных типов (`uuid`, `decimal`, `datetime`, `interval`, `varbinary`) будет в дальнейших работах.

Спецификатор [`oneof`](https://protobuf.dev/programming-guides/proto3/#oneof) [как бы не влияет](https://protobuf.dev/programming-guides/encoding/#oneofs) на бинарное представление, но на самом деле presence discipline полей [меняется](https://protobuf.dev/programming-guides/field_presence/#presence-in-proto3-apis) на `explicit presence`. Если удаленный клиент/сервер [полагается на эту семантику](https://protobuf.dev/programming-guides/field_presence/#considerations-for-change-compatibility), то удаление `oneof` будет несовместимым.

С другой стороны, presence discipline для `oneof`-полей в [протоколе](https://github.com/etcd-io/etcd/blob/v3.5.11/api/etcdserverpb/rpc.proto) etcd не выглядит значимым и, кажется, можно отложить эту функциональность.

NB: `repeated` и `Map` поля запрещены внутри `oneof`-блока (но можно заключить их в дополнительный `message` — тогда можно).

Поддержка спецификатора `optional` [была бы полезной](https://github.com/protocolbuffers/protobuf/issues/1606) (ради `explicit presence`), но в протоколе etcd не используется, и можно отложить его реализацию.

[Тип `Any`](https://protobuf.dev/programming-guides/proto3/#any) можно реализовать на стороне пользователя с точки зрения кодирования-декодирования, см. формальное описание [тут](https://github.com/protocolbuffers/protobuf/blob/e3dcdfddcf412650f13bf299d2f5126f51f8d330/src/google/protobuf/any.proto). Аналогично с другими [well-known types](https://protobuf.dev/reference/protobuf/google.protobuf/). Эти типы, впрочем, могут иметь кастомную логику на стороне языкового рантайма. На первом шаге оставим нереализованными.

[Тип `Map`](https://protobuf.dev/programming-guides/proto3/#maps) можно имитировать с помощью `repeated`-поля с `message` с ключем и значением. Это удобный синтаксический сахар, но пока не приоритет для нас.

### Не планируем к реализации

[Расширения](https://protobuf.dev/programming-guides/extension_declarations/) объявлены как неподдерживаемые в `proto3`, что, кажется, значит, что от их использования отказываются.

[Группы](https://protobuf.dev/programming-guides/proto2/#groups) объявлены deprecated, не планируем к реализации.

Ключевое слово [`reserved`](https://protobuf.dev/programming-guides/proto3/#fieldreserved) нам, кажется, не очень интересно в декларации протокола потому, что она, скорее, будет вторична по отношению к исходным `.proto`-файлам.

Ключевое слово [`packed`](https://protobuf.dev/programming-guides/encoding/#packed) не планируем поддерживать, но будем кодировать все `repeated`-поля в компактном представлении, как предписывает стандарт `proto3` (декодировать будем оба варианта). Если понадобится поддерживать `proto2` или отдельно ключевое слово `packed` для каких-либо старых систем, можно будет сделать это отдельно.

NB: `packed` применяется к скалярным `repeated`-полям, кроме `string` и `bytes`.

NB: Декодировать `non-packed` представление из бинарного формата необходимо уметь, это прямое [требование](https://protobuf.dev/programming-guides/encoding/#packed) спецификации (см. конец раздела).

[Текстовый формат](https://protobuf.dev/reference/protobuf/textformat-spec/) сериализации не планируем. Для вывода в человекочитаемом представлении, по идее, встроенных json и yaml должно быть достаточно.

## Рассмотренные альтернативы

### Реализация в виде отдельного модуля

Плюс реализации в виде отдельного модуля в отдельном от тарантула релизном цикле и возможности доставлять до пользователя исправления/улучшения без обновления тарантула.

С другой стороны, мы хотим потенциально переиспользовать/улучшить нашу подсистему сериализаторов, реализованную внутри тарантула. Модуль «на борту» позволит нам продвинуться в этом направлении.

### Использование готового инструмента `protoc`

Этот подход реализован в [starwing/lua-protobuf](https://github.com/starwing/lua-protobuf) и [sean-lin/protoc-gen-lua](https://github.com/sean-lin/protoc-gen-lua). Он подразумевает компиляцию `.proto`-файлов и, кажется, что менее удобен для разработки приложений, чем динамическое создание схемы в рантайме. Для скриптового языка более естественным выглядит динамическое создание схемы.

Есть еще реализация в виде модуля для `protoc`: [indygreg/lua-protobuf](https://github.com/indygreg/lua-protobuf). Здесь генерируется Lua/C код. Проблемы у этого подхода аналогичны предыдущему.

Стоит принять во внимание, что `protoc` довольно тяжелый, и не хотелось бы его встраивать в тарантул или в модуль.

Есть биндинг к сишной библиотеке [μpb](https://github.com/protocolbuffers/protobuf/tree/main/upb): [protobuf/lua](https://github.com/protocolbuffers/protobuf/tree/main/lua) в экспериментальном статусе.

Учитывая, что бинарное представление довольно простое (сравнимо с msgpack), выглядит разумным реализовать свой энкодер и декодер.

В соответствии с этим подходом сделан модуль [Neopallium/lua-pb](https://github.com/Neopallium/lua-pb). Правда, он реализует `proto2` (см. [тут](https://github.com/Neopallium/lua-pb/issues/21)). Что интересно, здесь есть парсер `.proto`-файлов на lpeg.

### Реализация парсера `.proto`-файлов

Мы рассматривали это как альтернативу для Lua-интерфейса описания схемы данных. Это удобно для пользователя: можно использовать один и тот же `.proto`-файл как в клиенте, так и в сервере. Но мы бы хотели получить на первом этапе работающий эндокер и декодер меньшим количеством усилий.

Парсер рассматриваем как одну из задач на будущее. Для этого фиксируем представление схемы, возвращаемое функциями `protobuf.message`, `protobuf.enum` и `protobuf.protocol`.

### Варианты API для `message`

```lua
protobuf.message('KeyValue', {
    protobuf.field('bytes', 'key', 1),
    protobuf.field('int64', 'create_revision', 2),
    protobuf.field('int64', 'mod_revision', 3),
    protobuf.field('int64', 'version', 4),
    protobuf.field('bytes', 'value', 5),
    protobuf.field('int64', 'lease', 6),
})
```

```lua
protobuf.message('KeyValue', {
    [1] = {'bytes', 'key'},
    [2] = {'int64', 'create_revision'},
    [3] = {'int64', 'mod_revision'},
    [4] = {'int64', 'version'},
    [5] = {'bytes', 'value'},
    [6] = {'int64', 'lease'},
})
```

```lua
protobuf.message('KeyValue', {
    key = {'bytes', 1},
    create_revision = {'int64', 2},
    mod_revision = {'int64', 3},
    version = {'int64', 4},
    value = {'bytes', 5},
    lease = {'int64', 6},
})
```

### Варианты API для `enum`

```lua
protobuf.enum('EventType', {
    protobuf.enum_value('PUT', 0),
    protobuf.enum_value('DELETE', 1),
})
```

```lua
protobuf.enum('EventType', {
    [0] = 'PUT',
    [1] = 'DELETE',
})
```

```lua
protobuf.enum('EventType', {
    ['PUT'] = 0,
    ['DELETE'] = 1,
})
```

### Варианты API для `repeated`

```lua
protobuf.message('RangeResponse', {
    protobuf.field('ResponseHeader', 'header', 1),
    protobuf.repeated('KeyValue', 'kvs', 2),        -- !!
    protobuf.field('bool', 'more', 3),
    protobuf.field('int64', 'count', 4),
})
```

```lua
protobuf.message('RangeResponse', {
    [1] = {'ResponseHeader', 'header'}
    [2] = {'repeated KeyValue', 'kvs'},             -- !!
    [3] = {'bool', 'more'},
    [4] = {'int64', 'count'},
})
```

```lua
protobuf.message('RangeResponse', {
    header = {'ResponseHeader', 1},
    kvs = {'repeated KeyValue', 2},                 -- !!
    more = {'bool', 3},
    count = {'int64', 4},
})
```

### Варианты API для `protocol`

```lua
protobuf.protocol({
    protobuf.message(<...>),
    protobuf.message(<...>),
    protobuf.enum(<...>),
    protobuf.enum(<...>),
})
```

```lua
local proto = protobuf.protocol()
proto:message('MessageName_1', <..message def..>)
proto:enum('EnumName_1', <..enum def..>)
proto:consistency_check()
```

```lua
local proto = protobuf.protocol()
proto:add(protobuf.message(<...>))
proto:add(protobuf.enum(<...>))
proto:consistency_check()
```

### Методы объекта или функции модуля

```lua
proto:encode('MessageName', <..data..>)
proto:encode('EnumName', <..data..>)
proto:encode('int64', <..data..>)
proto:encode('bytes', <..data..>)
-- <...>

proto:decode('MessageName', <string>)
proto:decode('EnumName', <string>)
proto:decode('int64', <string>)
proto:decode('bytes', <string>)
-- <...>
```

```lua
protobuf.consistency_check(<protocol>)
protobuf.encode(<protocol>, <message/enum/scalar name>, <..data..>)
protobuf.decode(<protocol>, <message/enum/scalar name>, <string>)
```

### Кодирование чисел шире целевого типа

Вопрос в следующем: что делать, если нам дали число больше 2^32-1 для поля с типом `uint32`?

Можно предположить, что удаленный пир с более новой схемой обновил этот тип до `uint64`. Мы можем закодировать значение, используя более широкий тип, и маршаллить без потерь данные, закодированные по новой схеме, через пира со старой схемой.

С другой стороны, более вероятным сценарием является то, что у удаленного пира тоже `uint32` в схеме. Значение за пределами области определения [обрежутся](https://protobuf.dev/programming-guides/proto3/#updating) (см. 4-й пункт) на стороне удаленного пира. Другими словами, значение декодируется неверное, но сигнализировать об этом никто не будет.

Лучше сразу на `:encode()` бросить ошибку, чем тихо корраптить часть данных.

Аналогичным образом поступаем на `:encode()` с отрицательным числом, которое подано в качестве значения для беззнакового целевого типа: бросаем ошибку.

## Дополнительные материалы

NB: Предыдущий RFC можно посмотреть [здесь](https://gist.github.com/Totktonada/310dea47d65c926c6cb35d9f9f50bd3b).

- Этот сниппет описывает несколько вариантов API. Мы остановились на следующих (под крутилкой).
    - message: var3
    - enum: var3
    - repeated: var3
    - protocol definition: var A
    - encode/decode as methods

## Список изменений документа

| 2024-03-01 | Первая версия готова для ревью |
| --- | --- |
| 2024-03-04 | * Добавил раздел «список изменений документа».
* GRPC → gRPC
* Summary: упомянул, что парсер `.proto`-файлов — отдельная задача.
* Summary: упомянул, что реализуем семантику `proto3`.
* API: добавил небольшое введение со ссылками на документацию.
API: переместил ссылки на proto-файлы etcd в подписи к примерам.
* Производительность: добавил ссылку на раздел про приоритезацию фич. |
| 2024-03-05 | * Summary: упомянул запросы в etcd в качестве первичной цели. |
| 2024-03-07 | * Исправил опечатку в примере возвращаемого значения в разделе «вложенный `message`»: ‘key’ → ‘type’. |
| 2024-03-20 | * Уточнил описание поведения для `message` в разделе «преобразования различных типов данных»: отдельно описал поведение на `:encode()` для неизвестных полей в таблице и интерпретацию поля `_unknown_fields`. |
| 2024-04-05 | * API: Добавил рекомендацию переиспользовать одинаковые таблички field definition в `protobuf.message()` и иллюстрирующий пример кода. |
| 2024-04-05 | * Документ заапрувлен всеми ревьюверами. |
| 2024-04-07 | * Добавил ссылку на тикет на гитхабе. |
| 2025-09-11 | * Экспортировал в GitHub Wiki. |
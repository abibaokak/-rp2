# NewYearAdvent

Отдельный адвент-календарь для Paper 1.21.11: `/advent` открывает меню с 20 окнами
с 12 по 31 декабря. 31 декабря — последняя, самая большая награда.

Плагин не меняет NewYears: они работают независимо, а снежинки и крафтовые предметы
совместимы (общие PDC-ключи `newyears`).

## Файлы

- Плагин: https://raw.githubusercontent.com/abibaokak/-rp2/2219b53e2d816a977802babb2fc116ef4fca11c6/NewYearAdvent-1.0.0.jar
- Ресурспак: https://raw.githubusercontent.com/abibaokak/-rp2/e3e469633104076f65c447b212cbb634fa39d543/advent-style.zip
- SHA1 ресурспака: `147f3a31689659f8653844d78279b3869b418ea9`
- SHA1 jar: `fbd1f0893a53bdc4e9a91ba720b9c3f3fb155f25`

## Команды

- `/advent` — открыть адвент-календарь (алиасы `/ad`, `/newyearadvent`)
- `/advent reload` — перечитать конфиг и ресурспак
- `/advent pack` — повторно отправить ресурспак
- `/advent give <player> <type> [amount]` — выдать предмет (оп)

Типы предметов: `snowflake`, `ornament`, `gift_box`, `candy_cane`, `bell`, `star`, `wreath`.

## Адвент

- 12–31 декабря, 20 дней.
- Один подарок в день; пропущенный день можно открыть позже.
- 31 декабря — 64 снежинки и путеводная звезда.
- Админы (`newyearadvent.admin` или `newyears.admin`) могут открыть все дни для теста.
- Прогресс хранится в `plugins/NewYearAdvent/advent.yml`.
- Ресурспак добавляется через `addResourcePack`, поэтому складывается с паком NewYears.

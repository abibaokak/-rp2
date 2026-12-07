# FourMaces + WellyGUI + AnarchyArtifacts — ресурспаки

Красивый ресурспак для **Божественной булавы** из плагина FourMaces,
**зимнее (лёд/снег) оформление всех GUI** для плагина WellyGUI и
**3D-модели 13 сфер + сферовых деталей** для AnarchyArtifacts.

Булава получает кастомную модель через `CustomModelData: 421001`.

В плагине FourMaces 1.1.0 (config-version 5) Божественная булава по умолчанию
получает **Density X**, **Breach X** и **Fire Aspect V**, а сам плагин умеет
отправлять пак игрокам (секция `resource-pack` в `config.yml`).

WellyGUI 1.0.0 отправляет отдельный пак `wellygui-style.zip`: он перекрашивает
текстуры контейнеров в **ледяную зимнюю гамму** (тёмно-синие панели, ледяные
слоты, иней, снежинки, морозные тултипы и хотбар) и меняет заголовки GUI
в `ru_ru`/`en_us`, включая инвентарь по клавише **E**
(его нельзя переименовать через Bukkit/Paper).

## Файлы

| Файл | Что внутри | Ссылка |
|---|---|---|
| `pugalopack.zip` | Candy Halloween **+** FourMaces God Mace | `https://raw.githubusercontent.com/abibaokak/-rp2/main/pugalopack.zip` |
| `fourmaces-godmace.zip` | Только FourMaces God Mace | `https://raw.githubusercontent.com/abibaokak/-rp2/main/fourmaces-godmace.zip` |
| `wellygui-style.zip` | Зимнее GUI для WellyGUI (инвентарь + E) | `https://raw.githubusercontent.com/abibaokak/-rp2/main/wellygui-style.zip` |
| `wellygui-style-winter.zip` | То же зимнее GUI (версионная копия) | `https://raw.githubusercontent.com/abibaokak/-rp2/main/wellygui-style-winter.zip` |
| `anarchyartifacts-rp.zip` | 13 сфер (объёмный куб), сферовые детали и осколок Энда (3D-модели) | `https://raw.githubusercontent.com/abibaokak/-rp2/main/anarchyartifacts-rp.zip` |

`pugalopack.zip` специально сделан под сервер с Candy-праздником:
`https://raw.githubusercontent.com/abibaokak/-rp2/main/pugalopack.zip`.
Самого Candy плагин не работает, а Божественная булава должна остаться текстуры
под праздничное оформление.

## Установка

### Вариант 1 — FourMaces сам отправит пак (для всех)

В `plugins/FourMaces/config.yml`:

```yaml
resource-pack:
  enabled: true
  url: 'https://raw.githubusercontent.com/abibaokak/-rp2/main/fourmaces-godmace.zip'
  cache-bust: true
```

После `/fourmaces reload` пак разошлётся всем игрокам автоматически.
Проверка: `/fourmaces diag` (должен показать `CustomModelData: 421001`)
и `/fourmaces pack all`, чтобы разослать пак повторно.

Если ссылка на GitHub недоступна, положите `plugins/FourMaces/fourmaces-godmace.zip`
на свой хостинг и укажите URL в `url`.

### Вариант 2 — WellyGUI отправляет зимнее оформление GUI

В `plugins/WellyGUI/config.yml`:

```yaml
resource-pack:
  enabled: true
  # Ссылка, закреплённая за коммитом: клиент никогда не возьмёт старый пак из кэша.
  url: 'https://raw.githubusercontent.com/abibaokak/-rp2/8a836574ae19b6480f2aa3d1b4fe8496efc6a17d/wellygui-style-winter.zip'
  sha1: '74226BF61019D9853E1C1183BC0283979E27B88E'
  cache-bust: true
```

После `/wellygui reload` пак разошлётся всем игрокам автоматически.
Повторно разослать всем: `/wellygui pack`.

Обновление без рестарта: замените `url` на ссылку нового коммита и `sha1`
на SHA1 нового файла, затем выполните `/wellygui reload` и `/wellygui pack`.

### Вариант 3 — через Candy

В `plugins/Candy/config.yml` уже должен быть блок:

```yaml
resource-pack:
  send: true
  url: 'https://raw.githubusercontent.com/abibaokak/-rp2/main/pugalopack.zip'
```

Не рекомендуется: сервер Candy не поддерживает пак, потому что в нём Божественная булава.
Если Candy раздаёт пак, у FourMaces выставьте `resource-pack.enabled: false`,
чтобы игроки не получали два пака.

### Вариант 4 — стандартный resource pack

Пропишите в `server.properties`:

```properties
resource-pack=https://raw.githubusercontent.com/abibaokak/-rp2/main/fourmaces-godmace.zip
resource-pack-sha1=a683c1e97fdd6ea08cff526b16fd4594de420a02
resource-pack-prompt={"text":"Божественная булава FourMaces","color":"gold"}
```

Этот пункт нужен только если не используется ни один из плагинов выше.

### Вариант 5 — AnarchyArtifacts отправляет свой пак

Плагин AnarchyArtifacts 1.1.4+ сам раздаёт `anarchyartifacts-rp.zip`
и складывает его с остальными паками сервера через `Player#addResourcePack`.
В `plugins/AnarchyArtifacts/config.yml`:

```yaml
resource-pack:
  enabled: true
  url: 'https://raw.githubusercontent.com/abibaokak/-rp2/main/anarchyartifacts-rp.zip'
  sha1: 'auto'
  cache-bust: true
  force: false
  prompt: '<gradient:#F1E9FF:#8B5CF6><bold>WellyFun</bold></gradient> <#C7D7E5>— сферы и артефакты</#C7D7E5>'
```

После `/artifacts reload` пак уходит новым игрокам; повторно разослать всем —
`/artifacts pack`. В паке: 13 сфер кубической формы со скруглёнными рёбрами
(базовый предмет — голова игрока `PLAYER_HEAD`), сферовая деталь и осколок
Энда (собственные 3D-модели и текстуры, без свечения чарования).

## SHA1

| Файл | SHA1 |
|---|---|
| `fourmaces-godmace.zip` | `a683c1e97fdd6ea08cff526b16fd4594de420a02` |
| `pugalopack.zip` | `466badc38efda038fe6328cb62e53641992dcf06` |
| `wellygui-style.zip` | `74226bf61019d9853e1c1183bc0283979e27b88e` |
| `wellygui-style-winter.zip` | `74226bf61019d9853e1c1183bc0283979e27b88e` |
| `anarchyartifacts-rp.zip` | `B031F3BB795DB6D46778F0FDAC91E82E79E4DC0E` |

## Совместимость

* **Minecraft 1.21.1-1.21.3** — используется legacy-формат `overrides` и `custom_model_data`.
* **Minecraft 1.21.4-1.21.11+** — используется современный формат `assets/minecraft/items/mace.json`.
* Диапазон форматов пака: `34-99` (`supported_formats`, `min_format`/`max_format`),
  поэтому пак принимается и старыми клиентами (в том числе через ViaVersion),
  и актуальными версиями.
* Пак не требует Oraxen или ItemsAdder. Достаточно кастомной булавы с `CustomModelData: 421001`.
* В праздничном паке для Candy текстуры булавы добавлены в legacy-overrides для совместимости.

## Как получить Божественную булаву

1. Скрафтите 4 блока булавы FourMaces.
2. Сложите их в наковальне 3×3 угловым или крестом.
3. В центре положите обычную булаву.
4. После крафта Божественная булава автоматически получает кастомную модель
   и зачарования Density X, Breach X и Fire Aspect V.

Если Божественная булава уничтожается (лава, кактус, падение, взрыв крипера), срабатывает
страховка — см. настройку `reset-god-craft-on-destruction: true`.
Булава не уничтожается полностью, поэтому пак не «слетает».

## Если что-то не отображается

1. Выполните `/fourmaces diag` — проверьте наличие `CustomModelData` предмета в руке
   и записи в конфиге. Если CMD нет, выполните `/fourmaces refresh`.
2. Убедитесь, что пак отправляется: в консоли после входа игрока должна быть строка
   `Ресурспак отправлен игроку ...`. Если её нет — проверьте `resource-pack.enabled: true`
   (или настройку Candy).
3. Если в логе `FAILED_DOWNLOAD` — ссылка недоступна в вашей стране (GitHub иногда
   блокируется провайдером). Положите `fourmaces-godmace.zip` на свой хостинг
   и укажите его в `resource-pack.url`.
4. Пак применяется к предмету, созданному до переустановки пака. Выполните
   `/fm refresh` — плагин пересоздаст предметы в инвентаре, эндер-сундуке, на складе,
   в рамке и в подвешенных энтити-предметах. После этого перезайдите на сервер.
5. Папка `.minecraft/server-resource-packs` иногда мешает: удалите её или запустите
   сервер и клиент заново. После исправления вручную скачайте пак.
6. Если установлены Oraxen или ItemsAdder и в них есть предмет `god_mace`,
   возможен конфликт моделей — отключите `use-oraxen` / `use-itemsadder` в конфиге
   FourMaces, чтобы использовалась модель из этого пака.

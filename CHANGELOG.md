# История изменений / Changelog

## v0.1.3 — Steam Workshop compatibility

### Русский

- Исправлено определение корня активной модификации через штатный реестр модов игры.
- Каталог Maps, помощник SHA-256 и манифест Code.cfg берутся из одной активной копии.
- Выключенные копии не участвуют в выборе; если включено несколько копий мода, проверка возвращает ошибку.
- Сохранены существующий механизм сетевой проверки и стандартная случайная генерация карт.
- Автор подтвердил успешную сетевую игру после установки обновления из Workshop.

### English

- Resolve the active mod directory through the game's native mod registry.
- Read Maps, the SHA-256 helper and Code.cfg from the same active installation.
- Ignore disabled copies and reject multiple enabled copies.
- Preserve the existing multiplayer verification mechanism and standard random map generation.
- The author reported a successful multiplayer test after installing the Workshop update.

## v0.1.2

### Русский

- Стабильная локальная версия с каталогом пользовательских карт и проверкой совместимости.
- Исправлен порядок инициализации SHA-помощника и обмена сообщениями после готовности игроков.
- Устранена наблюдавшаяся потеря связи при запуске проверенного сетевого матча.

### English

- Stable local version with a custom map catalog and compatibility checks.
- Adjusted SHA helper initialization and message exchange timing after players become ready.
- Fixed the connection loss observed when starting the tested multiplayer match.

[Install via Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3858163876)

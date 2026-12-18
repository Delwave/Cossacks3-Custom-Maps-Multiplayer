<p align="center">
  <img src="assets/cover.jpg" alt="Cossacks 3 — Custom Maps Multiplayer" width="440">
</p>

<h1 align="center">Cossacks 3 — Custom Maps Multiplayer</h1>

<p align="center">
  Пользовательские карты в сетевой игре · Custom maps in multiplayer
</p>

<p align="center">
  <strong>v0.1.3</strong> · <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3858163876">Steam Workshop</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="https://github.com/Delwave/Cossacks3-Custom-Maps-Multiplayer/issues">Issues</a>
</p>

---

[Русский](#русский) · [English](#english)

## Русский

**Custom Maps Multiplayer** — неофициальная модификация для «Казаков 3», позволяющая играть с друзьями на пользовательских картах. Стандартная случайная генерация при этом сохраняется.

### Возможности

- Сетевая игра на собственных заранее подготовленных картах.
- Стандартный генератор случайных карт.
- Добавление карт без изменения программных файлов мода.
- Проверка версии модификации, SHA-256 карты и её конфигурации перед запуском пользовательской карты.
- Поддержка установки через Steam Workshop, в том числе в другой библиотеке Steam.

### Установка

1. Откройте [страницу мода в Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3858163876) и нажмите **Подписаться**.
2. Дождитесь загрузки в Steam.
3. Откройте штатный менеджер модификаций Cossacks 3 и включите мод, установленный из Workshop.
4. Убедитесь, что другие копии Custom Maps Multiplayer выключены. Запустите игру.

### Как добавить свою карту

Готовые карты не входят в мод. Для каждой карты нужна пара файлов с одинаковым именем: `.map` и `.cfg` в формате модификации.

Закройте игру и поместите оба файла в каталог активной подписной копии:

```text
<папка библиотеки Steam>/steamapps/workshop/content/
└── 333420/
    └── 3858163876/
        └── Maps/
            ├── my-map.map
            └── my-map.cfg
```

Если папка `Maps` отсутствует, создайте её. Установите идентичную пару файлов у каждого участника. Сохраняйте резервную копию карт вне папки Workshop: Steam может обновлять содержимое подписки.

[Подробная инструкция по подготовке карты и сетевой игре →](docs/MAPS.md#русский)

### Сетевая игра

Создайте сетевую комнату, выберите пользовательскую карту, дождитесь готовности участников и подтверждения совместимости. Если проверка на первом нажатии Start ещё выполняется, дождитесь состояния Verified и повторите запуск. Для обычной игры выберите Random map.

### Требования и ограничения

- Лицензионная копия Cossacks 3.
- Одинаковая версия мода и идентичные файлы карты и конфигурации у всех участников.
- Карты не передаются автоматически через лобби.
- Одновременно должна быть активна только одна копия Custom Maps Multiplayer.
- Совместимость с произвольными другими модами не гарантируется.

### Обновление v0.1.3

Исправлено определение каталога активной модификации: карты и служебные файлы теперь ищутся в реально включённой копии, а не только в фиксированной папке локальной установки. После обновления автор подтвердил работу сетевой игры из Workshop.

[История изменений](CHANGELOG.md) · [Контрольная сумма и границы проверок](docs/VALIDATION.md)

---

## English

**Custom Maps Multiplayer** is an unofficial fan-made mod for Cossacks 3 that lets you play multiplayer matches on custom maps while retaining standard random map generation.

### Features

- Multiplayer on prepared custom maps.
- Standard random map generator.
- Add maps without modifying the mod's program files.
- Mod version, SHA-256 map and metadata compatibility checks before starting a custom map.
- Steam Workshop installation support, including separate Steam library locations.

### Installation

1. Visit the [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3858163876) and click **Subscribe**.
2. Wait for Steam to finish downloading the mod.
3. Open the Cossacks 3 Mod Manager and enable the Workshop copy.
4. Disable any other copy of Custom Maps Multiplayer and launch the game.

### Adding custom maps

No maps are bundled. Each map requires a matching `.map` and mod-format `.cfg` file with the same base name.

Close the game and copy both files into the active Workshop installation:

```text
<Steam library>/steamapps/workshop/content/
└── 333420/
    └── 3858163876/
        └── Maps/
            ├── my-map.map
            └── my-map.cfg
```

Create `Maps` if it is missing. Every player needs the identical pair of files. Keep a backup outside the Workshop folder, since Steam may update subscription content.

[Detailed map preparation and multiplayer guide →](docs/MAPS.md#english)

### Playing multiplayer

Create a multiplayer room, select a custom map, and wait for players to be ready and compatibility verification to complete. If the first Start initiates verification, wait for Verified and press Start again. For a regular match, choose Random map.

### Requirements and limitations

- A legitimate copy of Cossacks 3.
- All players must use the same mod version and identical map and configuration files.
- Maps are not automatically transferred through the lobby.
- Only one copy of Custom Maps Multiplayer should be active.
- Compatibility with arbitrary third-party mods is not guaranteed.

### Update v0.1.3

Fixed the active mod directory resolution. Maps and support files are now read from the enabled installation, rather than a fixed local mod directory. The author reported a successful multiplayer test from the Steam Workshop installation after the update.

[Changelog](CHANGELOG.md) · [Integrity and validation](docs/VALIDATION.md)

---

### Project / Проект

**Author / Автор:** [Delwave](https://github.com/Delwave) (Steam: Azazzinho)

**Distribution / Распространение:** [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3858163876). This repository provides documentation, release information and issue tracking; the playable mod is distributed via Steam Workshop. / Этот репозиторий содержит документацию, сведения о версиях и раздел для сообщений об ошибках; игровой мод распространяется через Steam Workshop.

Unofficial, non-commercial fan project. Cossacks 3 and its underlying game content belong to their respective rights holders. Not affiliated with or endorsed by GSC Game World. / Неофициальный некоммерческий фанатский проект, не связанный с GSC Game World.

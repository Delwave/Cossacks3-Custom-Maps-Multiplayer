# Пользовательские карты / Custom maps

[Русский](#русский) · [English](#english) · [Главная / Home](../README.md)

## Русский

### Подготовка карты

Создайте и сохраните собственную карту в редакторе Cossacks 3. Подготовьте для неё пару файлов с одним идентификатором, например `my-map.map` и `my-map.cfg`. Используйте идентификатор длиной от 1 до 64 символов: строчные латинские буквы, цифры, дефис и подчёркивание.

Если у вас уже есть корректная готовая пара, достаточно скопировать оба файла. Для создания метаданных вручную используйте следующий формат. Пример рассчитан на карту с четырьмя игровыми слотами; число должно соответствовать вашей карте и поддерживаемому игрой пределу.

```ini
section.begin
 Format = 1
 ID = my-map
 Title = My custom map
 Slots = 4
 SHA256 = REPLACE_WITH_ACTUAL_SHA256
section.end
```

В Windows PowerShell, находясь в папке с картой, вычислите её сумму:

```powershell
(Get-FileHash -LiteralPath '.\my-map.map' -Algorithm SHA256).Hash.ToLowerInvariant()
```

Замените `REPLACE_WITH_ACTUAL_SHA256` полученной строкой из 64 шестнадцатеричных символов. Сохраните конфигурацию как `my-map.cfg`, а не `my-map.cfg.txt`. Пример описывает формат метаданных, а не готовую карту.

### Установка карт

1. Закройте игру у всех игроков.
2. Найдите папку активной Workshop-копии: `steamapps/workshop/content/333420/3858163876/Maps` в библиотеке Steam. Создайте `Maps`, если её нет.
3. Скопируйте оба файла в Maps на каждом компьютере. Конфигурацию и карту передавайте вместе: у всех участников должны быть одинаковые байты.
4. Убедитесь, что включена только одна копия мода, и перезапустите игру.

### Запуск

1. Создайте сетевую комнату и выберите нужную карту.
2. Подключите игроков, настройте допустимые слоты и дождитесь Ready.
3. Нажмите Start; если мод ещё выполняет проверку, дождитесь Verified и повторите Start.
4. Если карта отсутствует, проверка не проходит или обнаружена другая версия, исправьте файлы на всех ПК, не отключая проверки.

Для стандартной генерации выберите Random map. Готовые карты не входят в поставку, автоматической передачи через лобби нет.

### Если карты не отображаются

- Убедитесь, что установлена версия v0.1.3 (см. [проверку](VALIDATION.md)).
- Проверьте путь именно активной копии и расширения обоих файлов.
- Проверьте совпадение ID с именами файлов и корректность SHA-256.
- Сохраните свою карту отдельно от каталога Workshop: подписные файлы могут обновляться Steam.

---

## English

### Preparing a map

Create and save your own map in the Cossacks 3 editor. Prepare a matching pair of files using the same ID, such as `my-map.map` and `my-map.cfg`. Use 1–64 lowercase Latin letters, digits, hyphens or underscores for the ID.

If you already have a valid pair, simply copy both files. To create metadata manually, use this format. The example is for a map with four player slots; the value must match your map and the game's supported limit.

```ini
section.begin
 Format = 1
 ID = my-map
 Title = My custom map
 Slots = 4
 SHA256 = REPLACE_WITH_ACTUAL_SHA256
section.end
```

In Windows PowerShell, run this command from the map's folder:

```powershell
(Get-FileHash -LiteralPath '.\my-map.map' -Algorithm SHA256).Hash.ToLowerInvariant()
```

Replace `REPLACE_WITH_ACTUAL_SHA256` with the resulting 64-character hexadecimal string. Save the metadata as `my-map.cfg`, not `my-map.cfg.txt`. This is a metadata example, not a playable map.

### Installing maps

1. Close the game on every player's PC.
2. Locate the active Workshop copy: `steamapps/workshop/content/333420/3858163876/Maps` inside the Steam library. Create Maps if absent.
3. Copy both files into Maps on each PC. Distribute the map and its configuration together, with identical bytes for every player.
4. Enable only one copy of the mod and restart the game.

### Starting a match

1. Create a multiplayer room and select your custom map.
2. Connect players, configure valid slots and wait for Ready.
3. Press Start; if verification is pending, wait for Verified and press Start again.
4. If files are missing, verification fails or versions differ, correct the files on all PCs without disabling integrity checks.

Choose Random map for standard generation. No maps are bundled, and the lobby does not transfer custom map files automatically.

### If maps do not appear

- Verify that v0.1.3 is installed ([integrity check](VALIDATION.md)).
- Check the path of the active copy and both file extensions.
- Check that the ID matches the filenames and that SHA-256 is correct.
- Keep a separate backup of your maps: Steam may update the subscribed content.


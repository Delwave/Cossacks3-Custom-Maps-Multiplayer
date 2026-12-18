# Проверки / Validation

## v0.1.3

**SHA-256 of Code.cfg / SHA-256 файла Code.cfg**

```text
486f50f4b8b6bdaaab1c0659772224272243bb1094faaab5750e33a854d50aa8
```

Run from the root of your installed mod / Выполните в корневой папке установленного мода:

```powershell
Get-FileHash -LiteralPath '.\Code.cfg' -Algorithm SHA256
```

You can check the version in the script / Версию можно проверить в скрипте:

```powershell
Select-String -Path '.\data\scripts\lib\cmp.script' -Pattern 'cmpVersion'
```

Expected / Ожидается: `0.1.3`.

### Русский

- В приложенном автором комплекте проверены SHA-256 всех 14 файлов, перечисленных в Code.cfg. Совпадение суммы самого Code.cfg с суммой, полученной автором в скачанной копии Workshop, также подтверждено.
- Отчёт разработки за 18 декабря 2026 года фиксирует локальные испытания: пустой и отсутствующий Maps, случайная генерация, разные пути активной установки, загрузка пользовательской карты, отказ при изменённых файлах и двух активных копиях. Часть этих испытаний выполнена с тестовыми диагностическими вставками; чистая копия отдельно прошла проверку запуска и контрольных сумм.
- После фактической загрузки обновления в Steam автор сообщил, что сетевая игра работает. Это результат пользовательского испытания, а не заявление о прохождении всех сценариев многопользовательской игры.
- Длительные матчи, все возможные карты, сочетания сторонних модов и полный набор сетевых негативных сценариев не заявлены как проверенные.

### English

- SHA-256 hashes of all 14 files listed in Code.cfg were checked against the author's supplied package. The Code.cfg hash also matches the value reported by the author for the downloaded Workshop copy.
- The development report dated December 18, 2026 records local tests of empty and missing Maps, random generation, different active installation paths, custom map loading, changed-file rejection and multiple-active-copy rejection. Some tests used diagnostic instrumentation; the clean copy was separately checked for startup and integrity.
- After uploading the update to Steam, the author reported working multiplayer. This is a user-reported test, not a claim that every multiplayer scenario was validated.
- Long matches, every possible map, third-party mod combinations and all multiplayer failure scenarios have not been claimed as tested.

[Home / Главная](../README.md)

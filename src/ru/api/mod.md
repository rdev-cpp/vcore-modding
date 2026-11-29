# Mod (`mod`)

Работа с ресурсами мода, метаданными и локальным сохранением данных. Все пути проверяются песочницей на выход за пределы каталога мода.

## Метаданные `mod.info`

Таблица только для чтения с полями из `info.json`:
- `mod.info.id`
- `mod.info.name`
- `mod.info.version`
- `mod.info.author`
- `mod.info.description`

## Ресурсы

- `mod.load_sprite(path, ppu)` -> `Sprite | nil`
  Загружает PNG/JPG как `Sprite` (`FilterMode.Point`). `ppu` (Pixels Per Unit) по умолчанию `20`.
- `mod.load_texture(path)` -> `Texture2D | nil`
  Загружает изображение как `Texture2D`.
- `mod.load_sound(path)` -> `AudioClip | nil`
  Синхронно загружает `.wav`, `.ogg` или `.mp3`.
- `mod.read_text(path)` -> `string | nil`
  Читает текстовый файл (JSON, TXT и т.д.).
- `mod.asset_exists(path)` -> `boolean`
  Проверяет наличие файла.
- `mod.get_asset_path(path)` -> `string | nil`
  Возвращает безопасный полный путь к файлу внутри папки мода.

## Сохранение данных (`storage.json`)

Данные сохраняются в файл `storage.json` в папке конкретного мода.

- `mod.save_data(key, value)`
  Сохраняет строковое или числовое значение по ключу `key` и сразу записывает `storage.json`.
- `mod.load_data(key, default_value)` -> `string`
  Возвращает сохраненное значение по ключу `key` или `default_value` (по умолчанию `""`), если ключ не найден.

```lua
local count = tonumber(mod.load_data("launches", "0")) + 1
mod.save_data("launches", tostring(count))
```

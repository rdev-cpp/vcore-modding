# Vehicles (`vehicles`)

Управление транспортом (`Car`, `CarPart`, `Wheel`). В функциях управления можно передавать как корневой `GameObject` машины, так и любую ее деталь.

## Функции

- `vehicles.spawn_karhu(x, y)` / `vehicles.spawn(x, y)` -> `GameObject`
  Спавнит автомобиль Karhu со случайной покраской.
- `vehicles.get_car(go)` -> `Car | nil`
  Возвращает компонент `Car` из объекта, родителей или детей.
- `vehicles.set_engine(go, on)`
  Запускает или глушит двигатель (`on`: `boolean`). Не заведется, если двигатель сломан или машина разбита (`wrecked`).
- `vehicles.set_gear(go, gear)`
  Переключает КПП в ручной режим и выставляет передачу (`-1` задняя, `0` нейтраль, `1..3` вперед).
- `vehicles.set_automatic(go, auto)`
  Включает или выключает автоматическую КПП (`boolean`).
- `vehicles.toggle_part(go, part_name)`
  Открывает/закрывает деталь: `"door"`, `"hood"`, `"trunk"`.
- `vehicles.get_state(go)` -> `table`
  Возвращает `{ running, gear, automatic, engine_ok, wrecked }`.
- `vehicles.puncture_wheel(wheel_go, x, y)`
  Прокалывает колесо `Wheel` в точке `(x, y)`.

## Пример

```lua
local car = vehicles.spawn_karhu(0, 2)
vehicles.set_engine(car, true)
vehicles.toggle_part(car, "hood")
```

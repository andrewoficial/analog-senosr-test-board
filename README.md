# analog-senosr-test-board

Тестовая плата для аналоговых датчиков + прошивка (ESP).

## Структура

- `docs/` — документация проекта
  - `docs/datasheets/` — даташиты на датчики и компоненты
  - `docs/notes/` — заметки, расчёты, ссылки
- `hardware/` — электроника (KiCad)
  - `hardware/kicad/` — исходники проекта KiCad (схема, плата, проект)
  - `hardware/exports/` — экспорт (Gerber, PDF, BOM, 3D)
- `firmware/` — прошивка для ESP

## Быстрый старт

1. Открыть проект KiCad из `hardware/kicad/`.
2. Прошивка ESP — в `firmware/` (добавить проект PlatformIO/ESP-IDF по мере необходимости).

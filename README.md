# Оптимизация для FreakRating

Предзагружает чанки карты, чтобы она открывалась быстрее.

## Файлы

| Файл | Куда положить |
|---|---|
| `mods/optimization.js` | в папку `mods` рядом со `start.bat` |

## Установка

1. Скачай `mods/optimization.js`.
2. Положи в `FreakRating-Clean\mods\optimization.js`.
3. Запусти `start.bat`.

## Для сборки из исходников (по желанию)

В `src/main/gpu.ts` уже включены флаги:
- `ignore-gpu-blocklist`
- `enable-gpu-rasterization`
- `enable-zero-copy`
- `force_high_performance_gpu`

В `src/preload/preload.ts` есть дублирующая функция `prefetchMap()`.

Чтобы убрать мод — удали `optimization.js` из папки `mods`.

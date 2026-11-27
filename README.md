# Оптимизация

Предзагрузка чанков карты и GPU-флаги.

## Все файлы мода

| Файл в репозитории | Куда ставить |
|---|---|
| `mods/optimization.js` | `FreakRating-Clean\mods\optimization.js` |
| `client/src/main/gpu.ts` | исходник клиента: `enable-gpu-rasterization`, `enable-zero-copy`, `ignore-gpu-blocklist`, `force_high_performance_gpu` |
| `client/src/preload/preload.ts` | исходник клиента: функция `prefetchMap()` |

## Простая установка

Скачай `optimization.js`, положи в `mods`, запусти `start.bat`.
GPU-флаги уже прописаны в чистой сборке; для полной сборки из исходников используй `client\`.

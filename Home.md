## Добро пожаловать в Russain Railway Simulator (RRS)!

![2026-03-31_14-22-58_screenshot](https://github.com/user-attachments/assets/86211143-691c-4c5a-86cb-c5cd6bb58e90)

# 📘 Russian Railway Simulator — Technical Wiki

[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](https://github.com/maisvendoo/RRS/blob/v1.9.0-devel/LICENSE)
[![Version: 1.9.0-devel](https://img.shields.io/badge/Version-1.9.0--devel-orange.svg)](https://github.com/maisvendoo/RRS/releases)
[![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-green.svg)](https://isocpp.org/)
[![Platform: Windows/Linux](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey.svg)](https://github.com/maisvendoo/RRS)

---

## 📋 О проекте

**Russian Railway Simulator (RRS)** — свободный кроссплатформенный симулятор железнодорожного транспорта с открытым исходным кодом, ориентированный на моделирование магистральных локомотивов и поездов российского производства.

Проект распространяется под лицензией **GPL-2.0** и включает полный комплект средств разработки (SDK) для создания пользовательского контента.

### Ключевые характеристики

| Компонент | Реализация |
|-----------|-----------|
| **Язык разработки** | C++17 (основной), C, Lua, GLSL |
| **Система сборки** | CMake |
| **Графический API** | Vulkan (через VulkanSceneGraph) |
| **Формат моделей** | glTF 2.0 с поддержкой PBR-материалов |
| **Физический движок** | Собственная реализация: продольная динамика, взаимодействие колесо-рельс, пневматические и электрические схемы |
| **Скриптинг** | Lua + sol2 bindings |
| **Интерфейс** | Qt6, vsgImGui |
| **Аудио** | OpenAL |

---

## 🏗 Архитектура проекта

Репозиторий организован по модульному принципу, что обеспечивает изоляцию подсистем и упрощает разработку дополнений:

RRS/
├── cmake/                 # Скрипты сборки и конфигурации CMake
├── common-headers/        # Общие заголовочные файлы
├── simulator/             # Ядро симуляции: физика, логика, управление
├── viewer/                # Визуализация: рендеринг, камера, пост-обработка
├── route_editor/          # Инструменты редактирования маршрутов
├── lua/                   # Интеграция Lua-скриптов и API для сценариев
├── network/               # Сетевой код: репликация, команды, синхронизация
├── sound-manager/         # Управление аудио-потоками и 3D-звуком
├── filesystem/            # Абстракция работы с файловой системой
├── sdk/                   # Публичный SDK: заголовки, библиотеки, примеры
├── routes/                # Базовые маршруты и сценарии
└── addons/                # Пользовательские дополнения и моды

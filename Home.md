# Добро пожаловать в Russian Railway Simulator (RRS)!

![2026-03-31_14-22-58_screenshot](https://github.com/user-attachments/assets/86211143-691c-4c5a-86cb-c5cd6bb58e90)

# 📘 Russian Railway Simulator — Technical Wiki

[![License: GPL-2.0](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](https://github.com/maisvendoo/RRS/blob/v1.9.0-devel/LICENSE)
[![Version: 1.9.0-devel](https://img.shields.io/badge/Version-1.9.0--devel-orange.svg)](https://github.com/maisvendoo/RRS/releases)
[![Language: C++17](https://img.shields.io/badge/Language-C%2B%2B17-green.svg)](https://isocpp.org/)
[![Platform: Windows/Linux/macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](https://github.com/maisvendoo/RRS)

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

Симулятор организован по модульному принципу, что обеспечивает изоляцию подсистем и упрощает разработку дополнений.

## 🔓 Открытая разработка и вклад в проект

Проект развивается в открытом репозитории на GitHub, где доступны:

* **Исходный код** всех основных модулей симулятора
* **История коммитов** с детальным описанием изменений
* **Issue Tracker** для сообщений об ошибках и предложений по улучшению
* **GitHub Discussions** для технических обсуждений и координации разработки

### Требования для сборки

| Платформа | Компилятор | Примечания |
|-----------|-----------|-----------|
| **Windows** | MinGW ≥ 13.1.0 |  |
| **Linux / Unix-like** | GCC с поддержкой C++17 | Требуется установка системных пакетов зависимостей |



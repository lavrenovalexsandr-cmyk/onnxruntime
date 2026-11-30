# ONNX Runtime 1.27.1 — зависимости для Buildroot / RK3588

Документ фиксирует версии сторонних компонентов, закреплённые в исходниках ONNX Runtime тега `v1.27.1`, и правила их использования при кросс-сборке под RK3588.

> Важно: наличие зависимости в `cmake/deps.txt` не означает, что она нужна в каждой конфигурации. Часть компонентов подключается только при включении соответствующих возможностей (Python API, тесты, XNNPACK, CUDA, TensorRT и т. п.). Для первой цели проекта — минимальный ONNX Runtime с CPU Execution Provider, без Python API и тестов — следует включать только зависимости, реально требуемые выбранными CMake-опциями.

## 1. Целевая конфигурация проекта

- ONNX Runtime: **1.27.1**
- Тег исходников: `v1.27.1`
- Целевая архитектура: **AArch64 / ARM64 (RK3588)**
- Система сборки: **Buildroot**, кросс-компиляция из чистого Docker-контейнера
- Первый этап: **CPU Execution Provider**
- Python API: выключен
- Unit tests / benchmarks: выключены
- XNNPACK: выключен на первом этапе
- CUDA / TensorRT / DirectML / CoreML / другие платформенные EP: выключены
- Используются host-инструменты, собранные или предоставленные Buildroot; пакеты хостовой Ubuntu/Docker сами по себе не считаются зависимостями target-системы.

## 2. Основные зависимости ONNX Runtime

Версии и SHA1 ниже взяты из `cmake/deps.txt` тега `v1.27.1`. Для сборки используем закреплённые исходники, если не доказано, что системный пакет Buildroot совместим по версии, CMake target и ABI.

| Компонент | Закреплённая версия / ревизия | SHA1 архива из `deps.txt` | Примечание |
|---|---|---|---|
| Abseil C++ | `20250814.0` | `a9eb1d648cbca4d4d788737e971a6a7a63726b07` | Базовая C++ зависимость |
| FlatBuffers | `v23.5.26` | `59422c3b5e573dd192fead2834d25951f1c1670c` | В CMake указан поиск версии 23.5.9 или новее |
| Eigen | commit `1d8b82b0740839c0de7f1242a3585e3390ff5f33` | `05b19b49e6fbb91246be711d801160528c135e34` | Не заменять произвольным Eigen 3.4.0: в комментарии deps.txt отмечены необходимые изменения поверх 3.4.0 |
| ONNX | `v1.21.0` | `321d4acc807c8e0fb0bbcc0424a143dffde1e846` | Включает генерацию/сборку ONNX protobuf-кода |
| Protobuf | `v21.12` | `7cf2733949036c7d52fda017badcab093fe73bfa` | Для сборки нужен host-executable `protoc`; target-библиотека и host-компилятор protobuf — разные артефакты |
| RE2 | `2024-07-02` | `646e1728269cde7fcef990bf4a8e87b047882e88` | Регулярные выражения |
| date | `v3.0.1` | `2dac0c81dc54ebdd8f8d073a75c053b04b56e159` | CMake подключает date |
| nlohmann/json | `v3.11.3` | `5e88795165cc8590138d1f47ce94ee567b85b4d6` | JSON headers/library |
| Microsoft GSL | `v4.2.1` | `1094e3bb7a8af763dcb136ccd676e6e75e614eec` | Заголовочная библиотека |
| SafeInt | `3.0.28` | `23f252040ff6cb9f1fd18575b32fa8fb5928daac` | Заголовочная библиотека |
| Boost mp11 | `boost-1.82.0` | `9bc9e01dffb64d9e0773b2e44d2f22c51aace063` | ONNX Runtime может получить mp11 отдельно; наличие полного Boost в Buildroot не обязательно |

### CPUINFO

| Компонент | Закреплённая ревизия | SHA1 |
|---|---|---|
| pytorch/cpuinfo | `403d652dca4c1046e8145950b1c0997a9f748b57` | `30b2a07fe4bae8574f89176e56274cacdd6d135b` |

В `onnxruntime_external_deps.cmake` CPUINFO включается при `onnxruntime_ENABLE_CPUINFO`; поддержка проверяется по целевой архитектуре. Для Linux AArch64 архитектура входит в список поддерживаемых. Решение включать CPUINFO в конечную минимальную конфигурацию следует зафиксировать в Buildroot recipe явно.

## 3. Host-инструменты

Host-инструменты исполняются на машине сборки (в Docker), а не на RK3588. Нельзя путать host-инструмент с target-библиотекой.

| Инструмент | Требование / версия | Назначение |
|---|---|---|
| CMake | **не ниже 3.28** для исходников ONNX Runtime 1.27.1 | Генерация сборки |
| Python 3 | Версия, поддерживаемая build scripts ONNX Runtime и Buildroot | Скрипты конфигурации/сборки; Python API при этом может быть выключен |
| Protobuf `protoc` | Из Protobuf `21.12` либо проверенная совместимая host-версия | Генерация C++ protobuf исходников |
| GNU make или Ninja | В соответствии с выбранным генератором CMake | Запуск сборки |
| `patch` | Host utility | Применение патчей зависимостей |
| `pkg-config` | По необходимости выбранных Buildroot-пакетов | Поиск системных библиотек |

Фактические версии host-инструментов следует брать из `output/main/host`, а не из `/usr/bin` контейнера.

## 4. Условные зависимости из deps.txt

Следующие компоненты закреплены в исходном `cmake/deps.txt`, но не должны автоматически включаться в минимальную CPU-конфигурацию. Их подключение определяется опциями ONNX Runtime.

| Компонент | Версия / ревизия | Когда может понадобиться |
|---|---|---|
| cxxopts | commit `3c73d91c0b04e2b59462f0a741be8c07024c1bc0` | Утилиты/инструменты |
| dlpack | commit `5c210da409e7f1e51ddf445134a4376fdbd70d7d` | При `onnxruntime_ENABLE_DLPACK` |
| FP16 | commit `0a92994d729ff76a58f692d3028ca1b64b145d91` | Определённые kernels / EP |
| FXdiv | commit `63058eff77e11aa15bf531df5dd34395ec3017c8` | Зависимые kernels |
| Google Benchmark | `v1.8.5` | Benchmarks |
| GoogleTest | `v1.17.0` | Unit tests |
| XNNPACK | commit `3cf85e705098622d59056dcb8f5f963ea7bb0a00` | Только при `onnxruntime_USE_XNNPACK` |
| psimd | commit `072586a71b55b7f8c584153d223e95687148a900` | XNNPACK / SIMD kernels |
| pthreadpool | commit `dcc9f28589066af0dbd4555579281230abbf74dd` | XNNPACK |
| pybind11 | `v3.0.2` | При включённом Python API |
| mimalloc | `v2.1.1` | При `onnxruntime_USE_MIMALLOC` |
| TensorBoard | commit `373eb09e4c5d2b3cc2493f0949dc4be6b6a45e81` | Training / профилирование в соответствующих сценариях |
| ONNX-TensorRT | commit `d5dce67db7c2e64b07e055571f5ec06f7f254de2` | TensorRT EP |
| CUTLASS | `v4.4.2` | CUDA kernels |
| ONNX Runtime Extensions | commit `c24b7bab0c12f53da76d0c31b03b9f0f8ec8f3b4` | Extensions |
| DirectX-Headers | `v1.613.1` | DirectML / Windows |
| cuDNN Frontend | `v1.12.0` | CUDA/cuDNN |
| Dawn | commit `ec7b457e5bb1fcec6f59733c4f3dd84d2f885a38` | WebGPU |
| KleidiAI | `v1.20.0` | Определённые ARM kernels |
| KleidiAI-QMX | commit `2f10c9a8d32f81ffeeb6d4885a29cc35d2b0da87` | Определённые ARM/Qualcomm kernels |
| Duktape | `v2.7.0` | Сценарии, использующие Duktape |
| Vulkan-Headers | `v1.4.344` | Vulkan EP |

Также в deps.txt присутствуют отдельные архивы protoc для Windows, Linux x86/x86_64, Linux AArch64 и macOS. Для сборки в Linux Docker на x86_64 нужен host-вариант, а не AArch64 target-вариант.

## 5. Правила выбора между Buildroot и upstream-зависимостью

1. **Не считать наличие заголовочного каталога достаточным условием.** Нужно сверить точную версию, CMake package config, имена импортируемых targets и ABI.
2. Если версия системного пакета Buildroot отличается от закреплённой версии ONNX Runtime, по умолчанию используем upstream-архив с SHA1 из `cmake/deps.txt`.
3. Системную библиотеку Buildroot используем только после отдельной проверки совместимости и явного отключения FetchContent для соответствующей зависимости.
4. Host-инструменты и target-библиотеки учитываем раздельно. Например, `protoc` должен запускаться на x86_64 Docker host, а protobuf runtime должен быть собран для AArch64.
5. Не полагаемся на пакеты, случайно установленные в Docker через apt. Сборка должна воспроизводиться в чистом контейнере за счёт Buildroot host tools и явно описанных исходников.
6. Не загружаем условные зависимости, если соответствующая функция отключена.
7. Для каждого локального архива проверяем SHA1 перед сборкой.

## 6. Что проверить в Buildroot перед написанием окончательного .mk

- Версию host CMake в `output/main/host/bin/cmake` (требуется >= 3.28).
- Наличие и версию host Python.
- Наличие host `protoc` и его версию.
- Какие из Abseil, Eigen, FlatBuffers, Protobuf, RE2 и других библиотек реально собраны в `output/main/build`.
- Для каждого потенциально переиспользуемого пакета — версию, staging headers, CMake config и экспортируемые targets.
- Отдельно решить, включаем ли CPUINFO и какие минимальные kernels/optimizations нужны на первом этапе.

## 7. Источник истины

- Исходный тег: [ONNX Runtime v1.27.1](https://github.com/lavrenovalexsandr-cmyk/onnxruntime/tree/v1.27.1)
- Файл с закреплёнными архивами и SHA1: `cmake/deps.txt`
- CMake-логика подключения: `cmake/external/onnxruntime_external_deps.cmake`

Этот документ — инвентаризация upstream-закреплений и план проверки для Buildroot. Он **не утверждает**, что все перечисленные зависимости необходимы для минимальной CPU-сборки, и не заменяет проверку фактической конфигурации CMake.

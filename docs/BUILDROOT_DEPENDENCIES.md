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

## 2. Сверочная таблица зависимостей: ONNX Runtime и текущий Buildroot

Версии ONNX Runtime и SHA1 закреплены в `cmake/deps.txt` тега `v1.27.1`. Состояние Buildroot заполнено по фактическому выводу инвентаризации пользователя. Это снимок текущей конфигурации, а не утверждение, что все перечисленные компоненты обязательно нужны минимальной CPU-сборке.

Статусы:
- **Подходит** — версия/назначение удовлетворяют известному требованию; повторная сборка не нужна.
- **Не подходит** — обнаруженное содержимое не соответствует закреплённой зависимости или нужный компонент отсутствует.
- **Проверить** — есть потенциальная совместимость, но её нельзя подтвердить только по имени и версии; нужны CMake targets, заголовки, ABI или проверка сборкой.

| Компонент | Требуется ONNX Runtime 1.27.1 | Что есть в Buildroot | Статус | Комментарий |
|---|---|---|---|---|
| Abseil C++ | `20250814.0` | `20260107.1` (`libabseil-cpp`); заголовки, `abslConfig.cmake` и `abslTargets.cmake` присутствуют; экспортируется набор `absl::...` targets | **Проверить** | `abseil-cpp.cmake` задаёт `FIND_PACKAGE_ARGS 20250814 NAMES absl`, поэтому более новая Buildroot-версия может быть найдена через `find_package`; иначе включается FetchContent. ORT дополнительно линкует явно заданный список `ABSEIL_LIBS` (включая `absl::time_zone`, `absl::civil_time`, `absl::kernel_timeout_internal` и др.). Проверить наличие всего списка и успешность конфигурации; наличие части целей и более новая версия сами по себе не доказывают совместимость |
| FlatBuffers | `v23.5.26` (в CMake минимально указана версия 23.5.9) | `25.2.10` target и host; target CMake config экспортирует `flatbuffers::flatbuffers` | **Кандидат на переиспользование** | ORT ищет пакет через `FIND_PACKAGE_ARGS 23.5.9 NAMES Flatbuffers flatbuffers`; установленная версия 25.2.10 удовлетворяет минимальному ограничению и экспортирует требуемую `flatbuffers::flatbuffers`. Если пакет не будет найден, ORT соберёт закреплённый FlatBuffers. Проверить фактический выбор в CMake configure |
| Eigen | commit `1d8b82b0740839c0de7f1242a3585e3390ff5f33` | `3.4.0` с `Eigen3Config.cmake` | **Не используется по умолчанию** | В обычном (не vcpkg) пути ORT напрямую включает `cmake/external/eigen.cmake`, где Eigen объявлен через FetchContent без `FIND_PACKAGE_ARGS`; значит, системный Eigen Buildroot не выбирается. В vcpkg-пути используется `find_package(Eigen3 CONFIG REQUIRED)`. Для нашей сборки ожидается закреплённая ревизия из `deps.txt` |
| ONNX | `v1.21.0` | Не обнаружен в текущем инвентаре | **Не используется из Buildroot** | ORT вызывает FetchContent с `FIND_PACKAGE_ARGS NAMES ONNX onnx` без явного ограничения версии; если подходящий CMake-пакет ONNX с целями `ONNX::onnx`/`ONNX::onnx_proto` не найден, собирает закреплённый ONNX v1.21.0. В текущем Buildroot-профиле пакет не обнаружен, поэтому ожидается внутренняя сборка ORT |
| Protobuf | `v21.12` | В Buildroot recipe задана версия `33.5`; пакет не собран/не включён в текущей конфигурации; host `protoc` не найден | **Требуется отдельная настройка** | ORT объявляет Protobuf через FetchContent с `FIND_PACKAGE_ARGS NAMES Protobuf protobuf` без ограничения версии, но для кросс-компиляции требует host-исполняемый `ONNX_CUSTOM_PROTOC_EXECUTABLE`. При его задании target Protobuf собирается из исходников, а сборка собственного protoc отключается. Без заданного пути ORT пытается скачать host-бинарник protoc 21.12 для x86_64 Linux; если не может определить/получить его, конфигурация завершается ошибкой. Для воспроизводимой сборки следует явно задать host protoc 21.12 и собирать target runtime из закреплённого исходника 21.12. Не смешивать 33.5 и 21.12 без отдельной проверки |
| RE2 | `2024-07-02` | Не обнаружен (`BR2_PACKAGE_RE2` не включён) | **Не используется из Buildroot** | ORT объявляет RE2 через FetchContent с `FIND_PACKAGE_ARGS NAMES re2`; поскольку пакет Buildroot не обнаружен, ожидается загрузка и сборка закреплённой версии. Отдельно добавлять RE2 в Buildroot для первого варианта не требуется |
| date | `v3.0.1` | Найден только Boost Date Time (`boost_date_time-1.83.0`), отдельная библиотека `date` не обнаружена | **Не используется из Buildroot** | ORT ищет отдельный пакет Howard Hinnant/date версии `3...<4` через `FIND_PACKAGE_ARGS 3...<4 NAMES date`; Boost.DateTime не является этим пакетом. При отсутствии подходящего `date` ORT собирает закреплённый `v3.0.1` |
| nlohmann/json | `v3.11.3` | Не обнаружен в текущем инвентаре | **Не используется из Buildroot** | ORT допускает установленный `nlohmann_json` версии 3.10 или новее (`FIND_PACKAGE_ARGS 3.10 NAMES nlohmann_json`); если пакет не найден, собирает закреплённую `v3.11.3` |
| Microsoft GSL | `v4.2.1` | `BR2_PACKAGE_GSL` отключён; CMake-пакет в инвентаре не обнаружен | **Не используется из Buildroot** | ORT ищет пакет `Microsoft.GSL` версии 4.0 или новее; при отсутствии собирает закреплённую `v4.2.1`. Для этого компонента отдельное включение Buildroot пока не требуется |
| SafeInt | `3.0.28` | Заголовок `SafeInt.hpp` не обнаружен в показанном инвентаре | **Не используется из Buildroot** | ORT сначала выполняет `find_path(safeint_SOURCE_DIR NAMES "SafeInt.hpp")`; если заголовок не найден, скачивает закреплённый SafeInt `3.0.28` через FetchContent. Это header-only интерфейс `safeint_interface` |
| Boost mp11 | `boost-1.82.0` | Заголовки `boost/mp11` из Boost `1.83.0`; экспортируется `Boost::headers`, но `Boost::mp11` не обнаружен | **Не используется из Buildroot** | В обычном (не vcpkg) пути ORT проверяет `TARGET Boost::mp11`; если цели нет, загружает закреплённый mp11 `boost-1.82.0` и создаёт собственную interface-цель `Boost::mp11`. Наличие заголовков в Boost 1.83 и цели `Boost::headers` само по себе не переключает этот путь |
| pytorch/cpuinfo | commit `403d652dca4c1046e8145950b1c0997a9f748b57` | Собран пакет с commit `8a1772a0c5c447df2d18edf33ec4603a8c9c04a6`; `cpuinfo-config.cmake` и цель `cpuinfo::cpuinfo` присутствуют; `BR2_PACKAGE_CPUINFO=y` | **Кандидат на переиспользование** | При `onnxruntime_ENABLE_CPUINFO=ON` ORT вызывает FetchContent с `FIND_PACKAGE_ARGS NAMES cpuinfo`, а после подключения добавляет алиас `cpuinfo`, если найдена цель `cpuinfo::cpuinfo`. Следовательно, Buildroot-пакет может быть найден и использован; иначе ORT соберёт закреплённую ревизию. Linux sysfs fallback patch применяется в ветке сборки исходников, поэтому при переиспользовании готового пакета этот патч автоматически не применяется. Проверить обнаружение пакета и поведение на Rocket |

### Host-инструменты и средства сборки

Host-инструменты исполняются внутри Docker на машине сборки, а не на RK3588.

| Инструмент | Требование / назначение | Что есть в Buildroot | Статус | Комментарий |
|---|---|---|---|---|
| CMake | Не ниже 3.28 | `4.2.3` | **Подходит** | Использовать `output/main/host/bin/cmake` |
| Ninja | Генератор сборки CMake | `1.13.2` | **Подходит** | Использовать Buildroot host-версию |
| Python 3 | Для build scripts ONNX Runtime | `3.14.3` host и target | **Проверить** | Проверить совместимость скриптов ONNX Runtime 1.27.1 с Python 3.14; наличие Python API в target не планируется |
| Protobuf `protoc` | Host-версия, согласованная с Protobuf `21.12` | В `output/main/host` не найден; Buildroot recipe protobuf указывает `33.5` | **Не подходит** | Нужен host-исполняемый генератор. Не следует смешивать `protoc` 33.5 с target runtime 21.12 без отдельной проверки совместимости; предпочтительно собрать host-инструмент из того же закреплённого исходника 21.12 |
| GNU make | Запуск сборки, если выбран Makefiles generator | Не указан в предоставленном списке host tools | **Проверить** | Проверить наличие в Buildroot host или использовать Ninja |
| `patch` | Применение патчей | Используется host utility; версия не зафиксирована в инвентаризации | **Проверить** | Убедиться, что доступен в чистом контейнере |
| `pkg-config` | Поиск системных библиотек | `2.3.0` | **Подходит** | Использовать Buildroot host-версию |

### Что уже собрано в Buildroot, но не является прямой заменой закреплённых зависимостей

| Пакет Buildroot | Версия | Связь с ONNX Runtime | Статус |
|---|---:|---|---|
| Eigen | `3.4.0` | CMake package присутствует, но штатный ONNX Runtime подключает закреплённый Eigen через FetchContent | **Не используется по умолчанию** |
| FlatBuffers | `25.2.10` | Target CMake config и цель `flatbuffers::flatbuffers` присутствуют | **Проверить** |
| Boost | `1.83.0` | Заголовки mp11 присутствуют; `Boost::mp11` target отсутствует | **Не подходит для автоматического переиспользования** |
| CPUINFO | `8a1772a0c5c447df2d18edf33ec4603a8c9c04a6` | Пакет собран и включён (`BR2_PACKAGE_CPUINFO=y`); `cpuinfo::cpuinfo` target присутствует; ревизия отличается от pin ONNX Runtime | **Кандидат на переиспользование** | ORT ищет готовый `cpuinfo` package; при наличии `cpuinfo::cpuinfo` создаёт алиас `cpuinfo`. Проверить обнаружение CMake и Linux sysfs fallback, который не накладывается на уже установленную библиотеку |
| Abseil C++ | `20260107.1` | Заголовки, `abslConfig.cmake` и `abslTargets.cmake`; присутствуют `absl::...` targets | **Проверить** | ORT допускает поиск установленной версии от `20250814`; нужно сверить полный список `ABSEIL_LIBS` из `cmake/external/abseil-cpp.cmake` и подтвердить успешную конфигурацию |
| PCRE2 | `10.47` | Не является заменой RE2 | **Не подходит** | PCRE2 и RE2 — разные библиотеки; наличие PCRE2 не удовлетворяет `find_package(re2)` в ONNX Runtime |

## 3. Правила выбора host и target зависимостей

1. **Не считать наличие заголовочного каталога достаточным условием.** Нужно сверить точную версию, CMake package config, имена импортируемых targets и ABI.
2. Если версия системного пакета Buildroot отличается от закреплённой версии ONNX Runtime, по умолчанию используем upstream-архив с SHA1 из `cmake/deps.txt`, кроме случаев, где явно подтверждена совместимость.
3. Системную библиотеку Buildroot используем только после отдельной проверки совместимости и явного отключения FetchContent для соответствующей зависимости.
4. Host-инструменты и target-библиотеки учитываем раздельно. Например, `protoc` должен запускаться на x86_64 Docker host, а protobuf runtime должен быть собран для AArch64.
5. Не полагаемся на пакеты, случайно установленные в Docker через apt. Сборка должна воспроизводиться в чистом контейнере за счёт Buildroot host tools и явно описанных исходников.
6. Не загружаем условные зависимости, если соответствующая функция отключена.
7. Для каждого локального архива проверяем SHA1 перед сборкой.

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
- Для Abseil (`20260107.1`) сверить полный список `ABSEIL_LIBS` с экспортированными Buildroot targets и подтвердить конфигурацией. Для CPUINFO проверить фактическое обнаружение `cpuinfo::cpuinfo` в кросс-сборке и учесть, что sysfs fallback patch ORT не применяется к уже установленному пакету.
- Проверить через CMake configure, что Buildroot FlatBuffers 25.2.10, Abseil и CPUINFO действительно выбраны как системные пакеты, а не заменены FetchContent.
- Protobuf: подготовить host `protoc` 21.12 и явно передать `ONNX_CUSTOM_PROTOC_EXECUTABLE`; target Protobuf 21.12 ORT собирает из закреплённого исходника.
- Остальные отсутствующие библиотеки (RE2, date, nlohmann/json, Microsoft GSL, SafeInt, mp11 и ONNX) штатная логика ORT может собрать из закреплённых исходников; отдельные Buildroot-пакеты для первого CPU-варианта не обязательны.
- Проверить остальные отсутствующие в инвентаризации компоненты: ONNX, nlohmann/json, Microsoft GSL и SafeInt. В текущем выводе они не обнаружены; это предварительный результат поиска, а не проверка всех возможных путей установки.
- Для каждого потенциально переиспользуемого пакета — версию, staging headers, CMake config и экспортируемые targets.
- Отдельно решить, включаем ли CPUINFO и какие минимальные kernels/optimizations нужны на первом этапе.

## 7. Источник истины

- Исходный тег: [ONNX Runtime v1.27.1](https://github.com/lavrenovalexsandr-cmyk/onnxruntime/tree/v1.27.1)
- Файл с закреплёнными архивами и SHA1: `cmake/deps.txt`
- CMake-логика подключения: `cmake/external/onnxruntime_external_deps.cmake`

Этот документ — инвентаризация upstream-закреплений и план проверки для Buildroot. Он **не утверждает**, что все перечисленные зависимости необходимы для минимальной CPU-сборки, и не заменяет проверку фактической конфигурации CMake.

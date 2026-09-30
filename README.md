# OpenWrt Package CI

Shared GitHub Actions infrastructure for building OpenWrt packages with the OpenWrt SDK.
It contains the common build helper, target matrix generator, and reusable workflow.

Общая инфраструктура GitHub Actions для сборки пакетов OpenWrt с помощью OpenWrt SDK.
Содержит скрипт сборки, генератор матрицы целевых платформ и переиспользуемый workflow.

## Описание

Общая логика сборки вынесена сюда, чтобы не хранить одинаковые копии `openwrt-build.sh`, `openwrt-matrix.py` и GitHub Actions workflow в каждом репозитории пакета.

Репозитории пакетов содержат только собственные файлы пакета, `openwrt-build.env` и небольшой workflow, который вызывает reusable workflow из этого репозитория.

## Содержание

- [Разработка и проверка изменений](#%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D0%B8-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9)
- [Версии и каналы OpenWrt](#%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B8-%D0%B8-%D0%BA%D0%B0%D0%BD%D0%B0%D0%BB%D1%8B-openwrt)
- [Сборка](#%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0)
- [Использование](#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
- [Структура проекта](#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
- [Лицензия](#%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F)

## Разработка и проверка изменений

**Опорные символы для изменения поведения:**

1. `openwrt-matrix.py:openwrt_matrix` и `OpenWrtTarget.as_matrix_item` - сбор допустимых target/subtarget и полей матрицы; схема должна совпадать с ожиданиями workflow.
1. `openwrt-build.sh:package_names` и `prepare_package_dir` - выбор пакетов и подготовка каталогов сборки; изменение формата переменных сверяйте с `openwrt-build.env` пакетов.

**Основные точки изменения:**

- `openwrt-build.sh` - общий сценарий сборки пакетов с помощью OpenWrt SDK;
- `openwrt-matrix.py` - поиск и фильтрация target/subtarget для матрицы;
- `.github/workflows/openwrt-build.yml` - переиспользуемый workflow GitHub Actions.

**Поток сборки:** `workflow_call` получает `openwrt_version` (или прежний `tag_name`), `package`, `include` и `exclude`. `generate-config` нормализует версию и вызывает `openwrt-matrix.py`, который читает нужный канал OpenWrt, фильтрует `target/subtarget` и получает `pkgarch`. Задача `build` создаёт job для каждой записи матрицы, копирует `openwrt-build.sh` в каталог вызывающего проекта и собирает пакет с помощью SDK. Готовые файлы кладутся в каталог `artifacts/`: для стабильных версий они публикуются как GitHub Release, а для Snapshot загружаются как GitHub Actions artifacts. При запуске через `act` также используются artifacts.

**Граница конфигурации:** `openwrt-build.sh` загружает `openwrt-build.env` из каталога, где расположен сам скрипт. Именно поэтому workflow копирует его в репозиторий пакета. `PACKAGE_DIRS` задаёт каталоги исходных пакетов, а `PACKAGE_OUTPUTS` сопоставляет их с именами выходных APK. Изменения параметров вызова, переменных окружения и схемы JSON-матрицы нужно согласовывать между тремя файлами и вызывающими репозиториями.

**Побочные эффекты сборочного сценария:** `openwrt-build.sh` использует рабочий каталог SDK и перед копированием локальных описаний пакетов удаляет соответствующий `package/<имя>` через `rm -rf`. Восстановление после ошибки распаковки SDK также удаляет частично извлечённый каталог. Не держите ручные изменения в этих каталогах; проверяйте значения `WORK_DIR`, `PACKAGE_DIRS` и выбор SDK до запуска на рабочей машине.

**Проверка изменений:** При правке матрицы проверьте нормализацию версии, include/exclude, пустую выборку и получение `pkgarch`; при правке сборки - режимы `install`, `build-router`, `build-target` и параметры `openwrt-build.env`. Изменения reusable workflow затрагивают все репозитории `*-openwrt-package`, особенно использующие `@main`. Проверка выполнения CI требует GitHub Actions и доступа к SDK.

## Версии и каналы OpenWrt

Версия указывается явно, независимо от пути, куда сохраняются APK:

| Значение | Ветка OpenWrt | Каталог SDK |
|---|---|---|
| `25.12.6` | стабильный релиз | `releases/25.12.6/targets/` |
| `25.12-SNAPSHOT` | снапшот ветки 25.12 | `releases/25.12-SNAPSHOT/targets/` |
| `SNAPSHOT` | master (текущая разработка) | `snapshots/targets/` |

Для сборки OpenWrt `master` передавайте `SNAPSHOT`: это имя канала публикации SDK. Аргумент `master` не принимается, чтобы не путать ветку Git с версией OpenWrt. Для релизных веток Snapshot указывается префикс версии, например `25.12-SNAPSHOT`.

При сборке Snapshot SDK всегда скачивается заново: его архив может меняться, не меняя имени. GitHub Actions не кэширует его между запусками. Snapshot APK может перестать соответствовать прошивке после обновления ABI или репозиториев OpenWrt; тестируйте на совместимом снимке системы.

## Сборка

Конкретный список OpenWrt target и subtarget формируется `openwrt-matrix.py`.

Сам пакет собирается `openwrt-build.sh` в соответствующем OpenWrt SDK.

Изменения, добавленные в ветку `main` этого репозитория, будут использоваться последующими CI-запусками всех package-репозиториев, которые ссылаются на:

```yaml
uses: karen07/openwrt-package-ci/.github/workflows/openwrt-build.yml@main
```

Таким образом, общую логику CI достаточно изменить в одном месте.

**Граница совместимости:** ссылки вида `@main` не закрепляют версию общего workflow. Новые изменения в `main` могут повлиять на последующие сборки вызывающих репозиториев без правок их собственного кода. При изменении входных параметров workflow или формата `openwrt-build.env` следует одновременно сверять все репозитории-потребители.

## Использование

В репозитории OpenWrt-пакета находится небольшой workflow:

```yaml
jobs:
  build:
    uses: karen07/openwrt-package-ci/.github/workflows/openwrt-build.yml@main
```

Пример вызова reusable workflow для master Snapshot:

```yaml
jobs:
  build:
    uses: karen07/openwrt-package-ci/.github/workflows/openwrt-build.yml@main
    with:
      openwrt_version: SNAPSHOT
      package: all
      include: x86/64
```

Для стабильной версии замените `SNAPSHOT` на `25.12.6`, а для Snapshot ветки 25.12 - на `25.12-SNAPSHOT`. Старый вход `tag_name` продолжает работать, но новое имя `openwrt_version` однозначнее. Если указаны оба, приоритет имеет `openwrt_version`.

При запуске CI reusable workflow получает содержимое вызывающего репозитория, загружает общие build scripts из `openwrt-package-ci` и запускает сборку с параметрами из `openwrt-build.env`.

Точно такой же выбор работает при ручной сборке:

```sh
./openwrt-build.sh build-target all 25.12.6 x86 64 x86_64 artifacts
./openwrt-build.sh build-target all 25.12-SNAPSHOT x86 64 x86_64 artifacts
./openwrt-build.sh build-target all SNAPSHOT x86 64 x86_64 artifacts
```

Последний аргумент `artifacts` - **название выходного каталога**, а не канал OpenWrt. Его можно заменить любым другим каталогом или вовсе опустить (тогда APK сохраняется в текущем каталоге).

Snapshot в GitHub Actions загружается как артефакт выполнения, а не в GitHub Release с постоянно перезаписываемым тегом `vSNAPSHOT`. Для стабильных версий логика GitHub Releases не меняется.

Пример `openwrt-build.env`:

```sh
PACKAGE_DIRS="
antiblock
"

PACKAGE_OUTPUTS="
"
```

Если имя создаваемого APK отличается от имени каталога пакета, это можно указать через `PACKAGE_OUTPUTS`:

```sh
PACKAGE_OUTPUTS="
amneziawg=kmod-amneziawg
"
```

## Структура проекта

- `.github/workflows/openwrt-build.yml` - общий reusable GitHub Actions workflow;
- `openwrt-build.sh` - сборка пакетов через OpenWrt SDK;
- `openwrt-matrix.py` - генератор списка OpenWrt target/subtarget для matrix build;

## Лицензия

Проект распространяется под лицензией GNU Affero General Public License v3.0. Подробности см. в файле [LICENSE](LICENSE).

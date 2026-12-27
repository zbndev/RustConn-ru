# Ручное обновление и выпуск RustConnRu

В этом форке **все GitHub Actions workflows запускаются только вручную**.
Push ветки или тега, pull request и расписание не запускают сборку или публикацию.
Синхронизация запускается локально по команде; автоматической публикации нет.

## Ветки и теги

- `origin` — `https://github.com/zbndev/RustConn-ru.git`.
- `upstream` — `https://github.com/totoshko88/RustConn.git`.
- `main` — проверенный код форка вместе с русским переводом и его workflows.
- `update/vX.Y.Z` — временная ветка для просмотра очередного релиза upstream.
- `vX.Y.Z-ru.N` — собственный тег выпуска форка; `N` начинается с 1.

Релиз собирается **из коммита собственного тега**, а не из меняющейся ветки
`main`. Версия `X.Y.Z` должна совпадать с `workspace.package.version` в
`Cargo.toml`. Исправление перевода для той же исходной версии получает следующий
номер `ru.N`; версию Rust workspace ради этого менять не нужно.
Не перемещай уже выпущенные теги.

Номер `ru.N` используется только в теге; версии устанавливаемых пакетов остаются
как у upstream. AppImage и Flatpak называются `RustConnRu-…`, а DEB/RPM сохраняют
имя `rustconn`. Повторный выпуск той же исходной версии не считается новой
версией пакета; для его установки может потребоваться явная переустановка.

```mermaid
flowchart TD
    A[main форка] --> C[Ветка update/vX.Y.Z]
    B -->|Локальная подготовка merge| C
    C --> D[Просмотр изменений, перевод и проверки]
    D --> E[main форка]
    E --> F[Собственный тег vX.Y.Z-ru.N]
    F -->|Ручной запуск| G[Четыре сборки]
    G --> H[Черновик GitHub Release]
    H -->|Ручная проверка и публикация| I[Публичный релиз]
```

## Первичная настройка

1. Сначала проверь и закоммить изменения форка. Локализация, workflows и
   `scripts/manual-release.py` должны входить в коммит, который будет отмечен
   релизным тегом. Не включай чужие незавершённые изменения.
2. Загрузи проверенные коммиты в свой репозиторий. Сам push ничего не запускает.
3. На вкладке **Actions** своего форка явно включи workflows, если GitHub
   отключил их при создании форка.
4. Для команд ниже нужен авторизованный GitHub CLI (`gh`). Workflows используют
   только встроенный `GITHUB_TOKEN`; PAT, OBS, Snap Store и Homebrew secrets не
   нужны.
5. Проверь отдельные настройки GitHub: default CodeQL setup, GitHub Apps и
   внешние интеграции могут иметь собственные триггеры, не управляемые файлами
   этого репозитория. Для workflow `codeql.yml` default CodeQL setup должен быть
   выключен, иначе GitHub отвергает результаты advanced setup.

Удалённый репозиторий upstream добавляется один раз:

```bash
git remote add upstream https://github.com/totoshko88/RustConn.git
```

Не используй **Sync fork** вслепую: он синхронизирует ветку upstream, а здесь
обновления принимаются по конкретному релизному тегу после просмотра.

| Job | What it does |
|-----|-------------|
| `check` | `cargo check --all-targets` |
| `fmt` | `cargo fmt --all -- --check` |
| `hygiene` | The toolchain in `rust-toolchain.toml` equals `RUST_TOOLCHAIN` in `ci.yml` and `release.yml`; `scripts/check-ai-docs.sh`; `scripts/check-dup-deps.sh`; `scripts/check-lint-tables.sh`; `typos`; `cargo-machete`; on a pull request, Conventional Commit subjects for the commits it adds |
| `i18n` | `scripts/check-i18n-escapes.sh`, `check-potfiles.sh`, `check-jump-host-wiring.sh`, `check-feature-ladders.sh`, `check-css.sh`, `check-pot-current.sh` and `check-po-complete.sh` |
| `clippy` | Cleans the workspace crates, runs `cargo clippy --all-targets -- -D warnings`, fails if the log shows nothing was compiled, then runs `cargo doc --no-deps --document-private-items` with `RUSTDOCFLAGS=-D warnings` |
| `test` | `cargo nextest run --profile ci --workspace`, `cargo test --workspace --doc`, `cargo nextest run --profile ci -p rustconn-cli --features full`. The `ci` profile in `.config/nextest.toml` runs every test instead of stopping at the first failure, and lists slow tests |
| `test-core` | `cargo nextest run --profile ci -p rustconn-core --all-features` and its doctests, without the GUI dependencies |
| `property-tests` | `cargo nextest run --profile ci -p rustconn-core --all-features --test property_tests` (25-minute timeout) |
| `gui-tests` | The ignored GUI tests under Xvfb (`scripts/run-ignored-gui-tests.sh`) |
| `gui-smoke` | Builds `rustconn` and starts it under Xvfb (`scripts/gui-smoke.sh`) |
| `rpm-spec` | `rpmspec -P` and `rpmlint` on `packaging/obs/rustconn.spec` |
| `msrv` | `cargo check --all-targets` on Rust 1.95; `RUSTUP_TOOLCHAIN=1.95.0` overrides `rust-toolchain.toml`, and the job fails if another compiler runs |
| `cargo-deny` | Advisories, bans, licences and sources per `deny.toml`, which holds the advisory ignore list. It replaced the separate cargo-audit job |
| `macos-sys` | Clippy and tests of the five `rustconn-*-sys` crates on macOS |
| `macos-formula` | `ruby -c` and `brew style` on `packaging/macos/rustconn.rb` and a check of the committed icon; the build from source is informational (`continue-on-error`) |
| `semver-core` | `cargo semver-checks` of `rustconn-core` against the latest tag. Advisory: `continue-on-error`, and not part of `ci-success` |
| `feature-powerset` | `cargo hack --feature-powerset --depth 2 check` for `rustconn-core` and `rustconn-cli` |
| `packaging-metadata` | `desktop-file-validate` on the desktop entry, also after merging its translations, and `appstreamcli validate --strict` on the metainfo |
| `nix` | `nix flake check --no-build` and `nix build`. On a pull request it runs only when the flake, a `Cargo.toml`, `Cargo.lock` or `packaging/nixpkgs/` changed |
| `ci-success` | Fails when any job except `semver-core` failed or was cancelled |

## Ручное принятие обновления upstream

Подставь действительно выпущенный тег. Запускай помощник из проверенного `main`;
`prepare` требует чистого рабочего дерева.

```bash
python3 scripts/sync-upstream.py plan vX.Y.Z
python3 scripts/sync-upstream.py prepare vX.Y.Z
```

`plan` скачивает только указанный тег в `refs/tags/upstream/` и вычисляет
конфликты без переключения ветки и изменения индекса. `prepare` открывает
`update/vX.Y.Z` и оставляет незакоммиченный merge. Он берёт `CHANGELOG.md`
точно из тега и разрешает конфликты в известных файлах упаковки только если
весь upstream-дифф файла — ожидаемая замена строки версии или тега.
Неизвестные изменения остаются конфликтами; `po` обрабатывается отдельно.

Просмотри входящие изменения от merge base до `MERGE_HEAD` и свои разрешения
конфликтов. До просмотра **не запускай скрипты из обновления, Cargo, IDE-задачи
сборки и CI**: `build.rs` и процедурные макросы исполняются уже во время сборки.

```bash
git diff "$(git merge-base HEAD MERGE_HEAD)" MERGE_HEAD
git diff --cached --stat
git diff --cached
git diff
```

Особое внимание:

- `.github/`: триггеры, права токенов, actions, источники checkout и публикация;
- `Cargo.toml`, `Cargo.lock`, `.cargo/`, `rust-toolchain.toml`, `build.rs` и
  процедурные макросы;
- `scripts/`, `packaging/`, команды загрузки и запуска внешних программ;
- обработка паролей, ключей, подключений и сетевых запросов.

Сохрани ручные триггеры форка и его русскую локаль. Автоматическое разрешение
конфликтов через `ours`/`theirs` не заменяет просмотр изменений.
`CHANGELOG.md` оставляй точной копией файла из принятого тега upstream: не
добавляй записи форка и не меняй в нём брендинг.

После просмотра `po/update-pot.sh` и разрешения конфликтов в исходниках
запусти этап gettext (нужны Python 3.11+, GNU gettext и, для AppStream, itstool):

```bash
python3 scripts/sync-upstream.py catalogs
```

`catalogs` пересоздаёт POT из итоговых исходников. В конфликтующих каталогах
он сливает переводы по `msgctxt`/`msgid`, сохраняя односторонние правки.
Если один перевод независимо изменили с обеих сторон, помощник показывает
точные сообщения и не перезаписывает каталоги. Разреши и явно индексируй
указанный каталог, затем повтори команду. Если подтверждённый перевод upstream
нужно принять для одной и той же строки в нескольких языках, используй
`catalogs --prefer-upstream-msgid 'точный msgid'`. Это не заменяет другие
переводы и не затрагивает русский каталог.

Переведи только новые и `fuzzy`-сообщения. После перевода проверь полноту:

```bash
msgcmp po/ru.po po/rustconn.pot
scripts/check-po-complete.sh
```

Затем выполни проверки и проверь интерфейс. Закоммить просмотренный результат,
при необходимости запусти CI вручную для этой ветки, и только после проверки
объедини её со своим `main`. Для первого выпуска уже подготовленной локализации
повторно объединять тот же upstream-тег не требуется.

## Проверки вручную

`ci.yml` проверяет форматирование, clippy, тесты, границы крейтов, локализацию,
зависимости, MSRV и feature-комбинации. Он также проверяет `.desktop` и AppStream,
собирает Nix-пакет и тестирует `-sys` крейты на macOS. Он не создаёт релиз
и не собирает Homebrew-пакет.

После просмотра кода CI можно запустить для своей ветки:

```bash
gh workflow run ci.yml --repo zbndev/RustConn-ru --ref main
```

`codeql.yml` также запускается только вручную. Учти, что Rust-анализатор может
исполнять build scripts и proc macros; это не безопасный способ впервые
посмотреть непроверенный код.

`flatpak.yml` — отдельная ручная пробная сборка выбранного коммита форка, без
создания релиза. `check-cli-versions.yml` — ручная проверка версий внешних CLI;
при найденных обновлениях существующий workflow может создать или обновить issue
и требует включённых Issues в настройках репозитория.

## Подготовка и запуск выпуска

В примере — первый выпуск форка для исходной версии `0.24.11`. Убедись, что `main`
содержит все просмотренные изменения и русский перевод; команды ниже выполняет
сопровождающий, не агент:

```bash
git switch main
git tag -a v0.24.11-ru.1 -m "RustConnRu v0.24.11-ru.1"
git push origin main
git push origin refs/tags/v0.24.11-ru.1
gh workflow run release.yml --repo zbndev/RustConn-ru --ref v0.24.11-ru.1
```

Workflow необходимо запускать **от тега**, не от `main`. Запуск от ветки, чужой
формат тега, несовпадение версии или коммита и отсутствие русского каталога
останавливают выпуск. Все checkout закреплены за SHA события; перенос или
удаление тега во время сборки проверяется ещё раз перед созданием черновика.

Сборки выполняются с read-only токенами и без сохраняемых Git credentials.
Только заключительный job получает права создания релиза и аттестаций; Rust и
упаковочные инструменты в нём не запускаются. Для продукта используется
`cargo --locked`, а перед сборкой проверяются полнота и корректность русского
каталога.

### Артефакты

Для `v0.24.11-ru.1` выпускаются:

| Формат | Файл | Сборочная среда |
|--------|------|----------------|
| DEB | `rustconn_0.24.11_amd64.deb` | Ubuntu 24.04, x86_64 |
| RPM | `rustconn-0.24.11-1.x86_64.rpm` | Fedora 44, x86_64 |
| AppImage | `RustConnRu-0.24.11-x86_64.AppImage` | Ubuntu 24.04, x86_64 |
| Flatpak | `RustConnRu-0.24.11.flatpak` | GNOME 51 SDK, x86_64 |

Сборки DEB, RPM и AppImage используют `cargo auditable`, который встраивает
список зависимостей Cargo в бинарные файлы. RPM собирается на Rust 1.95 (MSRV);
версии libadwaita, GTK и VTE для выбора feature-флагов проверяются в контейнере.

`SHA256SUMS` содержит хеши ровно этих четырёх файлов. Подписанная build-provenance
аттестация относится к коммиту тега форка. Она подтверждает происхождение сборки,
**не безопасность кода**. Нативные пакеты сохраняют имя `rustconn`, имена
исполняемых файлов и прежние пути конфигурации; параллельная установка нативных
пакетов не обещается. App-id форка — `io.github.zbndev.RustConnRu`, поэтому
Flatpak хранит данные отдельно в `~/.var/app/io.github.zbndev.RustConnRu/`.
Данные прежнего Flatpak автоматически не переносятся.
AUR-пакет `rustconn-ru` сопровождается отдельно и этим workflow не публикуется.

Flatpak-манифест перед сборкой получает URL собственного репозитория и точный
SHA выбранного коммита. Исходники RustConn не скачиваются из оригинального
репозитория и не выбираются по его перемещаемой ветке или тегу. Остальные
зависимости остаются описанными в просмотренном манифесте и `Cargo.lock`.
Эта же операция используется в отдельном `flatpak.yml`.

### Черновик и публикация

Черновик создаётся только после успешной сборки всех четырёх форматов. Его
описание и инструкции форка на русском: проверка файлов, установка DEB, RPM,
AppImage и Flatpak, а также отдельно сопровождаемый пакет AUR `rustconn-ru`.
Из оригинального релиза добавляется только раздел `What's Changed`, без
инструкций установки upstream. Если текст недоступен или формат изменился,
черновик всё равно создаётся; чейнджлог нужно добавить вручную.

Перед публичной публикацией:

1. Скачай пакеты из черновика и проверь `sha256sum -c SHA256SUMS`.
2. Проверь установку и запуск, русский интерфейс и нужные тебе протоколы.
3. Просмотри описание релиза и добавь чейнджлог оригинала, если его нет.
4. Сам нажми **Publish release** в GitHub.

Повторный запуск не перезаписывает существующий релиз или его файлы. Если
черновик уже создан, проверь его состояние вручную. Для изменённого исходного
кода создай следующий тег `ru.N`, а не переноси старый.

#### Восстановление черновика без пересборки

**Re-run failed jobs** подходит для временного сбоя. Если ошибка в самом
workflow, повторный запуск использует прежний SHA и не применяет исправленный
YAML.

Если все сборки прошли, а черновик не создан, сопровождающий может восстановить
его вручную:

1. Проверь в GitHub Actions, что конкретный запуск сделан от нужного тега и
   его SHA совпадает с коммитом, на который указывает удалённый тег. Скачай
   через `gh run download RUN_ID` только `debian-package`, `rpm-package`,
   `appimage` и `flatpak` из этого запуска. Если хотя бы одного артефакта нет,
   не подменяй его файлом из другого запуска.
2. Собери в отдельном каталоге ровно четыре файла из таблицы для нужной версии.
   Заново создай `SHA256SUMS`, передав `sha256sum` эти четыре имени явно, и
   проверь его через `sha256sum -c SHA256SUMS`. Сгенерируй описание форка
   командой `scripts/manual-release.py notes` из того же коммита, передав
   описание оригинального релиза через `--upstream-notes`. Из сгенерированных
   notes удали четыре команды `gh attestation verify` и добавь явное сообщение,
   что эти файлы загружены вручную без build-provenance аттестации.
3. Ещё раз сверь SHA удалённого тега и убедись, что для него нет ни релиза, ни
   черновика. Создай черновик через `gh release create --verify-tag --draft`,
   передав существующий тег, только четыре пакета и `SHA256SUMS`, а описание
   — через `--notes-file`. Не переноси тег и не меняй существующий релиз.

Ручная загрузка не восстанавливает аттестацию происхождения сборки. Если шаг
аттестации не прошёл, явно укажи это в описании вместо команд её проверки:
`SHA256SUMS` проверяет целостность файлов, а не их происхождение.

Snap, OBS, Homebrew и публикация на Flathub исключены из workflows; их
публикующие workflows и старые вспомогательные скрипты удалены. Остальные
upstream packaging-файлы оставлены как справочный материал для сопровождения
форка, но не являются активными каналами распространения RustConn-ru.

## Границы защиты

Ручной просмотр не доказывает отсутствие вредоносных изменений. Сборка всё ещё
загружает зависимости, системные пакеты, контейнеры и внешние инструменты;
`--locked` фиксирует выбор Cargo-зависимостей, но не делает сборку герметичной.
В частности, унаследованный linuxdeploy загружается из его `continuous` release;
проверка ELF-формата не является проверкой подлинности. Проверяй изменения всей
сборочной цепочки и не добавляй лишние secrets в jobs сборки.

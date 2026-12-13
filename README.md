# Prism · Lineage II Interlude

[Русский](#русский) · [English](#english)

## Русский

**Prism (Lineage II Interlude)** — одиночная сборка Lineage II Interlude с живым автономным миром, который развивается вместе с вами. Создайте собственный мир, настройте рейты, расписание и количество ИИ-персонажей, и играйте в удобном темпе — без доната, вайпов и привязки к онлайну.

### Главные особенности
- **Живой мир с сотнями ИИ-персонажей:** персонажи сами качаются по локациям 1–80, проходят профы, собирают пати, вступают в кланы, торгуют в лавках и окне обмена, ходят на Рейд-Боссов, Олимпиаду, осады замков и ивенты.
- **Встроенный локальный ИИ — Prism AI (опционально):** локальный движок с адаптивной нагрузкой на ПК (режимы *Экономия / Авто / Максимум*). Ведёт живое общение в ПМ, пати, клане и белом чате, помнит отношения с игроком (друг / нейтрал / враг), торгуется в лавках, подсказывает по спотам, билдам, квестам и РБ, а также принимает тактические решения в бою, на осадах, в PvP и рейдах.
- **Поиск рейда и управление отрядом:** собирайте группы и рейды на нужного РБ с выбором размера и режима приёма (авто / ручной), управляйте ИИ-сопартийцами через команды в пати-чате и меню управления.
- **Всё в одном лаунчере:** светлая и тёмная тема, управление мирами и сохранениями, `Alt+B` со статусом РБ, рейтингами и сервисами, встроенная установка и обновление **Prism AI**.

### Установка на Windows
1. Открой [Releases](https://github.com/bentner163-source/PrismLineage2/releases) и скачай установщик `Prism-Interlude-Setup.exe` (~590 МБ).
2. Запусти `Prism-Interlude-Setup.exe`, выбери папку установки и дождись распаковки.
3. Открой `LivingWorld.exe` в папке `LivingWorld` внутри установленного каталога. Создай или выбери мир.
4. При первом запуске укажи `system/L2.exe` из своей копии клиента Lineage II Interlude (клиент устанавливается отдельно).
5. Настрой рейты и численность ИИ («Население ИИ…») при остановленном мире и нажми «Запустить». Перед закрытием лаунчера выйди из игры и нажми «Остановить».

### Установка и обновление локального ИИ (Prism AI, опционально)
Базовая игра работает и без локального ИИ (со встроенным классическим ИИ). Чтобы включить **Prism AI** (требуется ~5.4 ГБ на диске и видеокарта с 6–8+ ГБ VRAM либо 16+ ГБ ОЗУ):
- **Способ 1 — Автоматически через лаунчер (рекомендуется):** нажми **«Локальный ИИ (Prism AI)…» → «Скачать Prism AI с GitHub»**. Лаунчер сам скачает части движка и ядра (< 2 ГБ каждая) с поддержкой докачки, проверит SHA-256, склеит ядро и установит игровой адаптер. При выходе обновлений адаптера лаунчер докачает **только сам адаптер (~30–60 МБ)** без повторной загрузки ядра.
- **Способ 2 — Ручная оффлайн-установка из папки:** скачай со страницы релиза `prism-ai-manifest.json`, `prism-ai-engine.zip`, `prism-ai-interlude.lora.gguf` и части `prism-ai-core.part01`, `prism-ai-core.part02`, `prism-ai-core.part03`, положи их в любую папку (или в папку `llm-test` внутри игры), затем в лаунчере выбери **«Локальный ИИ (Prism AI)…» → «Собрать из локальных файлов»** — лаунчер проверит целостность и сам склеит комплект.

### Обновление игры с прошлых версий
- **Автоматически:** нажми **«Проверить обновления»** в лаунчере — скачаются только изменившиеся компоненты, миры сохранятся.
- **Вручную:** скачай `Prism-Interlude-Update-X.Y.zip` со страницы релиза и распакуй с заменой в корень папки с игрой (сохранения миров не затрагиваются).

---

## English

**Prism (Lineage II Interlude)** is a single-player Lineage II Interlude world populated by autonomous AI players. Create your own persistent world, configure progression rates and AI population, and play at your own pace.

### Key Features
- **Autonomous Living World:** AI characters level from 1 to 80, complete class transfers, form parties and clans, trade via stalls and direct trade, challenge Raid Bosses, compete in Olympiad, and fight in castle sieges.
- **Optional Local Prism AI Engine:** runs locally with adaptive PC load control (*Economy / Auto / Maximum*). Powers natural in-character chat, relationship memory, stall bargaining, L2 gameplay advice, and tactical decisions in combat, raids, PvP, and sieges.
- **Raid Finder & Squad Control:** assemble custom-sized raid parties with auto/manual approval and command AI teammates via party chat or the management panel.
- **All-in-One Launcher:** light & dark themes, world/save management, rich `Alt+B` hub, and built-in **Prism AI** downloader and updater.

### Installation on Windows
1. Open [Releases](https://github.com/bentner163-source/PrismLineage2/releases) and download `Prism-Interlude-Setup.exe`.
2. Run `Prism-Interlude-Setup.exe`, choose an installation folder, and wait for extraction.
3. Open `LivingWorld.exe` inside the installed `LivingWorld` folder, create or select a world, and point to `system/L2.exe` from your own Lineage II Interlude client (required separately).
4. Configure rates and AI population while the world is stopped, then launch. Exit the game and click **Stop** before closing the launcher.

### Optional Local Prism AI Setup & Updates
- **Automatic (recommended):** click **Local AI (Prism AI)… → Download Prism AI from GitHub** in the launcher. It downloads `< 2 GiB` chunks with resume & SHA-256 verification and assembles the engine automatically. Future adapter updates download only the lightweight adapter (~30–60 MB).
- **Manual offline assembly:** download `prism-ai-manifest.json`, `prism-ai-engine.zip`, `prism-ai-interlude.lora.gguf`, and `prism-ai-core.part01..03` from Releases into any folder, then click **Local AI (Prism AI)… → Assemble from local files** in the launcher.

### Updating from Previous Versions
- **Automatic:** click **Check for updates** in the launcher — only changed components are downloaded and your worlds remain intact.
- **Manual:** extract `Prism-Interlude-Update-X.Y.zip` into your game folder, overwriting existing files (saves are untouched).

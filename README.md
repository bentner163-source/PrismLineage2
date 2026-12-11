# Prism – Interlude

[Русский](#русский) · [English](#english)

## Русский

**Prism – Interlude** — одиночная (и кооперативная по локальной сети) сборка **Lineage II Interlude**, в которой мир живёт сам, даже когда вы играете один. Разработка **DevWS-Bentner163**.

Вы создаёте собственный мир на своём ПК, настраиваете рейты, возраст мира, количество ИИ-персонажей и правила сервера. Рядом с вами охотятся, собирают пати, торгуют, крафтят, вступают в кланы, ходят на осады, Олимпиаду и рейды компьютерные персонажи со своими характерами, привычками и памятью. Весь прогресс сохраняется между запусками.

> Игровой клиент в комплект не входит: требуется ваша собственная копия **Lineage II Interlude**.

**Официальные ссылки:**
- Сайт: https://worldsim.pro
- Telegram: https://t.me/prismproject1
- Пикабу: https://pikabu.ru/@DevWS

### Быстрый старт

1. Скачайте `Prism-Interlude-Setup.exe` из [последнего выпуска](https://github.com/bentner163-source/PrismLineage2/releases/latest) и установите сборку (при предупреждении Windows SmartScreen нажмите «Подробнее» → «Выполнить в любом случае»).
2. Запустите **Prism**, создайте новый мир и задайте его параметры (рейты, возраст мира, количество ИИ и сервисы).
3. Укажите файл `system\L2.exe` из вашей копии клиента Interlude. Лаунчер сам пропишет локальный адрес в `system\l2.ini` и сохранит резервную копию `l2.ini.prism-original`.
4. Нажмите **«ИГРАТЬ»**. После выхода из игры нажмите **«ОСТАНОВИТЬ»** в лаунчере, чтобы мир корректно сохранился.

> ИИ-персонажами управляет программа, а не живые люди — их поведение иногда может быть непредсказуемым. Проект активно развивается.

### Возможности лаунчера

- **Управление мирами:** создание, запуск, остановка, копирование, удаление миров, выбор **пользовательской папки хранения миров**, ускорение симуляции («прожить» несколько игровых дней) и раздельные счётчики **реального времени онлайна** и **времени симуляции**.
- **Настройка живого мира:** гибкое число ИИ онлайн (включая `0` — игра без ИИ), включение/отключение групп, торговли, кланов, PvP, чата, обучения ИИ и типа сервера (Классика, Крафт, PvP-Крафт, PvP).
- **Режим ГМ и честная игра:** переключатель **«Режим ГМ»** позволяет добровольно отключать админ-права на уровне сервера и возвращать их в любой момент.
- **Сервисы и баланс:** NPC-баффер (готовые наборы и баффы саммонов), GM Shop с профилями по грейдам, Менеджер профессий, выбор правил саб-классов (классические или без ограничений), Mana Potion, мобы-чемпионы, настройки заточки, веса, баффов, осад и эпических боссов.
- **Карта ИИ и кооператив:** живая карта мира с позициями ИИ-персонажей, окно «Информация о мире», настройка кооператива по локальной сети и встроенная проверка обновлений (RU / EN).

### Что есть в мире

- **Живые ИИ-персонажи:** развиваются с 1 до 80 уровня, проходят квесты на профессии, учатся на собственном опыте, экономят ману в бою, меняют экипировку, затачивают вещи и отдыхают при усталости.
- **Группы и управление ИИ:** роли танков, хилеров, саппортов (включая песни и танцы) и ДД; приоритетное воскрешение и позиционирование лекарей. Управлять ИИ можно через текстовые команды в чате, через **Alt+B** или через отдельную панель по **Shift + ЛКМ** (карточка персонажа, команды по категориям, управление всей группой и памятка команд).
- **Общение и социальная память:** ИИ отвечают в чате, поздравляют с уровнем, благодарят за помощь, предупреждают об опасности, зовут в пати и клан, запоминают друзей и врагов.
- **Экономика и торговля:** личные лавки в городах с конкурентным ценообразованием, крафт, прямой обмен с игроком, городские боты-торговцы сосками и крафтеры, оффлайн-торговля (`.offline`) и торговый брокер в Alt+B.
- **Кланы, осады, Олимпиада и ивенты:** кланы, академии, альянсы, клан-холлы, клановые войны, осады замков (классические и по расписанию), Олимпиада и герои, рейды и эпические боссы, Dimensional Rift, проклятое оружие (Zariche / Akamanah) и командные ивенты (TvT).

### Частые вопросы

- **Нужен ли интернет или другие игроки?** Нет, мир работает полностью локально на вашем ПК.
- **Сохраняются ли мир и персонажи?** Да, всё сохраняется между запусками; можно держать несколько разных миров.
- **Меняет ли Prism клиент игры?** Только адрес сервера в `system\l2.ini` (исходный файл сохраняется рядом как `l2.ini.prism-original`).

### В планах

Поддержка хроник **High Five** в основном лаунчере, дальнейшая полировка осад, клан-холлов, Олимпиады, рейдов и живого поведения ИИ.

---

## English

**Prism – Interlude** is a single-player (and LAN co-op) **Lineage II Interlude** sandbox where the world stays alive even when you play solo. Developed by **DevWS-Bentner163**.

Create your own local world, tune rates, world age, AI population, and server rules. Around you, computer-controlled characters hunt, form parties, craft, trade, join clans, fight in sieges, Olympiad, and raids — each with their own personality, habits, and memory. Everything persists between sessions.

> The game client is not included: you need your own copy of **Lineage II Interlude**.

**Official Links:**
- Website: https://worldsim.pro
- Telegram: https://t.me/prismproject1
- Pikabu: https://pikabu.ru/@DevWS

### Quick Start

1. Download `Prism-Interlude-Setup.exe` from the [latest release](https://github.com/bentner163-source/PrismLineage2/releases/latest) and run it (if Windows SmartScreen prompts, click **More info** → **Run anyway**).
2. Launch **Prism**, create a world, and pick your settings (rates, world age, AI count, and services).
3. Point the launcher to `system\L2.exe` in your Interlude client folder. Prism updates `system\l2.ini` automatically and keeps a backup (`l2.ini.prism-original`).
4. Click **PLAY**. After exiting the game, click **STOP** in the launcher so the world saves cleanly.

> AI characters are controlled by software, not real players, so their behavior can occasionally be unpredictable. Prism is actively developed.

### Launcher Features

- **World management:** create, start, stop, copy, and delete worlds, choose a **custom world storage directory**, fast-forward simulation days, and view separate **real online uptime** and **simulation time** counters.
- **Living world controls:** adjustable AI population (`0` for solo without AI), toggles for parties, trading, clans, PvP, chat, AI learning, and server archetypes (Classic, Craft, PvP-Craft, PvP).
- **GM Mode toggle:** voluntarily disable Game Master privileges on the server side for fair play and re-enable them whenever you want.
- **Services & balance:** NPC Buffer (presets + summon buffs), grade-profiled GM Shop, Class Master, classic or unrestricted sub-class rules, configurable Mana Potion, Champion monsters, enchant/weight/buff settings, sieges, and epic bosses.
- **AI Map & co-op:** live world map showing AI positions, World Info window, LAN co-op support, and built-in update checker (RU / EN).

### Inside the World

- **Living AI characters:** progress from level 1 to 80, run class-change quests, learn from experience, conserve MP in combat, upgrade and enchant gear, and rest when tired.
- **Parties & AI control:** Tank, Healer, Support (including songs/dances), and DD roles with safe resurrection priority and healer positioning. Command AI via chat, **Alt+B**, or the dedicated **Shift + Left Click** control panel (character card, categorized actions, party commands, and command guide).
- **Chat & social memory:** AI replies in chat, congratulates level-ups, thanks players for heals/buffs, warns about danger, invites to parties/clans, and remembers friends and rivals.
- **Economy & trading:** competitor-aware personal stalls, crafting, direct player trade, city shot/craft service bots, offline trade (`.offline`), and the Alt+B trade broker.
- **Clans, sieges, Olympiad & events:** clans, academies, alliances, clan halls, clan wars, castle sieges, Olympiad & Heroes, raids and epic bosses, Dimensional Rift, cursed weapons (Zariche / Akamanah), and team events (TvT).

### FAQ

- **Do I need internet or other players?** No, everything runs locally on your PC.
- **Does progress persist?** Yes, both worlds and characters are saved between sessions, and you can keep multiple worlds.
- **Does Prism modify my client?** Only the server address in `system\l2.ini` (original backed up as `l2.ini.prism-original`).

### Planned

**High Five** chronicle support in the main launcher, plus ongoing improvements to sieges, clan halls, Olympiad, raids, and AI behavior.

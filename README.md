# L2Prism · Lineage II (Interlude & High Five)

[Русский](#русский) · [English](#english)

---

## Русский

**L2Prism** — одиночная и кооперативная (до 5 друзей) сборка **Lineage II Interlude** и **Lineage II High Five** в одном лаунчере с полноценным автономным живым миром. Создайте собственный сервер за минуту, выберите хронику, рейты (от хардкорной классики x1 до PvP x1200) и численность населения — и играйте в удобном темпе, без доната, вайпов и привязки к расписанию чужого сервера.

### Почему L2Prism — это живой мир, а не пустой локальный сервер
- **Две легендарные хроники в одном лаунчере:**
  - **Interlude (уровни 1–80):** классическая прогрессия, катакомбы и некрополи, Семь Печатей, саб-классы, дворянство, эпик-боссы и Олимпиада.
  - **High Five (уровни 1–85):** раса Kamael и 3-и профессии, элементальные атрибуты S/S80/S84, система Vitality, континент Hellbound, инстансы (Камалока, Пайлака, Закен, Фрея), Territory Wars, расширенная экипировка и умения.
- **Сотни и тысячи автономных ИИ-персонажей:** персонажи не стоят столбами в городе — они развиваются с 1-го уровня, выбирают локации охоты под свой класс и уровень, покупают заряды и зелья, обновляют оружие и броню, учат навыки, проходят 1/2/3-ю профессии, саб-класс и дворянство, собирают сбалансированные пати с танками и хилерами, ходят на Рейд-Боссов, Эпиков, в инстансы и на Олимпиаду.
- **Живая экономика, рынок и крафт:** торговые площади Гирана, Адена, Диона, Годдарда и Руны заполнены лавками продажи и скупки с живыми конкурентными ценами, городскими крафтерами D–S84 и торговцами зарядами. Можно торговаться с ИИ в ПМ, обмениваться напрямую и искать нужный лот через Рынок (Брокера) в `Alt+B`.
- **Кланы, альянсы, осады и PvP:** ИИ свободно создают кланы с гербами и враждующие альянсы, сражаются за замки, собираются на осады и Territory Wars, реагируют на проклятое оружие (Зарич и Акамана), охотятся на ПК-нарушителей и участвуют в аренах (TvT, CTF, Deathmatch, турниры 3v3). В лаунчере настраивается **Агрессивность ИИ (0–100%)** и отключаемый **Режим полной агрессии**.
- **Симуляция возраста мира, ускорение и экспорт `.zip`:** хотите начать на свежем сервере — ставьте возраст мира 0 дней; хотите сразу попасть на зрелый сервер с рынком, кланами, занятыми замками и рейтингами Топ PvP/PK — задайте возраст мира (от 3 до 365 дней) или воспользуйтесь кнопкой «Ускорить мир» (с автоматическим бэкапом). Миры можно экспортировать и импортировать в `.zip`.
- **Конструктор кастомных скиллов `.skill` и NPC-бафф группы:** создавайте собственные активные, AOE, лечебные, дебафф-, пассивные и бафф-навыки (до 8 боевых статов и резистов) прямо в игре через пошаговый мастер — названия и описания автоматически подтягиваются в клиент. NPC-баффер поддерживает бафф всей группы по классам и визиты ИИ.
- **Опциональный локальный ИИ — Prism AI:** локальный движок с адаптивной нагрузкой на ПК (*Экономия / Авто / Максимум*) и отдельными игровыми адаптерами под Interlude и High Five. ИИ ведут живое общение в ПМ, пати, клане и белом чате, понимают просьбы обычными словами, помнят отношения с игроком, торгуются, подсказывают по спотам, квестам и билдам и принимают тактические решения в бою и рейдах.
- **Кооператив до 5 игроков:** включите кооператив в настройках мира (LAN / Radmin VPN / Tailscale / внешний IP), при желании задайте код комнаты и играйте в одном живом мире вместе с друзьями.
- **Полный контроль над миром:** единый лаунчер со светлой и тёмной темой, живой картой ИИ с полным набором админ-действий для обеих хроник, сводкой «Инфо о мире», гибкой настройкой рейтов, заточки, баффера, GM Shop, чемпионов, ивентов и осад. Внутри игры — удобная панель `Alt+B` (поиск рейда, КП и друзья, брокер, кланы, хроника) и расширенная ГМ-панель **`//admin → Prism GM`**.

### Установка на Windows
1. Открой [Releases](https://github.com/bentner163-source/PrismLineage2/releases) и скачай установщик `L2Prism-Setup-2.6.exe`.
2. Запусти установщик, выбери папку установки и дождись распаковки.
3. Открой `LivingWorld.exe` в папке `LivingWorld`, выбери хронику (**Interlude** или **High Five**) в верхней панели и создай мир.
4. При первом запуске укажи `system/L2.exe` из своей копии клиента Lineage II Interlude и/или Lineage II High Five (клиенты игры подключаются отдельно).
5. Настрой рейты, сервисы и численность ИИ при остановленном мире и нажми **«ИГРАТЬ»**. Перед закрытием лаунчера выйди из игры и нажми **«Остановить мир»**.

### Установка и обновление локального ИИ (Prism AI, опционально)
Базовая игра работает и без локального ИИ (со встроенным классическим ИИ). Чтобы включить **Prism AI** (требуется ~5.5 ГБ на диске и видеокарта с 6–8+ ГБ VRAM либо 16+ ГБ ОЗУ):
- **Автоматически через лаунчер (рекомендуется):** нажми **«Локальный ИИ (Prism AI)…» → «Скачать Prism AI с GitHub»**. Лаунчер скачает части ядра (< 2 ГБ каждая) с докачкой, проверит контрольные суммы, соберёт ядро и установит игровые адаптеры. При обновлении адаптеров ядро не перекачивается.
- **Вручную из локальной папки:** скачай со страницы релиза `prism-ai-manifest.json`, `prism-ai-engine.zip`, адаптеры `prism-ai-interlude.lora.gguf` / `prism-ai-hf.lora.gguf` и части `prism-ai-core.part01..03`, сложи в одну папку и выбери в лаунчере **«Установить из папки / склеить части…»**.

### Обновление игры с прошлых версий
- **Автоматически (рекомендуется):** нажми **«Установка / обновление…» → «Проверить и обновить»** в лаунчере — скачаются только изменившиеся компоненты, все ваши миры и сохранения останутся на месте.
- **Вручную:** скачай `L2Prism-Update-2.6.zip` со страницы релиза и распакуй с заменой в папку с игрой (сохранения не затрагиваются).

---

## English

**L2Prism** is a single-player and co-op (up to 5 friends) **Lineage II Interlude** and **Lineage II High Five** suite in one unified launcher, powered by an autonomous living world. Create your own persistent server in a minute, choose your chronicle, rates (from classic x1 to PvP x1200), and AI population — and play at your own pace with no donations, wipes, or schedules.

### Why L2Prism Is a True Living World
- **Two Iconic Chronicles in One Launcher:**
  - **Interlude (Levels 1–80):** classic progression, Catacombs & Necropolises, Seven Signs, Subclasses, Noblesse, Epic Bosses, and Grand Olympiad.
  - **High Five (Levels 1–85):** Kamael race & 3rd class transfers, S/S80/S84 elemental attributes, Vitality system, Hellbound continent, Instances (Kamaloka, Pailaka, Zaken, Freya), Territory Wars, and expanded gear & skills.
- **Hundreds to Over a Thousand Autonomous AI Players:** AI characters level from 1 to 80/85, choose level-appropriate hunting grounds, buy shots and potions, upgrade weapons and armor, learn skills, complete 1st/2nd/3rd class transfers, subclasses and Noblesse, form balanced parties with tanks and healers, challenge Raid & Epic Bosses, enter instances, and compete in Olympiad.
- **Dynamic Economy, Market & Crafting:** town squares in Giran, Aden, Dion, Goddard, and Rune come alive with buy & sell stalls, competitive pricing, city master crafters (D–S84), and shot traders. Bargain with AI in whispers, trade directly, or search listings via the `Alt+B` Market Broker.
- **Clans, Alliances, Sieges & PvP:** AI players freely create clans with crests and rival alliances, contest all 9 castles, muster for Castle Sieges and Territory Wars, react to Cursed Weapons (Zariche & Akamanah), hunt PK outlaws, and fight in arena events (TvT, CTF, Deathmatch, 3v3 tournaments). Customize **AI Aggression (0–100%)** and optional **Total Aggression Mode** right in the launcher.
- **World Age Simulation, Fast-Forward & `.zip` Export:** start on a brand-new server (0 days) or jump straight into a mature world (3 to 365 simulated days) with an active economy, clans, owned castles, and Top PvP/PK rankings — or fast-forward time anytime with automatic backup. Export and import worlds via `.zip`.
- **In-Game `.skill` Custom Skill Constructor & Party NPC Buffer:** build custom attack, AOE, heal, debuff, passive, and buff skills (with up to 8 simultaneous combat stats and resists) via a 5-step in-game wizard — client skill names and descriptions patch automatically. The NPC Buffer supports class-aware party buffing and AI visits.
- **Optional Local Prism AI Engine:** runs locally with adaptive PC load control (*Economy / Auto / Maximum*) and dedicated chronicle adapters for Interlude and High Five. Powers natural in-character chat, plain-language requests, relationship memory, stall bargaining, L2 gameplay advice, and tactical decisions in combat and raids.
- **Co-op for Up to 5 Players:** enable co-op in World Settings (LAN / Radmin VPN / Tailscale / public IP), optionally set a room code, and explore your living world together with friends.
- **Complete World Control:** one launcher with light & dark themes, live AI Map with full admin actions for both chronicles, World Info rankings, and full customization for rates, enchanting, NPC Buffer, GM Shop, Champions, Events, and Sieges. In-game: rich `Alt+B` hub (Raid Finder, CP/Friends, Broker, Clans, World Chronicle) and the full **`//admin → Prism GM`** panel.

### Installation on Windows
1. Open [Releases](https://github.com/bentner163-source/PrismLineage2/releases) and download `L2Prism-Setup-2.6.exe`.
2. Run the installer, choose an installation folder, and wait for extraction.
3. Open `LivingWorld.exe` inside the `LivingWorld` folder, pick **Interlude** or **High Five** in the top bar, and create a world.
4. On first launch, select `system/L2.exe` from your own Lineage II Interlude and/or High Five client (game clients are required separately).
5. Adjust rates, services, and AI population while the world is stopped, then click **PLAY**. Exit the game and click **Stop world** before closing the launcher.

### Optional Local Prism AI Setup & Updates
- **Automatic (recommended):** click **Local AI (Prism AI)… → Download Prism AI from GitHub**. Downloads `< 2 GiB` chunks with resume & SHA-256 verification and installs both chronicle adapters. Future adapter updates download only the lightweight adapter (~28–60 MB).
- **Manual offline assembly:** download `prism-ai-manifest.json`, `prism-ai-engine.zip`, `prism-ai-interlude.lora.gguf` / `prism-ai-hf.lora.gguf`, and `prism-ai-core.part01..03` into one folder, then click **Install from folder / assemble parts…** in the launcher.

### Updating from Previous Versions
- **Automatic (recommended):** click **Install / update… → Check and update** in the launcher — only changed components are downloaded and your worlds stay intact.
- **Manual:** extract `L2Prism-Update-2.6.zip` into your game folder, overwriting existing files (saves remain untouched).

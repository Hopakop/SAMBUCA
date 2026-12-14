# 🍸 SAMBUCA

**🌐 Язык / Language:** [🇷🇺 Русский](#-русский) · [🇬🇧 English](#-english)

---

<a name="-русский"></a>
## 🇷🇺 Русский

# 🍸 SAMBUCA v1.0.0 — Твой новый центр управления ПК-играми

Добро пожаловать в **SAMBUCA** — мощный, стильный и невероятно удобный менеджер параметров для современных игр на ПК. 

**Важно знать:** этот проект с нуля разработан **одним человеком** (энтузиастом, а не огромной студией). Мы создали его для того, чтобы раз и навсегда покончить с эпохой ручного редактирования бесконечных `.json` и `.ini` файлов. Хватит гадать, какая настройка даст стабильные 60 FPS, а какая превратит картинку в «мыло» или вызовет вылет. SAMBUCA берет всю рутину на себя, оставляя вам только удовольствие от игры.

### 💡 В чем главная проблема, которую решает SAMBUCA?
Современные игры, особенно запускаемые через различные слои совместимости, требуют тонкой настройки. Игроки сталкиваются с тремя главными проблемами:
1. **«Мыльная» картинка.** Агрессивные режимы апскейла (DLSS/FSR) убивают чёткость текстур и интерфейса.
2. **Фризы и статтеры.** Неправильно выставленные лимиты FPS, отсутствие кэша пайплайнов или устаревшие драйверы заставляют игру «заикаться».
3. **Сложность настройки.** Чтобы выставить идеальный баланс, нужно перечитать десятки гайдов и вручную перебрать сотни комбинаций параметров.

**SAMBUCA решает всё это в один клик.**

### 🚀 Главные фишки и возможности

#### 1. Умные пресеты GPU (Забудь о подборе настроек)
Программа автоматически сканирует вашу систему и определяет видеокарту (RTX 3050, 3060, RX 6600, Arc A750 и другие). Вам остается только выбрать один из четырёх готовых профилей:
*   🎯 **Баланс (Рекомендуется)** — золотая середина. Четкая картинка с помощью DLSS Quality, комфортный FPS за счет генерации кадров (Frame Generation 2x). Идеально для сюжетных игр.
*   ⚡ **Профиль 70–90 FPS** — специально выверенный пресет для тех, кому нужна максимальная плавность. Использует DLSS Balanced + FG 4x, сохраняя текстуры на среднем уровне (чтобы не было «каши» на экране).
*   🚀 **Макс FPS (Соревновательный)** — выжимает каждый кадр. Агрессивный апскейл, минимальные текстуры и тени. Для тех, у кого каждая миллисекунда на счету.
*   🎨 **Качество (Скриншот-мод)** — DLSS Ultra Quality (или DLAA) без генерации кадров. Максимальная чёткость, минимальный FPS. Для фоторежимов и наслаждения графикой.

#### 2. Профессиональный экран настроек (7 вкладок)
Для тех, кто любит контролировать всё до мелочей:
*   **Видео:** разрешение (от HD до Ultrawide 3440×1440), режимы окна, V-Sync, лимиты FPS, качество текстур, теней и отражений.
*   **Апскейл и FG:** выбор между DLSS, FSR и XeSS. Тонкая настройка резкости (Sharpening). Умная блокировка: программа не даст вам случайно включить Frame Gen 4x, если выбран FSR (так как это физически невозможно).
*   **Ввод:** настройка чувствительности, Raw Input, вибрации геймпада.
*   **Система:** управление приоритетом процесса, логирование, настройки сети.
*   **Кэш пайплайнов:** отслеживание компиляции шейдеров в реальном времени.
*   **Мониторинг:** выбор метрик (GPU, CPU, VRAM, 1% Low) для будущего оверлея.
*   **Интерфейс:** темы и выбор языка.

#### 3. Полный контроль над кэшем пайплайнов
Вы когда-нибудь ждали 20 минут, глядя на черный экран, пока игра компилирует шейдеры? SAMBUCA теперь контролирует этот процесс. Программа находит папку с кэшем, показывает прогресс-бар (сколько пайплайнов собрано из 90 000+) и позволяет очистить кэш в один клик, если вы обновили драйверы или саму игру.

#### 4. Автономность и безопасность движка
SAMBUCA умеет сама находить папку с движком (VODKA) на вашем компьютере. Если движка нет — она предложит скачать актуальную версию с официального GitHub-репозитория в фоновом режиме с прогресс-баром. Встроенная система проверки версий предупредит вас, если движок обновился и требует пересборки шейдеров.

#### 5. Перенос сохранений (Переезд без потерь)
Переходите на SAMBUCA с другого лаунчера? Укажите путь к папке старого оптимизатора — и SAMBUCA автоматически, бережно скопирует все ваши сохранения, прогресс и достижения. Ваши оригинальные файлы при этом останутся в целости и сохранности.

#### 6. Эстетика и дизайн
Мы не делали скучную программу с серыми кнопками. SAMBUCA имеет глубокий тёмный интерфейс, стильную типографику и анимированный фон с горящей синим пламенем самбукой. Надпись *«By Korner»* внизу экрана напоминает, что проект сделан с душой.

### 🛡️ Важное заявление (Дисклеймер)
**SAMBUCA — это исключительно менеджер настроек и оптимизатор.**
*   Программа **НЕ СОДЕРЖИТ** файлов игр, не распространяет их и не обходит системы защиты (DRM). 
*   Для использования приложения вам **необходима легальная копия** игры, купленная у правообладателя.
*   Все настройки применяются к вашей локальной копии конфигурационного файла `profile.json`.
*   Автор (Korner) не несёт ответственности за возможные баги, вылеты или блокировки, связанные с использованием сторонних слоев совместимости.

### 🖥️ Системные требования
*   **ОС:** Windows 10 / Windows 11 (64-bit)
*   **Железо:** Любая видеокарта от GTX 1650 и выше (NVIDIA, AMD, Intel).
*   **Важно:** Установленный `.NET Runtime` **НЕ ТРЕБУЕТСЯ**. Приложение собирается как Self-Contained (всё внутри одного `.exe` файла).

### 🗺️ Планы на будущее
Мы не собираемся останавливаться на достигнутом:
*   **v1.1.0:** Добавление игрового оверлея (F9) для мониторинга температуры и FPS прямо в игре.
*   **v1.2.0:** Внутриигровое меню настроек (F10) — меняйте параметры, не сворачивая игру.
*   **v2.0.0:** Глобальный редизайн, поддержка Linux (через Proton/Wine) и система плагинов.

### ❤️ Благодарности
Огромное спасибо сообществу за тесты, фидбек и помощь в поиске багов. 
**Особая гордость:** весь этот проект — от кода и интерфейса до анимации пламени — был полностью спроектирован и написан **одним разработчиком (Korner)** без привлечения команд, бюджетов или сторонних студий. Это чистый энтузиазм и любовь к порядку в настройках. Вместе мы делаем запуск игр на ПК лучше.

**Скачивай. Настраивай. Играй.**
*Сделано с любовью к порядку в настройках. By Korner, 2026.* 🍸

---

<a name="-english"></a>
## 🇬🇧 English

# 🍸 SAMBUCA v1.0.0 — Your New PC Game Control Center

Welcome to **SAMBUCA** — a powerful, stylish, and incredibly convenient parameter manager for modern PC games.

**Important to know:** this project was built from scratch by **a single person** (an enthusiast, not a huge studio). We created it to put an end to the era of manually editing endless `.json` and `.ini` files. Stop guessing which setting will give you stable 60 FPS and which one will turn the picture into a blurry mess or cause a crash. SAMBUCA takes all the routine off your shoulders, leaving you with nothing but the joy of gaming.

### 💡 What is the main problem SAMBUCA solves?
Modern games, especially those launched through various compatibility layers, require fine-tuning. Players face three main problems:
1. **Blurry image.** Aggressive upscaling modes (DLSS/FSR) kill the sharpness of textures and UI.
2. **Stutters and freezes.** Incorrectly set FPS limits, missing pipeline caches, or outdated drivers make the game stutter.
3. **Complexity of setup.** To set the perfect balance, you have to read dozens of guides and manually go through hundreds of parameter combinations.

**SAMBUCA solves all of this in one click.**

### 🚀 Key Features & Capabilities

#### 1. Smart GPU Presets (Forget about tweaking)
The program automatically scans your system and detects your graphics card (RTX 3050, 3060, RX 6600, Arc A750, etc.). You just have to choose one of the four ready-made profiles:
*   🎯 **Balanced (Recommended)** — the golden mean. Sharp image thanks to DLSS Quality, comfortable FPS thanks to Frame Generation (2x). Perfect for story-driven games.
*   ⚡ **70–90 FPS Profile** — a specially calibrated preset for those who need maximum smoothness. Uses DLSS Balanced + FG 4x, keeping textures at a medium level (to avoid a mushy screen).
*   🚀 **Max FPS (Competitive)** — squeezes out every single frame. Aggressive upscaling, minimal textures and shadows. For those who count every millisecond.
*   🎨 **Quality (Screenshot Mode)** — DLSS Ultra Quality (or DLAA) without frame generation. Maximum sharpness, minimum FPS. For photo modes and visual enjoyment.

#### 2. Professional Settings Screen (7 Tabs)
For those who like to control everything down to the smallest detail:
*   **Video:** resolution (from HD to Ultrawide 3440×1440), window modes, V-Sync, FPS limits, texture, shadow, and reflection quality.
*   **Upscaling & FG:** choice between DLSS, FSR, and XeSS. Fine-tuning of sharpness. Smart lockout: the program won't let you accidentally enable Frame Gen 4x if FSR is selected (since it's physically impossible).
*   **Input:** sensitivity adjustment, Raw Input, gamepad vibration.
*   **System:** process priority management, logging, network settings.
*   **Pipeline Cache:** real-time tracking of shader compilation.
*   **Monitoring:** selection of metrics (GPU, CPU, VRAM, 1% Low) for the future overlay.
*   **Interface:** themes and language selection.

#### 3. Full Control over the Pipeline Cache
Have you ever waited 20 minutes staring at a black screen while the game compiles shaders? SAMBUCA now controls this process. The program finds the cache folder, shows a progress bar (how many pipelines out of 90,000+ are built), and allows you to clear the cache in one click if you updated your drivers or the game itself.

#### 4. Engine Autonomy and Security
SAMBUCA can automatically find the engine folder (VODKA) on your computer. If the engine is missing, it will offer to download the latest version from the official GitHub repository in the background with a progress bar. The built-in version check system will warn you if the engine has been updated and requires shader recompilation.

#### 5. Save Import (Lossless Migration)
Migrating to SAMBUCA from another launcher? Point to the folder of your old optimizer — and SAMBUCA will automatically and carefully copy all your saves, progress, and achievements. Your original files will remain safe and sound.

#### 6. Aesthetics and Design
We didn't make a boring program with gray buttons. SAMBUCA features a deep dark interface, stylish typography, and an animated background with a blue-flamed sambuca. The *"By Korner"* signature at the bottom of the screen reminds you that the project is made with soul.

### 🛡️ Important Disclaimer
**SAMBUCA is exclusively a settings manager and optimizer.**
*   The program **DOES NOT CONTAIN** game files, does not distribute them, and does not bypass DRM systems.
*   To use the application, you **need a legal copy** of the game purchased from the copyright holder.
*   All settings are applied to your local copy of the `profile.json` configuration file.
*   The author (Korner) is not responsible for any bugs, crashes, or bans associated with the use of third-party compatibility layers.

### 🖥️ System Requirements
*   **OS:** Windows 10 / Windows 11 (64-bit)
*   **Hardware:** Any graphics card from GTX 1650 and above (NVIDIA, AMD, Intel).
*   **Important:** An installed `.NET Runtime` is **NOT REQUIRED**. The application is built as Self-Contained (everything inside a single `.exe` file).

### 🗺️ Roadmap
We are not going to rest on our laurels:
*   **v1.1.0:** Addition of an in-game overlay (F9) for monitoring temperature and FPS right in the game.
*   **v1.2.0:** In-game settings menu (F10) — change parameters without minimizing the game.
*   **v2.0.0:** Global redesign, Linux support (via Proton/Wine), and a plugin system.

### ❤️ Credits
Huge thanks to the community for testing, feedback, and help in finding bugs. 
**Special note:** this entire project — from the code and UI to the flame animations — was fully designed and developed by **a single developer (Korner)**, with no teams, budgets, or external studios involved. Just pure enthusiasm and a love for tidy settings. Together we are making PC gaming better.

**Download. Configure. Play.**
*Made with love for tidy settings. By Korner, 2026.* 🍸 

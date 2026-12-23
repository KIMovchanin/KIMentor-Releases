# KIMentor — Releases

[English](#english) · [Русский](#русский)

---

## English

**KIMentor** is a native Android app for teachers and tutors to organize schools, private tutoring, classes/groups (with subject tags and average age), student rosters (including bulk JSON import), and AI-generated structured lesson plans & tiered exercises.

> [!NOTE]
> This repository hosts **official APK releases only**. The source code is kept in a private repository.

### Download
[**Download Latest KIMentor APK**](https://github.com/KIMovchanin/KIMentor-Releases/releases/latest)

### Key Features
- **Dark Neomorphism + Glassmorphism UI** — sleek obsidian surfaces with vivid emerald green and solar orange accents.
- **Languages** — **English** (default) and **Russian** switchable in Settings; resetting prompts automatically restores the standard prompt in the active language.
- **Offline-First** — schools, groups, students, Markdown notes, editing, duplication, and `.md`/`.zip` exports work 100% offline. Internet is only required for AI API calls and update checks.
- **Schools, Private Tutoring & Subjects Inside Classes** — create multiple subjects inside each class/group (e.g., Physics & Informatics inside Grade 7, or Roblox Studio & Python inside Group 49), while students remain attached to the class/group. Existing v1.0.x classes and topics migrate seamlessly.
- **3-Level Topic Creation** — pick School/Place -> Class/Group -> Subject when creating or generating lessons (auto-filled when launched from inside a subject, with inline `+ Add subject` support). Prior lesson context is scoped per subject.
- **Student Management & JSON Import** — import 20+ students via JSON paste or file picker with live preview and deduplication. **Student names stay strictly local and are never sent to AI providers.**
- **Structured Markdown Lesson Cards** — renders sections into distinct cards (`Goal & 40-Min Lesson Plan`, `Connection to Prior Topics`, `Core Theory`, `Examples & Key Takeaways`, `Practice Tasks` with color-coded difficulty badges, and collapsible `Answers`).
- **4 AI Providers (Bring Your Own Key)** — **OpenAI**, **Google Gemini**, **Anthropic Claude**, and **Mistral AI** with Android Keystore AES-256-GCM encrypted key storage, live model fetching, and reasoning-effort control. By default, only **language models** are shown, sorted **newest first by release date** (toggle *Show all models* to view every model), with a compact **Input/Output price ($/1M tokens) & Speed** card shown directly below the reasoning selector.
- **Bulk Topic Management** — duplicate, move, batch-edit, delete, or export multiple lessons to `.md` / `.zip`.
- **Silent Update Checks** — quietly checks this repository on startup when online and opens the official GitHub APK download link in your browser (without requesting the intrusive `REQUEST_INSTALL_PACKAGES` permission).
- **Full Data Backup & Restore** — export all schools, groups, students, lesson notes, prompts, and model settings to a single `.json` file from Settings and restore anytime (`Replace all` or `Merge`). API keys stay strictly local and are excluded from backups; Android **Clear Data** wipes all local app data completely.

### Installation (Android 8.0+)
1. Download `KIMentor-v*.apk` from [**Releases**](https://github.com/KIMovchanin/KIMentor-Releases/releases/latest).
2. Open the APK on your device and allow installing from unknown sources if prompted.
3. Future releases install **seamlessly over the existing app** keeping all local data intact (signed with the same permanent release key).

> [!TIP]
> **Google Play Protect notice:** Starting with `v1.0.2`, KIMentor removed the `REQUEST_INSTALL_PACKAGES` permission and only requests `INTERNET` and `ACCESS_NETWORK_STATE`. Because direct GitHub APK releases are signed with an independent developer key (not yet distributed through Google Play or RuStore), Play Protect may still display *"Play Protect hasn't seen an app from this developer before"* on first install. If you downloaded the APK from this official repository, tap **More details -> Install anyway**.

---

## Русский

**KIMentor** — нативное Android-приложение для преподавателей и репетиторов: удобное ведение школ, частных учеников, классов/групп (с указанием предмета и среднего возраста) и методических конспектов с генерацией уроков и разноуровневых заданий через ИИ.

> [!NOTE]
> В этом репозитории публикуются **только готовые сборки APK** и описания релизов. Исходный код проекта закрыт.

### Скачать
[**Скачать последнюю версию KIMentor APK**](https://github.com/KIMovchanin/KIMentor-Releases/releases/latest)

### Основные возможности
- **Стиль Dark Neomorphism + Glassmorphism** — тёмный интерфейс с контрастными изумрудно-зелёными и оранжевыми акцентами.
- **Выбор языка** — **English** (по умолчанию) и **Русский** переключаются прямо в Настройках; при сбросе промптов автоматически подставляются стандартные шаблоны на выбранном языке.
- **Полная работа без интернета (Offline-First)** — все школы, классы, ученики, конспекты, редактирование, дублирование и экспорт в `.md` / `.zip` работают полностью офлайн. Интернет нужен только для запросов к ИИ и проверки обновлений.
- **Школы, частное обучение и предметы внутри классов** — создавайте несколько предметов внутри каждого класса или группы (например, «Физика» и «Информатика» в 7-м классе, или «Roblox Studio» и «Python» в Группе 49), а ученики остаются привязанными к классу/группе. Данные из прошлых версий переносятся автоматически.
- **Трёхуровневый выбор при создании темы** — выбирайте школу/место -> класс/группу -> предмет (автоматически подставляются при создании изнутри предмета, плюс быстрое создание предмета прямо из формы). Контекст прошлых тем подтягивается отдельно для каждого предмета.
- **Управление учениками и JSON-импорт** — быстрое добавление 20+ учеников вставкой текста или выбором `.json`-файла. **ФИО учеников хранятся только на устройстве и никогда не передаются в ИИ.**
- **Структурированные конспекты в Markdown** — автоматическая разбивка по карточкам-блокам (`Цель и план на 40 мин`, `Связь с прошлыми темами`, `Теория`, `Примеры`, `Практические задания` с цветными бейджами сложности: *2 простых, 1 среднее, 1 сложное*, и сворачиваемый блок `Ответы`).
- **4 ИИ-сервиса на выбор (свой API-ключ)** — **OpenAI**, **Google Gemini**, **Anthropic Claude**, **Mistral AI** с зашифрованным хранением ключей (**Android Keystore AES-256-GCM**), подгрузкой списка моделей и выбором степени размышления. По умолчанию показываются **только языковые модели**, отсортированные **по дате выхода (новые сверху)** (переключатель *Показать все модели* выводит весь список), а под выбором глубины размышления отображается **стоимость за 1M входных/выходных токенов и оценка скорости**.
- **Массовые операции над темами** — дублирование, перенос, пакетная правка, удаление и экспорт в `.md` / `.zip`.
- **Тихая проверка обновлений** — при запуске с интернетом приложение проверяет новые релизы в этом репозитории и открывает официальную ссылку на скачивание APK в браузере (без разрешения `REQUEST_INSTALL_PACKAGES`).
- **Полное резервное копирование** — выгрузка и загрузка всех школ, классов, учеников, конспектов, промптов и настроек моделей одним `.json`-файлом прямо в Настройках (`Заменить всё` или `Объединить`). API-ключи не выгружаются ради безопасности; системная кнопка Android **Очистить данные (Clear Data)** полностью стирает всю локальную базу.

### Установка на Android (8.0+)
1. Скачайте файл `KIMentor-v*.apk` со страницы [**Releases**](https://github.com/KIMovchanin/KIMentor-Releases/releases/latest).
2. Откройте файл на телефоне и при необходимости разрешите установку из неизвестных источников.
3. Обновления устанавливаются **поверх текущей версии без потери данных** (все релизы подписаны единым постоянным ключом).

> [!TIP]
> **Примечание о Google Play Protect:** начиная с `v1.0.2`, из приложения полностью удалено разрешение `REQUEST_INSTALL_PACKAGES` — остались только `INTERNET` и `ACCESS_NETWORK_STATE`. Однако поскольку APK распространяется напрямую через GitHub и подписан личным ключом разработчика (пока без публикации в Google Play или RuStore), Play Protect при первой установке всё ещё может показывать предупреждение о незнакомом разработчике. Если файл скачан из этого официального репозитория, нажмите **Подробнее -> Всё равно установить**.

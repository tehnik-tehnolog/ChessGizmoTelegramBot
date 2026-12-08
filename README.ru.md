<p align="center">
  <a href="README.md">English</a> | 
  <a href="README.ru.md">Русский</a>
</p>

Телеграм-бот, который анализирует партии пользователя с Chess.com, определяет стиль игры (сравнивая с великими шахматистами) и генерирует подробные визуальные отчеты (тепловые карты, деревья дебютов и диаграммы).

Бот построен на **aiogram 3.x** с использованием **FSM (Finite State Machine)** для управления логикой диалогов.


## 🚀 Возможности

* **Мультиплатформенность:** Поддержка Chess.com и Lichess.
* **Определение стиля:** Сравнение стиля игры с 15+ гроссмейстерами (Таль, Карлсен, Фишер и др.).
* **Глубокая аналитика:**
    * 🌳 **Opening Tree** (Дерево дебютов): Радиальная диаграмма (**Sunburst chart**), отображающая ваш репертуар.
    * 🔥 **Heatmap** (Тепловая карта): Визуализирует плотность перемещения фигур. Позволяет определить доминирующие зоны контроля и поля-фавориты (например, перекос на королевский фланг или давление в центре).
    * ☁️ **Marked Raincloud** (Распределение активности): Сравнительный график, где ваши показатели активности (ладьи-ферзи, кони, слоны) сопоставляются с игроками вашего рейтинга. Линия «You» наглядно показывает, играете ли вы активнее или пассивнее среднего уровня.
    * 🎻 **Versus Violin** (Скрипичные диаграммы) показывающие плотность вероятности игровых коэффициентов. Позволяют увидеть *баланс атаки и защиты*, *развитие слона vs коня*.
    * 🏆 **Achievements Report** (Отчет о достижениях): Сводная инфографика с предсказанным ML-моделью рейтингом (для побед, ничьих и поражений) и системой ачивок для демонстрирования стиль игры.
* **Гибкая логика:**
    * Проверка наличия игрока в базе данных (кэширование).
    * Выбор количества партий для анализа (Blitz/Rapid).
    * Двуязычный интерфейс (RU/EN).

---

## 📂 Структура проекта и Логика работы (FSM)

Бот использует машину состояний для навигации по шагам анкеты.

```mermaid
graph TD
    Start((/start)) --> Lang{Выбор языка}
    Lang --> Platform{Выбор платформы}
    Platform --> Nick[Ввод никнейма]
    
    Nick --> DB_Check[(Supabase Postgres)]
    DB_Check --> CheckDB{Есть в БД?}
    
    CheckDB -- Да --> DB_Menu[Загрузить / Сгенерировать заново]
    
    DB_Menu -- Загрузить с --> B2{{Backblaze B2}}
    
    DB_Menu -- Заново --> GameType
    CheckDB -- Нет --> GameType{Тип игры}
    
    GameType --> NumGames[Кол-во партий]
    NumGames --> Calc[[Расчет данных]]
    
    Calc -- Сохранить на --> B2{{Backblaze B2}}
    B2 --> ShowReport[📊 Вывод отчета]
    
    ShowReport --> End((Конец))

    subgraph External Storage
    DB_Check
    B2
    end
```

```plaintext
├── main.py                     # Точка входа, FSM и хендлеры
├── keyboards.py                # Инлайн-клавиатуры и тексты
├── telegram_bot_data_generator # Генерация графиков, взаимодейсвие с chessgizmo
├── .env                        # Токены и секреты
└── pyproject.toml              # Зависимости
```

## 📸 Скриншоты работы
Ниже представлен процесс первого взаимодействия с ботом: выбор платформы, ввод никнейма и получение итоговой шахматной карточки со стилем и графиками.

<img width="400" height="1243" alt="Ru_gen - 1" src="https://github.com/user-attachments/assets/639c866a-1b6e-4e5d-9649-9a3236015509" />
<img width="400" height="1036" alt="Ru_gen - 2" src="https://github.com/user-attachments/assets/465cc85f-db2b-4668-90e3-fdf5bfe0cc2b" />

Благодаря интеграции с Supabase, бот запоминает ваши данные. Если отчет уже генерировался ранее, бот предложит мгновенно загрузить его из Backblaze B2 или обновить данные заново.

<img width="463" height="206" alt="Ru_load" src="https://github.com/user-attachments/assets/c82f41f6-cccb-46cf-9c8f-a8a576f61f65" />

## 📦 Технологический стек

* **Python 3.9+**
* **Aiogram 3** — асинхронный фреймворк для Telegram API.
* **Внутренние модули:**
    * [`chessgizmo`](https://github.com/tehnik-tehnolog/ChessGizmoProject) — работа с БД Supabase, B2 Basket и API шахматных платформ. Вычисления и отрисовка картинок
    * `telegram_bot_data_generator` — удобная работа с библиотекой `chessgizmo`, получение датасетов для генерации изображений.

## 🛠️ Установка и запуск

### 1. Клонирование репозитория
```bash
git clone https://github.com/tehnik-tehnolog/ChessGizmoTelegramBot.git
cd ChessGizmoTelegramBot
```
### 2. Установка зависимостей
```bash
# Установка через uv
uv sync

# Либо классический способ через pip
pip install .
```
### 3. Настройка переменных окружения

Создайте файл `.env` в корне проекта. Бот использует эти данные для подключения к базе **Supabase**(PostgreSQL) и облачному хранилищу **Backblaze B2**:

```env
# Telegram
TELEGRAM_BOT_TOKEN = your_telegram_token
NUM_GAMES = 100  # Лимит партий для анализа
STOCKFISH_PATH = "your_path_to_stockfish_in_linux/stockfish/stockfish-windows-x86-64-avx2"
STOCKFISH_PATH = "your_path_to_stockfish_in_windows/stockfish/stockfish-windows-x86-64-avx2.exe"

# Supabase / PostgreSQL Connection
HOST=your_supabase_host
PORT=your_supabase_port
USER=your_db_user
PASSWORD=your_db_password

# Backblaze B2 Storage
B2_ENDPOINT=https://s3.your_region.backblazeb2.com
B2_KEY_ID=your_key_id
B2_APPLICATION_KEY=your_application_key
B2_REGION=your_region

# Chess Platforms
LICHESS_TOKEN=your_lichess_api_token
```
### 4. Настройка Stockfish
Убедитесь, что Stockfish установлен в вашей системе. Укажите путь к бинарному файлу в переменных среды.

### 5. Запуск
```bash
# Если использовали uv
uv run main.py

# Если использовали обычный python
python main.py
```

## 📝 Описание состояний (States)

Список состояний, определенных в классе `Form`:

| Состояние | Описание |
| :--- | :--- |
| **language** | Выбор языка интерфейса |
| **room** | Выбор платформы (Chess.com/Lichess) |
| **nickname** | Ожидание ввода никнейма |
| **database_exists** | Выбор действия, если данные уже есть в кэше |
| **game_type** | Выбор режима (Blitz/Rapid) |
| **num_games** | Выбор количества партий |
| **wait** | Ожидание завершения расчетов |
| **style_report** | Вывод текстового описания стиля |

## 📄 Лицензия

👤 Автор

tehnik-tehnolog  📧 pavelkos91011@gmail.com

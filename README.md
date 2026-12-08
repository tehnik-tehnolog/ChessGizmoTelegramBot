<p align="center">
  <a href="README.md">English</a> | 
  <a href="README.ru.md">Русский</a>
</p>

A Telegram bot that analyzes a user's Chess.com games, determines their playing style (by comparing them to great chess players), and generates detailed visual reports (heat maps, opening trees, and diagrams).

The bot is built on **aiogram 3.x** using **FSM (Finite State Machine)** to manage the dialog logic.

## 🚀 Features

* **Multi-platform:** Supports Chess.com and Lichess. * **Style Definition:** Comparison of your playing style with 15+ grandmasters (Tal, Carlsen, Fischer, etc.).
* **Deep Analytics:**
  * 🌳 **Opening Tree**: A sunburst chart displaying your repertoire.
  * 🔥 **Heatmap**: Visualizes the density of your piece movements. Allows you to identify dominant zones of control and favorite squares (e.g., kingside bias or central pressure).
  * ☁️ **Marked Raincloud**: A comparative graph that compares your activity metrics (rooks, queens, knights, bishops) with players of your rating. The "You" line clearly shows whether you play more actively or passively than average.
  * 🎻 **Versus Violin** (Violin diagrams) showing the probability density of game odds. Allows you to see *attack and defense balance*, *bishop vs. knight development*.
  * 🏆 **Achievements Report**: A summary infographic with a predicted ML-model rating (for wins, draws, and losses) and an achievement system to demonstrate your playing style.
* **Flexible logic:**
  * Check for player presence in the database (caching).
  * Select the number of games to analyze (Blitz/Rapid).
  * Bilingual interface (RU/EN).

---

## 📂 Project Structure and Operation Logic (FSM)

The bot uses a state machine to navigate through the questionnaire steps.

```mermaid
graph TD
    Start((/start)) --> Lang{Language selection}
    Lang --> Platform{Platform selection}
    Platform --> Nick[Enter nickname]
    
    Nick --> DB_Check[(Supabase Postgres)]
    DB_Check --> CheckDB{Exists in DB?}
    
    CheckDB -- Yes --> DB_Menu[Load / Regenerate]
    
    DB_Menu -- Load from --> B2{{Backblaze B2}}
    
    DB_Menu -- Regenerate --> GameType
    CheckDB -- No --> GameType{Game type}
    
    GameType --> NumGames[Number of games]
    NumGames --> Calc[[Data calculation]]
    
    Calc -- Save to --> B2{{Backblaze B2}}
    B2 --> ShowReport[📊 Show report]
    
    ShowReport --> End((End))

    subgraph External Storage
    DB_Check
    B2
    end
```

```plaintext
├── main.py # Entry point, FSM, and handlers
├── keyboards.py # Inline keyboards and text
├── telegram_bot_data_generator # Graph generation, interaction with chessgizmo
├── .env # Tokens and secrets
└── pyproject.toml # Dependencies
```

## 📸 Screenshots of work
Below is the process of first interaction with the bot: choosing a platform, entering a nickname, and receiving the final chess card with style and graphs.

<img width="400" height="1256" alt="En_gen - 1" src="https://github.com/user-attachments/assets/4cd59a13-4000-4b1a-9aa2-8a89ef64cdb3" />
<img width="400" height="1250" alt="En_gen - 2" src="https://github.com/user-attachments/assets/3227ce35-db9c-4df9-8185-f933f923d50b" />

Thanks to the Supabase integration, the bot remembers your data. If the report has already been generated, the bot will offer to instantly download it from Backblaze B2 or refresh the data again.

<img width="461" height="210" alt="En_load" src="https://github.com/user-attachments/assets/19fcc081-7421-40af-8ec5-f803b5c92f02" />

## 📦 Tech Stack

* **Python 3.9+**
* **Aiogram 3** — an asynchronous framework for the Telegram API.
* **Internal modules:**
* [`chessgizmo`](https://github.com/tehnik-tehnolog/ChessGizmoProject) — working with the Supabase database, B2 Basket, and chess platform APIs. Calculations and image rendering
* `telegram_bot_data_generator` — convenient work with the `chessgizmo` library, obtaining datasets for image generation.

## 🛠️ Installation and Launch

### 1. Cloning the repository
```bash
git clone https://github.com/tehnik-tehnolog/ChessGizmoTelegramBot.git
cd ChessGizmoTelegramBot
```
### 2. Installing dependencies
```bash
# Installing via uv
uv sync

# Or the classic pip method
pip install .
```
### 3. Setting environment variables

Create a `.env` file in the root of the project. The bot uses this data to connect to the **Supabase** (PostgreSQL) database and **Backblaze B2** cloud storage:

```env
# Telegram
TELEGRAM_BOT_TOKEN = your_telegram_token
NUM_GAMES = 100 # Game limit for analysis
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
### 4. Configuring Stockfish
Make sure Stockfish is installed on your system. Specify the path to the binary in the environment variables.

### 5. Launch
```bash
# If using uv
uv run main.py

# If using regular Python
python main.py
```

## 📝 State Descriptions

List of states defined in the `Form` class:

| State | Description |
| :--- | :--- |
| **language** | Select the interface language |
| **room** | Select the platform (Chess.com/Lichess) |
| **nickname** | Wait for a nickname |
| **database_exists** | Select the action if the data is already in the cache |
| **game_type** | Select the mode (Blitz/Rapid) |
| **num_games** | Select the number of games |
| **wait** | Wait for calculations to complete |
| **style_report** | Print a text description of the style |

## 📄 License

👤 Author

tehnik-tehnolog  📧 pavelkos91011@gmail.com

[MIT](https://choosealicense.com/licenses/mit/)
[MIT](https://choosealicense.com/licenses/mit/)


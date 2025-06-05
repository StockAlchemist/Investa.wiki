# Investa Portfolio Dashboard

## 1. Introduction

Investa Portfolio Dashboard is a comprehensive desktop application designed for individuals to track, analyze, and visualize their investment portfolios. Built with Python and PySide6, it offers a rich graphical user interface to manage transaction history, view current holdings, assess performance over time, and gain insights into portfolio allocation.

## 2. Core Purpose

The primary goal of Investa is to provide users with a powerful, local-first tool to:
*   Consolidate transaction data from various accounts.
*   Calculate and display current portfolio valuation, including gains, losses, and cash balances.
*   Analyze historical performance using metrics like Time-Weighted Return (TWR).
*   Visualize portfolio composition by various dimensions (e.g., account, asset type, sector, geography, industry).
*   Track dividend income and realized capital gains.

## 3. Key Features

*   **Transaction Management:**
    *   Loads transaction data from an SQLite database.
    *   Supports migration from CSV files to the database.
    *   Allows manual addition, editing, and deletion of transactions.
*   **Portfolio Summary:**
    *   Displays current holdings with real-time (or near real-time) market values.
    *   Calculates cost basis, unrealized/realized gains, dividends, and commissions.
    *   Shows overall portfolio metrics and per-account summaries.
    *   Supports multiple display currencies with FX conversion.
*   **Historical Performance Analysis:**
    *   Calculates daily portfolio values and net cash flows.
    *   Computes Time-Weighted Return (TWR) for user-defined periods.
    *   Plots historical portfolio value and TWR against selected benchmarks (e.g., S&P 500, NASDAQ).
    *   Supports daily, weekly, and monthly intervals for historical charts.
    *   Displays periodic returns (Annual, Monthly, Weekly) in bar charts.
*   **Data Fetching & Caching:**
    *   Fetches current stock/ETF/index quotes and historical price/FX data using `yfinance`.
    *   Retrieves fundamental data for securities (sector, industry, market cap, etc.).
    *   Implements robust caching for market data to minimize API calls and improve performance:
        *   Current quotes (stocks, FX, indices).
        *   Historical price/FX data (manifest-based, per-symbol files).
        *   Fundamental data (per-symbol files).
*   **Visualization:**
    *   **Pie Charts:**
        *   Portfolio value by account.
        *   Portfolio value by holding.
        *   Allocation by asset type (Stock, ETF, Cash, etc.).
        *   Allocation by sector.
        *   Allocation by geography.
        *   Allocation by industry.
    *   **Line Graphs:** Historical performance (value and TWR) vs. benchmarks.
    *   **Bar Charts:**
        *   Periodic returns (Annual, Monthly, Weekly).
        *   Dividend history (Annual, Quarterly, Monthly).
        *   Realized capital gains (Annual, Quarterly).
*   **Customization & Configuration:**
    *   User-configurable display currency.
    *   Filtering portfolio view by account(s).
    *   Option to show/hide closed positions.
    *   Customizable column visibility in the main holdings table.
    *   Manual overrides for symbol price, asset type, sector, geography, and industry.
    *   User-defined symbol mapping (internal symbol to Yahoo Finance ticker).
    *   User-defined list of symbols to exclude from market data fetching.
    *   Saves UI and data source configurations (`gui_config.json`, `manual_overrides.json`).
*   **Reporting & Logs:**
    *   Dividend history table.
    *   Realized capital gains history table (FIFO method for long positions).
    *   Log viewer for transactions ignored during processing.
    *   Transaction log tab showing stock/ETF and cash transactions separately.
*   **Performance:**
    *   Utilizes Numba for JIT compilation to accelerate historical calculations.
    *   Employs multiprocessing for parallel processing of daily historical metrics.

## 4. Main Components/Modules

The application is structured into several key Python modules:

*   **`main_gui.py`**: The main entry point and core of the GUI. It handles:
    *   The main application window, toolbar, menu bar, and status bar.
    *   Layout of all UI elements, including tabs for different views (Performance, Transactions Log, Asset Allocation, Dividend History, Capital Gains).
    *   User interaction, event handling, and connections between UI elements and backend logic.
    *   Orchestration of background tasks (data loading, calculations) using `QThreadPool`.
    *   Display of data in tables (holdings, logs, summaries) and charts.
    *   Dialogs for adding/editing transactions, managing settings (accounts, currencies, symbol overrides), viewing logs, etc.
    *   Loading and saving application configuration.
*   **`portfolio_logic.py`**: Contains the core business logic for:
    *   Calculating the current portfolio summary (though parts are delegated to `portfolio_analyzer.py`).
    *   Calculating historical portfolio performance, including deriving unadjusted prices from splits.
    *   Preparing inputs for historical calculations and managing historical data caching (raw data and daily results).
    *   Numba-accelerated functions for point-in-time portfolio valuation.
    *   Worker functions for parallel processing of daily metrics.
*   **`portfolio_analyzer.py`**: Houses functions specifically for analyzing the current portfolio state:
    *   Processing transactions to determine current holdings and their cost basis, realized gains, dividends, etc.
    *   Calculating cash balances per account.
    *   Building detailed summary rows for the main holdings table, including currency conversions.
    *   Calculating aggregate portfolio and account-level metrics.
    *   Extracting detailed dividend history and realized capital gains history.
    *   Calculating periodic returns (Weekly, Monthly, Annual) from cumulative gain factors.
*   **`market_data.py`**: Responsible for all interactions with external market data sources (primarily `yfinance`):
    *   Fetching current stock/ETF quotes, FX rates, and index values.
    *   Fetching historical stock/ETF prices and FX rates.
    *   Fetching fundamental data for securities (sector, industry, country, etc.).
    *   Managing caching for all fetched data to reduce API calls and improve speed.
*   **`data_loader.py`**: Handles the initial loading and cleaning of transaction data:
    *   Loading transactions from the SQLite database (primary method).
    *   Supporting loading from CSV files, often as a first-time migration step to the database.
    *   Standardizing column names and data types.
    *   Performing robust date parsing.
*   **`db_utils.py`**: Provides all SQLite database interaction functionalities:
    *   Establishing database connections.
    *   Creating and managing the database schema (transactions table, schema version).
    *   Determining the appropriate database file path using `QStandardPaths`.
    *   Adding, updating, and deleting transactions in the database.
    *   Migrating data from CSV files into the database.
    *   Loading all transactions from the database into a pandas DataFrame.
*   **`finutils.py`**: A collection of financial and general utility functions:
    *   Calculating Net Present Value (NPV) and Internal Rate of Return (IRR/MWR).
    *   Generating cash flow lists suitable for IRR/MWR calculations.
    *   Converting between currencies using current or historical FX rates (via a USD bridge).
    *   Looking up historical prices from a given dataset with forward-fill logic.
    *   Mapping internal application symbols to Yahoo Finance compatible tickers.
    *   Helper for safely summing DataFrame columns.
    *   Utility functions for formatting numbers as currency, percentages, etc.
*   **`csv_utils.py`**: Utilities for CSV file operations:
    *   Standardizing headers of external CSV files to a common format to aid in data import.
*   **`config.py`**: Stores global configuration constants for the application, such as:
    *   Cache settings (paths, durations).
    *   Logging levels.
    *   Default symbols (e.g., for cash).
    *   Yahoo Finance specific mappings and exclusions.
    *   Calculation method preferences (e.g., Numba vs. Python for historical calcs).
    *   UI default values (graph periods, chart colors, benchmark lists).
*   **`modify_csv.py`** (Utility Script):
    *   A helper script to process transaction CSV files by adding corresponding `$CASH` transactions for certain accounts and transaction types (Buy/Sell). This is likely used for pre-processing data before import if the source CSV doesn't explicitly track cash movements for all operations.

## 5. Data Flow (Simplified)

1.  **Data Source:** Transaction data resides in an SQLite database (`investa_transactions.db`).
    *   Initially, data can be migrated from a user-provided CSV file into this database.
2.  **Loading:** `data_loader.py` (via `db_utils.py`) loads transactions from the SQLite database. It cleans the data, standardizes types, and prepares it as a pandas DataFrame.
3.  **Processing & Analysis:**
    *   **Current Summary:** `portfolio_analyzer.py` takes the cleaned transactions to calculate current holdings, cash balances, and summary rows. `market_data.py` is used to fetch current prices and FX rates needed for valuation.
    *   **Historical Performance:** `portfolio_logic.py` uses the cleaned transactions and `market_data.py` (for historical prices/FX) to calculate daily portfolio values, TWR, and benchmark performance.
4.  **GUI Display:** `main_gui.py` receives the processed DataFrames and metrics.
    *   It uses `PandasModel` to display tabular data in `QTableView`.
    *   It uses `Matplotlib` (via `FigureCanvasQTAgg`) to render pie charts and line/bar graphs.
    *   User interactions (e.g., changing currency, selecting accounts, date ranges) trigger recalculations via background workers.
5.  **Configuration & Overrides:**
    *   UI settings are saved/loaded from `gui_config.json`.
    *   Manual symbol settings (prices, sector, map, exclusions) are managed via `manual_overrides.json`.

## 6. Technology Stack

*   **GUI:** PySide6 (Qt6 bindings for Python)
*   **Data Handling & Analysis:** pandas, NumPy
*   **Market Data:** yfinance
*   **Charting/Visualization:** Matplotlib
*   **Numerical Optimization:** SciPy (for IRR calculation)
*   **Performance Acceleration:** Numba (for JIT compilation of critical calculation loops)
*   **Database:** SQLite
*   **Concurrency:** QThreadPool, QRunnable (for background tasks), multiprocessing (for historical calculations)

## 7. Setup / Installation (High-Level)

The application requires Python and the libraries listed in the Technology Stack. Key dependencies include:
`PySide6`, `pandas`, `numpy`, `yfinance`, `matplotlib`, `scipy`, `numba`, `mplcursors` (optional, for graph tooltips).

These can typically be installed via pip:
`pip install PySide6 pandas numpy yfinance matplotlib scipy numba mplcursors`

## 8. Usage (High-Level)

1.  **Launch:** Run `main_gui.py`.
2.  **Database:**
    *   On first launch with an empty database, the user may be prompted to migrate data from a CSV file (e.g., `my_transactions.csv`).
    *   Users can open an existing Investa database file or create a new one via the "File" menu.
3.  **Data Refresh:** Data is loaded/recalculated when the application starts (if configured), when the "Refresh" button is clicked, or when filters (currency, accounts, show closed) are changed.
4.  **View Portfolio:**
    *   The "Performance & Summary" tab shows overall metrics, performance graphs, allocation pie charts, and a detailed holdings table.
    *   The "Transactions Log" tab displays stock/ETF and cash transactions.
    *   The "Asset Allocation" tab shows pie charts for asset type, sector, geography, and industry.
    *   The "Dividend History" tab shows aggregated dividend income over time and a detailed list of dividend transactions.
    *   The "Capital Gains" tab shows realized capital gains over time and a detailed list of gain/loss events.
5.  **Interaction:**
    *   Use toolbar buttons and menu items for common actions (refresh, add transaction, settings).
    *   Filter holdings by account, symbol, or text in the main table.
    *   Adjust display currency.
    *   Modify graph parameters (date range, interval, benchmarks) and update graphs.
    *   Right-click on table headers to customize visible columns.
    *   Right-click on holdings for context menu actions (e.g., chart history, view fundamentals).
6.  **Settings:**
    *   Configure account-specific currencies.
    *   Manage manual symbol overrides, custom symbol mappings to Yahoo Finance, and excluded symbols.
    *   Clear cached market data.

## 9. Configuration Files

*   **`gui_config.json`**: Stores user interface preferences, last used database path, display currency, selected accounts, graph settings, column visibility, etc. Located in the application's standard data/config directory.
*   **`manual_overrides.json`**: Stores user-defined manual prices, asset types, sectors, geographies, industries for symbols, custom symbol mappings, and excluded symbols. Located in the application's standard data/config directory.
*   **`config.py`**: Contains hardcoded default configuration constants for the application.

## 10. Caching Mechanism

Investa employs several caching strategies to improve performance and reduce reliance on external API calls:

*   **Current Quotes Cache (`portfolio_cache_yf.json`):** Caches current stock/ETF prices, FX rates, and index values fetched for the main portfolio summary. Cache duration is relatively short (e.g., 1-15 minutes).
*   **Historical Data Cache (directory-based, e.g., `historical_data_cache/`):**
    *   Stores raw historical price and FX data fetched from `yfinance`.
    *   Uses a `manifest.json` file to track cached date ranges and symbols for different cache keys.
    *   Individual symbol data is stored in separate JSON files within this directory.
    *   Cache duration is longer (e.g., 24 hours).
*   **Daily Results Cache (directory-based, e.g., `daily_results_cache/`):**
    *   Stores the results of daily historical calculations (portfolio value, net flow, benchmark prices).
    *   Cache files are named using a hash of input parameters (transaction file hash, date range, benchmarks, etc.) to ensure validity.
    *   Uses `.feather` format for fast read/write of DataFrames and a `.meta.json` file for validation metadata (cache key, source file modification time).
*   **Fundamentals Cache (directory-based, e.g., `fundamentals_cache/`):**
    *   Stores fundamental data (ticker info) for individual symbols in separate JSON files.
    *   Cache duration is typically long (e.g., 3 months).

Cache files are generally stored in the system's standard application cache location (e.g., `~/Library/Caches/Investa` on macOS, or similar paths on Windows/Linux, determined by `QStandardPaths`).

## 11. Error Handling & Logging

*   The application implements logging throughout its modules, configured in `main_gui.py` using the `logging` module. The default logging level is set in `config.py`.
*   Errors during calculations or data fetching are reported in the status bar and logged.
*   A "View Ignored Log" dialog allows users to inspect transactions that were skipped during processing due to data issues.
*   User-facing error messages are displayed using `QMessageBox` for critical issues.


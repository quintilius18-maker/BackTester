# BackTester

A modular Python backtesting engine for equities that supports:
- YAML-driven configuration for parameter flexibility
- Multiple position sizing strategies
- Strategy abstraction and signal generation
- Stop-loss and take-profit risk controls
- Structured logging with console and rotating file output
- PostgreSQL storage with connection pooling and schema resilience
- Comprehensive performance metrics reporting

## What this project includes

### Core enhancements
- `config.py`: centralized YAML configuration loader with dot-path access and environment variable substitution
- `BacktestingEngine/strategy.py`: abstract strategy base plus moving average, momentum, and mean reversion implementations
- `BacktestingEngine/positionSizer.py`: fixed percentage, Kelly criterion, fixed shares, and volatility-adjusted sizing
- `BacktestingEngine/backtestEngine.py`: portfolio simulation with commission, slippage, stop-loss, take-profit, and performance metrics
- `BacktestingEngine/performanceMetrics.py`: total return, Sharpe ratio, max drawdown, win rate, and profit factor
- `DataLoader/dataLoader.py`: input validation, date parsing, retries, and logging
- `DataStorage/dataStorage.py`: PostgreSQL connection pooling, schema initialization, index creation, and resilient upsert storage
- `logging_config.py`: structured logging that writes both to console and `logs/backtester.log`

## How to run

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Run the default backtest

```bash
python main.py
```

3. Run with a different config

```bash
docker compose run --rm app python main.py --config config_volatility.yaml
```

4. Use custom configuration

```bash
cp config.yaml my_config.yaml
python main.py --config my_config.yaml
```

## Configuration

The main `config.yaml` contains all of the project parameters:
- `backtest`: initial cash, commission, slippage, stop-loss, take-profit, and selected position sizing strategy
- `strategy`: algorithm selection and strategy-specific parameters like fast/slow moving averages
- `data`: ticker symbol and backtest date range
- `database`: PostgreSQL connection settings and pool sizing
- `logging`: log level, file location, and rotation settings

## Useful config variants

- `config_conservative.yaml`: fixed shares strategy for stable execution
- `config_kelly.yaml`: Kelly criterion sizing for adaptive risk-taking
- `config_volatility.yaml`: volatility-adjusted sizing for regime-aware trade sizing

## Testing

Run the project tests with:

```bash
python -m pytest -q
```

## Notes

- The engine now logs errors, warnings, and audit-relevant messages instead of using `print()`
- Performance summaries are logged and can be captured in `logs/backtester.log`
- The configuration framework allows multiple backtests without code changes
- The database module now supports pooling and handles legacy table schemas gracefully

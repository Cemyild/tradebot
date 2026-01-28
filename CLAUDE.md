# Polymarket Trading Bot - Development Guide

## Project Overview

This application is a trading bot for Polymarket, a decentralized prediction market platform. The bot will:

1. **Fetch Market Data** - Retrieve current markets, prices, order books, and historical data
2. **Execute Trading Strategies** - Implement and run configurable trading strategies
3. **Execute Trades** - Place, modify, and cancel orders on Polymarket
4. **Log Activities** - Comprehensive logging of all operations for monitoring and analysis

---

## Architecture

```
tradebot/
├── src/
│   ├── api/                 # Polymarket API client
│   │   ├── client.py        # Main API client class
│   │   ├── markets.py       # Market data endpoints
│   │   ├── orders.py        # Order management endpoints
│   │   └── auth.py          # Authentication handling
│   ├── strategies/          # Trading strategies
│   │   ├── base.py          # Base strategy interface
│   │   └── examples/        # Example strategy implementations
│   ├── trading/             # Trade execution engine
│   │   ├── executor.py      # Order executor
│   │   └── portfolio.py     # Portfolio management
│   ├── logging/             # Logging system
│   │   ├── logger.py        # Main logger
│   │   └── formatters.py    # Log formatters
│   ├── models/              # Data models
│   │   ├── market.py        # Market data models
│   │   ├── order.py         # Order models
│   │   └── position.py      # Position models
│   └── utils/               # Utility functions
│       ├── config.py        # Configuration management
│       └── helpers.py       # Helper functions
├── tests/                   # Test suite
├── logs/                    # Log files directory
├── config/                  # Configuration files
│   └── settings.yaml        # Main settings file
├── CLAUDE.md               # This file
├── requirements.txt        # Python dependencies
└── main.py                 # Application entry point
```

---

## Polymarket API Integration

### Authentication

Polymarket uses API keys for authentication. Store credentials securely:

```python
# Environment variables required:
# POLYMARKET_API_KEY - Your API key
# POLYMARKET_API_SECRET - Your API secret
# POLYMARKET_PASSPHRASE - Your passphrase (if required)
```

### Base URLs

```python
# Production endpoints (update based on official docs)
CLOB_API_URL = "https://clob.polymarket.com"  # Central Limit Order Book
GAMMA_API_URL = "https://gamma-api.polymarket.com"  # Market data
```

### Core API Operations

#### 1. Fetching Market Data

```python
# GET /markets - List all markets
# GET /markets/{market_id} - Get specific market details
# GET /markets/{market_id}/orderbook - Get order book
# GET /prices - Get current prices
```

**Required data to fetch:**
- Market list with conditions and outcomes
- Current prices (bid/ask)
- Order book depth
- Trading volume
- Market metadata (end date, resolution criteria)

#### 2. Order Management

```python
# POST /orders - Create new order
# DELETE /orders/{order_id} - Cancel order
# GET /orders - List user's orders
# GET /orders/{order_id} - Get order status
```

**Order types to support:**
- Limit orders (GTC - Good Till Cancelled)
- Market orders
- IOC (Immediate or Cancel)

#### 3. Position & Balance

```python
# GET /positions - Get current positions
# GET /balance - Get account balance
```

---

## Trading Strategy Framework

### Base Strategy Interface

All strategies must implement this interface:

```python
class BaseStrategy:
    def analyze(self, market_data: MarketData) -> Signal:
        """Analyze market data and return trading signal"""
        raise NotImplementedError

    def calculate_position_size(self, signal: Signal, portfolio: Portfolio) -> float:
        """Determine position size based on signal and risk parameters"""
        raise NotImplementedError

    def should_enter(self, market: Market) -> bool:
        """Determine if conditions are met to enter a position"""
        raise NotImplementedError

    def should_exit(self, position: Position) -> bool:
        """Determine if conditions are met to exit a position"""
        raise NotImplementedError
```

### Strategy Configuration

```yaml
strategy:
  name: "example_strategy"
  parameters:
    max_position_size: 100  # Maximum position in USDC
    min_edge: 0.05          # Minimum expected edge (5%)
    max_markets: 10         # Maximum concurrent positions
    risk_per_trade: 0.02    # Risk 2% of portfolio per trade
```

### Example Strategies to Implement

1. **Market Making** - Provide liquidity by placing bid/ask orders
2. **Momentum** - Trade based on price momentum signals
3. **Mean Reversion** - Trade against extreme price movements
4. **Arbitrage** - Exploit price discrepancies

---

## Logging Requirements

### Log Levels

- **DEBUG**: Detailed diagnostic information
- **INFO**: General operational events
- **WARNING**: Unexpected situations that don't prevent operation
- **ERROR**: Errors that prevent specific operations
- **CRITICAL**: System-wide failures

### Required Log Events

```python
# Market Data Logs
- Market data fetch (timestamp, markets_count, latency)
- Price updates (market_id, old_price, new_price)
- Order book updates

# Trading Logs
- Order placed (order_id, market_id, side, price, size)
- Order filled (order_id, fill_price, fill_size)
- Order cancelled (order_id, reason)
- Position opened/closed (position_id, pnl)

# Strategy Logs
- Signal generated (strategy, market_id, signal_type, confidence)
- Strategy decision (action, reasoning)

# System Logs
- API connection status
- Authentication events
- Error events with stack traces
```

### Log Format

```
[timestamp] [level] [component] [event_type] - message | {metadata}
```

Example:
```
[2024-01-28 10:30:45.123] [INFO] [trading] [order_placed] - Placed buy order | {"order_id": "abc123", "market_id": "xyz", "price": 0.55, "size": 100}
```

### Log Storage

- **Console**: Real-time monitoring (INFO and above)
- **File**: All logs rotated daily (logs/tradebot_YYYY-MM-DD.log)
- **Structured JSON**: For analysis (logs/json/events_YYYY-MM-DD.jsonl)

---

## Configuration

### Environment Variables

```bash
# API Credentials
POLYMARKET_API_KEY=your_api_key
POLYMARKET_API_SECRET=your_api_secret
POLYMARKET_WALLET_ADDRESS=your_wallet_address
POLYMARKET_PRIVATE_KEY=your_private_key  # For signing transactions

# Environment
ENVIRONMENT=production  # or 'development', 'testing'
LOG_LEVEL=INFO

# Risk Parameters
MAX_PORTFOLIO_RISK=0.1  # Maximum 10% portfolio at risk
```

### Settings File (config/settings.yaml)

```yaml
api:
  base_url: "https://clob.polymarket.com"
  timeout: 30
  retry_attempts: 3
  rate_limit: 10  # requests per second

trading:
  enabled: true
  paper_trading: false  # Set true for simulation
  default_slippage: 0.01

risk:
  max_position_pct: 0.1
  max_drawdown: 0.2
  stop_loss_pct: 0.05

logging:
  level: INFO
  file_path: logs/
  json_output: true
```

---

## Development Guidelines

### Code Style

- Use Python 3.10+
- Follow PEP 8 style guidelines
- Use type hints throughout
- Document all public methods with docstrings

### Error Handling

- Wrap all API calls in try/except blocks
- Implement exponential backoff for retries
- Log all errors with context
- Never swallow exceptions silently

### Testing

- Unit tests for all strategies
- Integration tests for API client
- Paper trading mode for strategy testing
- Minimum 80% code coverage

### Security

- Never commit credentials to git
- Use environment variables for secrets
- Validate all external input
- Implement rate limiting

---

## API Documentation Reference

> **Note**: Update this section with specific endpoint details from the official Polymarket API documentation when available.

### Pending Documentation Needed

- [ ] Complete endpoint specifications
- [ ] Request/response schemas
- [ ] Authentication flow details
- [ ] WebSocket specifications (if available)
- [ ] Rate limiting rules
- [ ] Error code definitions

---

## Getting Started

1. Clone the repository
2. Create virtual environment: `python -m venv venv`
3. Install dependencies: `pip install -r requirements.txt`
4. Copy `.env.example` to `.env` and fill in credentials
5. Run in paper trading mode first: `python main.py --paper`
6. Review logs and adjust strategy parameters
7. Enable live trading when ready

---

## Next Steps

Once you upload the Polymarket API documentation, I will:

1. Update the API integration section with exact endpoints
2. Define precise request/response models
3. Implement the API client with proper authentication
4. Build out the trading engine
5. Create example strategies

Please provide:
- Official Polymarket API documentation
- Any specific strategy requirements
- Risk parameters and constraints
- Preferred trading pairs/markets

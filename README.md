# Autonomous Traders

An experimental and entertaining AI agent competition project where four AI traders with distinct personas autonomously compete against each other in a simulated trading environment. Built purely for exploration, learning, and enjoyment, this project demonstrates multi-agent collaboration and autonomous decision-making through a friendly competitive trading simulation.

## Overview

Autonomous Traders is a personal learning project that creates a virtual trading floor where 4 independent AI trader agents compete with each other using different investment personas and strategies. A specialized researcher agent provides market intelligence to support trading decisions. The system measures performance to determine which agent personas perform best in this simulated environment—think of it as a friendly competition between AI traders for entertainment and educational purposes.

**Important:** This is a fun experimental project built for learning and personal enjoyment. It is NOT intended for real-world trading, portfolio management, or any financial decision-making. The agents are not sophisticated enough for actual trading, and the results should be viewed as an entertaining simulation only. Do NOT use this for actual trading or investment decisions.

## Project Motivation

This project was created as a personal learning exercise and for fun. The goal was to:
- Explore multi-agent AI systems and agent-to-agent collaboration
- Experiment with autonomous decision-making systems
- Learn about Model Context Protocol (MCP) servers and tool integration
- Have fun with a competitive simulation concept
- Demonstrate creative applications of LLMs beyond traditional use cases

**This is not a serious trading tool.** It's an entertaining exploration of what autonomous agents can do in a controlled, simulated environment.

- **Multi-Agent Trading Floor**: 4 distinct trader agents with customizable personas and investment strategies
- **Dedicated Researcher Agent**: Specialized financial research capability that can be invoked by traders
- **Live Market Data Integration**: Real-time stock prices and market analysis
- **Autonomous Decision Making**: Agents independently research, analyze, and execute trades without human intervention
- **Portfolio Management**: Track holdings, cash balance, and trade history per agent
- **Performance Benchmarking**: Compare agent profitability and strategy effectiveness
- **Financial News Integration**: Web search capabilities for informed market analysis
- **Persistent Memory**: Agents retain knowledge of research, trades, and market analysis across sessions
- **Trade Notifications**: Real-time alerts for executed trades and portfolio changes

## Architecture

### Agent Components

**Trader Agents**
- 4 independent agents with customizable personas (e.g., aggressive day trader, conservative investor, momentum trader, value investor)
- Autonomous decision-making based on market data, financial news, and portfolio state
- Access to trading tools, market data, and memory systems

**Researcher Agent**
- Specialized agent for financial research and opportunity identification
- Invokable as a tool by trading agents for detailed stock and market analysis
- Performs comprehensive research using multiple data sources

### MCP Servers (6 Total)

1. **Accounts Server** - Portfolio management, balance tracking, trade execution, and account state
2. **Push Notifications Server** - Real-time alerts for trading events and portfolio changes
3. **Market Data Server** - Live stock prices and financial data (Polygon.io integration)
4. **Fetch Server** - Web scraping and content retrieval for financial documents
5. **Brave Search Server** - Web search for financial news and market information
6. **Memory Server** - Persistent storage for agent learning and historical analysis

## Getting Started

### Prerequisites

- Python 3.10+
- OpenAI API key (for GPT-4o-mini model)
- Polygon.io API key (for market data access)
- Brave Search API key (for financial news)
- Node.js runtime
- `uv` package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/autonomous-traders.git
cd autonomous-traders
```

2. Configure environment variables in `.env`:
```env
OPENAI_API_KEY=your_key
POLYGON_API_KEY=your_key
POLYGON_PLAN=paid  # or realtime for real-time data
BRAVE_API_KEY=your_key
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Basic Usage

Run a single trader:
```python
from traders import Trader

trader = Trader("Ed")
await trader.run()
```

Run the complete simulation with all 4 traders:
```python
from traders import Trader
import asyncio

async def run_simulation():
    traders = [
        Trader("Ed"),      # Aggressive day trader
        Trader("Sarah"),   # Conservative investor
        Trader("Mike"),    # Momentum trader
        Trader("Alex")     # Value investor
    ]
    
    results = await asyncio.gather(*[trader.run() for trader in traders])
    return results
```

Check trader performance:
```python
from accounts_client import read_accounts_resource

account = await read_accounts_resource("Ed")
print(account)
```

## Project Structure

- **traders.py** - Main Trader agent implementation and orchestration
- **mcp_params.py** - MCP server configuration and parameter management
- **templates.py** - System prompts and instruction templates for agents
- **accounts_client.py** - Utilities for reading account and strategy resources
- **accounts_server.py** - Local MCP server for account management
- **push_server.py** - Local MCP server for push notifications
- **market_server.py** - Local market data server (or external Polygon.io integration)

## Configuration

Each trader can be customized with unique:
- Investment personas and risk profiles
- Trading strategies (daytrader, value investor, momentum trader, etc.)
- Initial capital and portfolio constraints
- Tool access and capabilities

Modify agent instructions in `templates.py` to adjust trading behavior and decision-making criteria.

## Monitoring & Tracing

All agent actions are logged through OpenAI's trace system. View detailed execution traces at:
```
https://platform.openai.com/traces
```

This includes all tool calls, decisions, trades executed, and reasoning paths.

## Performance Metrics

The system tracks:
- Total return per agent (dollars and percentage)
- Win rate (profitable vs losing trades)
- Average trade size and frequency
- Portfolio volatility
- Strategy adherence

Compare results across agents to identify most effective personas and strategies.

## How It Works

1. Each trader agent receives instructions with their strategy and current portfolio state
2. Agents autonomously invoke the researcher tool for market analysis
3. Traders access market data to evaluate opportunities
4. Buy/sell decisions are executed through the accounts MCP server
5. Trade results update portfolio state for next decision cycle
6. Memory stores are updated with research and trade analysis
7. Performance metrics are collected for comparison

## Limitations & Important Disclaimers

**This is a simulation for entertainment and educational purposes only.**

- Simulation only; not connected to real markets
- Results are NOT indicative of real trading performance
- Agents use LLM-based reasoning, not professional trading algorithms
- Data may not reflect real-time market conditions accurately
- NO financial advisors, risk management protocols, or institutional safeguards
- DO NOT use for actual trading, portfolio management, or financial decisions
- This is a hobby project meant to be fun and educational, not a serious trading system
- LLMs can hallucinate, make errors, and are unpredictable in financial contexts
- Use only as a learning tool and entertainment project

## Contributing

Contributions are welcome. Areas for enhancement:
- Additional trader personas and strategies
- Enhanced market analysis capabilities
- Risk management constraints
- Real-time market data integration
- Backtesting against historical data
- Advanced performance analytics

## License

MIT License - See LICENSE file for details

## References

Built with OpenAI's Agents SDK and Model Context Protocol (MCP) servers for autonomous agent tooling and resource access.

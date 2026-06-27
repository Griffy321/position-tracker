# Position Tracker

A small portfolio simulation built in Python. It starts you with a cash balance, feeds in
simulated stock prices each round, and lets you buy and sell positions interactively. It
tracks holdings, average cost, cash, total portfolio value, and a full transaction history.

## Usage

```bash
python main.py
```

Each round prints the latest simulated prices and your portfolio state, then prompts you to
`buy`, `sell`, press Enter to skip, or type `end` to finish and print the final results.

## Files

- `main.py` — interactive simulation loop
- `portfolio_class.py` — `PortfolioActions` class: holdings, cash, buys/sells, valuation
- `sim_prices.py` — generates simulated price series

# Polymarket Calibration Analysis

Analyzing calibration and systematic mispricing in Polymarket prediction markets.

## Quick Start

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rtang0203/polymarket-calibration/blob/main/analysis.ipynb)

Click the badge above to open the analysis notebook directly in Google Colab.

## Overview

This project examines whether Polymarket prediction market prices are well-calibrated—i.e., do contracts priced at X cents win X% of the time?

### Key Methodology

- **Market-weighted calibration**: Each market contributes equally regardless of trade volume, preventing high-volume markets from dominating the analysis
- **Inverse probability weighting**: Trades are weighted by `1 / max(n_trades_in_market, cap)` to balance market representation
- **Capped weighting**: Markets with 100+ trades contribute equally; smaller markets are downweighted proportionally

### What's Included

| File | Description |
|------|-------------|
| `analysis.ipynb` | Main analysis notebook with calibration plots and methodology |
| `polymarket_data_collector.py` | Script to fetch fresh data from Polymarket's API |
| `data/polymarket_trades_sample.csv` | Sampled dataset (~80MB, ~1500 markets) for demonstration |

## Sample Results

The analysis shows that Polymarket is reasonably well-calibrated overall, with:
- Mean absolute calibration error of approximately 3-5 cents
- Slight underconfidence at low prices (5-25c range)
- Good calibration at high prices (70c+)

## Running Locally

```bash
# Clone the repo
git clone https://github.com/rtang0203/polymarket-calibration.git
cd polymarket-calibration

# Install dependencies
pip install pandas numpy matplotlib seaborn scipy

# Run the notebook
jupyter notebook analysis.ipynb
```

## Collecting Full Dataset

The included sample contains ~1500 randomly sampled markets. To fetch the full dataset from Polymarket's API:

```bash
python polymarket_data_collector.py
```

This will collect trade data from resolved markets. See the script for configuration options.

## Methodology Notes

### Why Market Weighting?

Without weighting, high-volume markets dominate the calibration analysis. A single market with 50,000 trades can overwhelm hundreds of smaller markets in the same price bin. Market weighting ensures each market contributes equally to the calibration estimate, giving a more accurate picture of overall market efficiency.

### Data Limitations

- Sample dataset contains ~1500 of ~20,000 total resolved markets
- High-volume markets are capped at 10,000 trades during collection (API pagination)
- Trade data skews toward recent trades for capped markets

## License

MIT

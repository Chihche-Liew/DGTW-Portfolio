# Replication Package: Measuring Mutual Fund Performance with Characteristic-Based Benchmarks

This repository contains a replication of the portfolio construction methodology from **Daniel, Grinblatt, Titman, and Wermers (1997)** published in the *Journal of Finance*: "Measuring Mutual Fund Performance with Characteristic-Based Benchmarks".

## Overview

The DGTW approach creates characteristic-based benchmarks by constructing 125 value-weighted portfolios (5×5×5) based on three stock characteristics:
- **Size** (market equity quintiles)
- **Book-to-Market** ratio quintiles  
- **Momentum** (12-2 month return quintiles)

This methodology enables more precise performance evaluation by matching mutual fund holdings to portfolios with similar characteristics.

## Data Sources

The implementation uses:
- **CRSP** monthly and daily stock files for returns and market equity
- **Compustat** fundamental data for book equity calculation
- **CRSP/Compustat Merged (CCM)** linking table
- Sample period: 2020-2024 (configurable)

## Key Features

### Portfolio Construction
- Creates 125 characteristic-sorted portfolios using NYSE breakpoints
- Implements proper momentum calculation (12-2 month window)
- Handles multiple share classes and delisting returns
- Uses value-weighted returns within each portfolio

### Outputs
1. **125 Portfolio Returns** (`dgtw_125_portfolio_returns.csv`)
   - Monthly returns for all size×book-to-market×momentum combinations
   - Portfolio statistics (number of stocks, total market equity)

2. **Stock-Benchmark Mapping** (`dgtw_stock_benchmark_mapping.csv`)
   - Maps individual stocks to their characteristic-matched benchmark
   - Enables abnormal return calculation for performance evaluation

## Usage

### Prerequisites
```bash
pip install pandas numpy wrds
```

### WRDS Access
Requires valid WRDS subscription and credentials. Update the connection line:
```python
conn = wrds.Connection(wrds_username="your_username")
```

### Running the Analysis
1. Open `dgtw_portfolio_construction.ipynb`
2. Configure date parameters in Cell 1:
   ```python
   OUTPUT_START_DATE = '2020-06-30'
   OUTPUT_END_DATE = '2024-12-31'
   DATA_START_DATE = '2017-01-01'
   ```
3. Execute all cells sequentially

## Methodology Details

### Book Equity Calculation
Following standard academic practice:
```
BE = Stockholders' Equity + Deferred Tax Credits - Preferred Stock
```

### Portfolio Formation
- **Timing**: June of year t using data through May t
- **Holding Period**: July t through June t+1
- **Breakpoints**: Based on NYSE stocks only (EXCHCD=1, SHRCD=10,11)
- **Weighting**: Value-weighted using market equity

### Momentum Calculation
- **Window**: Months t-12 through t-2 (excluding most recent month)
- **Minimum**: 8 valid return observations required
- **Calculation**: Compound returns over available months

## File Structure

```
├── dgtw_portfolio_construction.ipynb    # Main analysis notebook
├── README.md                           # This file
├── dgtw_125_portfolio_returns.csv      # Output: Portfolio returns
└── dgtw_stock_benchmark_mapping.csv    # Output: Stock benchmarks
```

## Citation

If you use this replication package, please cite the original paper:

```
Daniel, K., Grinblatt, M., Titman, S., & Wermers, R. (1997). 
Measuring mutual fund performance with characteristic-based benchmarks. 
Journal of Finance, 52(3), 1035-1058.
```

## Notes

- Requires significant computational resources for large sample periods
- WRDS connection may timeout for very large queries
- Results may differ slightly from original due to data updates and methodology choices
- Designed for academic research and educational purposes

## Contact

For questions about this replication package, please refer to the original DGTW (1997) methodology or standard academic finance resources. 
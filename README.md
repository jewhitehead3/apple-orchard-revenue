# How much will an apple orchard earn this year, and how sure can the grower be?

An orchard of 100 trees should expect about 4,990 USD in a season, and how far a real season can stray from that depends on how much the trees differ from one another. This notebook models one season's revenue from the count, weight and quality of the apples, and solves the model by formula and by simulation. It reaches three results:

- **Expected revenue is the product of averages.** Trees, times apples per tree, times weight, times average price gives 4,988 USD, and the model confirms it.
- **If trees differ only by chance, revenue varies by 0.7%.** A simulation of 2,000 seasons matches the formula.
- **Field data say trees differ far more, and the spread becomes 4.6%.** The simple model understates the variation in yield between trees by a factor of nearly seven.

![Two histograms of simulated season revenue on one axis. Both center on 4,988 USD. When trees differ by chance only, the standard deviation is 35 USD. When trees differ as in field data, it is 231 USD.](figures/revenue_spread.png)

**Read the analysis:** [apple_orchard_revenue.ipynb](apple_orchard_revenue.ipynb). GitHub shows it with every table and figure, so nothing needs to be installed to read it.

## Run it

```
conda env create -f environment.yml
conda activate apple-orchard-revenue
jupyter lab apple_orchard_revenue.ipynb
```

The notebook runs from top to bottom in about half a minute. Its last section has sliders that recompute the forecast for any orchard, and they need a running kernel. It was last run with Python 3.13, NumPy 2.4, SciPy 1.17, pandas 2.3, Matplotlib 3.10 and ipywidgets 8.1.

## Files

| File | Contents |
|---|---|
| `apple_orchard_revenue.ipynb` | The analysis: model, formulas, simulation and checks |
| `figures/revenue_spread.png` | The figure above, written by the notebook |
| `environment.yml` | The conda environment |

## Sources

- Miranda, C. and Royo, J. B. (2004). [Statistical model estimates potential yields in 'Golden Delicious' and 'Royal Gala' apples before bloom](https://www.researchgate.net/publication/248701745_Statistical_Model_Estimates_Potential_Yields_in_Golden_Delicious'_and_Royal_Gala'_Apples_before_Bloom). *Journal of the American Society for Horticultural Science*, 129(1), 20–25.
- Zhang, J., Thiele, G. F. and Rowe, R. N. (1995). [Gala apple fruit size distribution](https://www.tandfonline.com/doi/pdf/10.1080/01140671.1995.9513871). *New Zealand Journal of Crop and Horticultural Science*, 23(1), 85–88.

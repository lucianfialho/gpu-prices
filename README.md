# GPU prices

Daily prices of graphics cards used for machine learning: buying in Brazil and in the US, and renting by the hour.
Updated by the collector behind **[canibuythisgpu.com](https://canibuythisgpu.com)**, where you can see which AI models each card runs and when buying beats renting.

| File | Content |
| --- | --- |
| `brazil.csv` | Lowest upfront price per card, store and day, in BRL (KaBuM!, Waz, Patoloco) |
| `us.csv` | US store prices in USD, collected by [RadDadd/gpu-price-tracker](https://github.com/RadDadd/gpu-price-tracker) |
| `rental.csv` | On-demand price per GPU per hour in USD, by cloud provider |

## Caveats

- Older KaBuM! rows come from [Internet Archive](https://web.archive.org) captures of the first listing page, so there are gaps.
- Vast.ai and RunPod rows are the lowest offer available at collection time; the others are list prices.
- `packet.ai (shared)` is a pooled card, not a whole one.
- Prices change. Check the store or provider before deciding anything.

## Using the data

Please credit [canibuythisgpu.com](https://canibuythisgpu.com). Prices belong to their stores and providers; `us.csv` belongs to its original collector, who has not declared a license.

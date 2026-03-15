# E-Commerce Funnel Drop-Off Analysis

## Overview
Analyzed 500,000+ real-world e-commerce events from the UCI Online Retail dataset
(October 2019) to identify user drop-off patterns across the conversion funnel.
The goal was to diagnose where and why users abandon the purchase journey and
provide actionable recommendations a business could act on.

**Tools:** Python, pandas, matplotlib, seaborn  
**Dataset:** [eCommerce behavior data — Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)  
**Notebook:** [funnel_analysis.ipynb](funnel_analysis.ipynb)

---

## Business Questions Answered
1. What is the drop-off rate at each stage of the funnel?
2. Which product categories have the highest view-to-cart conversion?
3. Does price range affect purchase conversion rate?
4. Which brands convert best from cart to purchase?

---

## Funnel Results

| Stage    | Unique Users | Conversion Rate | Drop-Off  |
|----------|-------------|-----------------|-----------|
| View     | 89,108      | 100%            | —         |
| Cart     | 4,441       | 5.0%            | -95.0%    |
| Purchase | 2,755       | 3.1%            | -37.9%    |

> 95% of users who viewed a product never added it to cart —
> the biggest drop-off point in the entire funnel.

---

## Key Findings

### Finding 1 — Massive view-to-cart drop-off
95% of users abandoned at the product view stage without adding to cart.
This is the single largest revenue leakage point in the funnel and the
highest priority area for intervention.

### Finding 2 — Electronics dominates all categories
Electronics converted at **8.76% view-to-cart** — nearly 6x higher than
the next best category (construction at 1.86%). Electronics users arrive
with significantly higher purchase intent than any other segment.

| Category     | Views  | Carts | View-to-Cart % |
|--------------|--------|-------|----------------|
| Electronics  | 42,388 | 3,712 | 8.76%          |
| Construction | 2,092  | 39    | 1.86%          |
| Auto         | 2,792  | 47    | 1.68%          |
| Appliances   | 11,017 | 158   | 1.43%          |
| Computers    | 5,231  | 52    | 0.99%          |
| Furniture    | 3,362  | 3     | 0.09%          |

### Finding 3 — $150–$300 is the conversion sweet spot
Items priced between $150–$300 achieved the highest purchase conversion
rate at **6.83%**. Conversion drops noticeably for items above $300,
indicating price sensitivity at the premium tier.

| Price Range | Views  | Purchases | Conversion % |
|-------------|--------|-----------|--------------|
| <$50        | 26,130 | 1,254     | 4.80%        |
| $50–$150    | 35,574 | 2,029     | 5.70%        |
| $150–$300   | 33,530 | 2,291     | 6.83%        |
| $300–$600   | 23,832 | 1,170     | 4.91%        |
| $600+       | 23,261 | 1,220     | 5.24%        |

### Finding 4 — LG and Samsung lead cart-to-purchase conversion
Among brands with significant cart volume, LG (68.75%) and Samsung (67.61%)
convert best from cart to purchase — indicating stronger brand trust and
lower purchase hesitation compared to other brands.

| Brand   | Carts | Purchases | Cart-to-Purchase % |
|---------|-------|-----------|--------------------|
| LG      | 32    | 22        | 68.75%             |
| Samsung | 1,658 | 1,121     | 67.61%             |
| Oppo    | 101   | 68        | 67.33%             |
| Huawei  | 262   | 173       | 66.03%             |
| Apple   | 1,317 | 843       | 64.01%             |

### Finding 5 — 4,607 users skipped cart entirely
These users went directly from view to purchase without adding to cart,
suggesting strong pre-formed purchase intent — likely driven by brand
loyalty or direct search behavior.

---

## Recommendations

| # | Recommendation | Finding it addresses |
|---|---------------|----------------------|
| 1 | Focus discount campaigns on $150–$300 price band — highest ROI per promotion spend | Finding 3 |
| 2 | Add urgency triggers on electronics product pages (limited stock, flash sale timers) | Finding 2 |
| 3 | Implement cart abandonment email or push notification within 1 hour of drop-off | Finding 1 |

---

## Data Quality Notes
- Raw data contained more purchase events than cart events (9,758 vs 8,409)
  due to users purchasing directly without carting — a known behavior in
  this dataset
- Fixed by merging cart and purchase events on user_id to count only users
  who completed both steps sequentially
- 500K row sample used from the full 14GB dataset for performance

---

## Project Structure
```
├── funnel_analysis.ipynb       # Full analysis notebook
├── funnel_chart.png            # Conversion funnel visualization
├── category_conversion.png     # View-to-cart rate by category
├── price_conversion.png        # Conversion rate by price range
├── brand_conversion.png        # Cart-to-purchase rate by brand
└── README.md
```

---

## How to Run
```python
# Mount Google Drive in Colab
from google.colab import drive
drive.mount('/content/drive')

# Load sample (500K rows from 14GB dataset)
import pandas as pd
df = pd.read_csv('/content/drive/MyDrive/2019-Oct.csv', nrows=500000)
```

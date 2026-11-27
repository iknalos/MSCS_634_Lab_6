# MSCS 634 Lab 6: Association Rule Mining with Apriori and FP-Growth

Rahul Solanki, MSCS-634-B01: Advanced Big Data and Data Mining, Professor Satish Penmatsa

## Purpose

Find products that are bought together in the UCI [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (541,909 invoice lines from a UK online gift shop, December 2010 to December 2011). The lab mines frequent itemsets with Apriori and FP-Growth, compares the two algorithms' output and speed, and turns the itemsets into association rules (support, confidence, lift), with Seaborn charts at each step.

| File | Contents |
|---|---|
| `MSCS_634_Lab_6.ipynb` | All code, outputs, charts, and the written analysis |
| `requirements.txt` | Python packages needed to run the notebook |

## Key insights

After cleaning there are 19,773 invoices (transactions) and 3,763 products. The data is very sparse: the best seller is in only 11.5% of invoices, so the minimum support is **2% (396 invoices)**, and the minimum confidence for rules is **50%**.

| Algorithm (mlxtend) | Frequent itemsets | Time at 2% | Peak memory |
|---|---|---|---|
| Apriori (default) | 395 | about 5 s | 2.7 GB |
| FP-Growth | 395 | about 2 s | 57 MB |
| Apriori (`low_memory=True`) | 395 | about 0.4 s | 9 MB |

- **Same output:** both algorithms found the same 395 itemsets (302 single items, 90 pairs, 3 triples) with identical support, and therefore the same 61 rules.
- **FP-Growth beat the standard Apriori** at every threshold of 3% or lower (about 2.5 times faster at 2%, with about 50 times less memory). Apriori checks every candidate itemset against all invoices (45,451 candidate pairs at 2%). Below 2% it would need 4.6 GB or more, so it was not run there.
- **Implementation matters too:** mlxtend's low-memory Apriori was the fastest at every threshold. It counts candidates with NumPy on only the invoices that contain each prefix, while mlxtend's FP-Growth builds its tree in pure Python. The patterns here are short (at most 3 items at 2%), so Apriori's extra passes are cheap.
- **The rules show that customers buy one product in several designs.** Nearly all 61 rules (lift 5.0 to 18.2) link variants of the same product: Regency teacups, jumbo bags, Charlotte bags, lunch bags and boxes, alarm clocks, and kneeling pads. The strongest rule is Pink + Roses Regency teacup -> Green Regency teacup (confidence 90.5%, lift 17.7).
- **Confidence alone can mislead:** Jumbo Bag Red Retrospot is the consequent of 13 rules only because it is in 10.6% of all invoices, so those rules have the lowest lifts (5.3 to 7.6).
- **Possible uses:** "complete the set" suggestions, a three-teacup bundle, and placing the jumbo bag designs next to each other.

## Challenges and decisions

- **Cleaning:** removed rows with no description, cancellations (invoice numbers starting with "C"), zero or negative quantities and prices, and non-product lines (postage, manual adjustments, bank charges, Amazon fees). Postage alone was on about 1,250 invoices and would have shown up in many rules.
- **Product names:** 212 stock codes had more than one description. Each code got its most common name, and codes with the same name were merged. Each item is counted once per invoice.
- **Choosing the threshold:** at 5% no pairs are frequent; at 1%, 830 items would create 344,035 candidate pairs. 2% gives pairs and triples and keeps the rule list readable.
- **Memory:** the default Apriori peaked at 2.7 GB at 2%. Its timing sweep stops there, and the low-memory version covers lower thresholds.
- **Fair timing:** each timing is the best of 3 runs, and memory was measured in a separate run (`tracemalloc` slows Python code down).
- **Customer ID** is missing on 135,080 rows. Those rows were kept, because the invoice number is enough to define a transaction.

## How to run

Python 3.11 with the packages in `requirements.txt` (`pip install -r requirements.txt`). Open `MSCS_634_Lab_6.ipynb` and run all cells. On the first run the notebook downloads the dataset (about 24 MB) from the UCI repository into `data/`. A full run takes about 4 minutes, mostly reading the Excel file and the timing runs. Timings will differ on other computers.

Data source: Chen, D. (2015). *Online Retail* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

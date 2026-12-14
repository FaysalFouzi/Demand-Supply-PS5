# Demand & Supply Planning for the PlayStation 5

**Workbook:** [`Demand_Supply_PS5_FINAL 3.xlsx`](Demand_Supply_PS5_FINAL%203.xlsx)
**Course:** Demand & Supply Management, HEC Lausanne (UNIL), Fall 2026 (Group 4)
**Team:** Anne-Marie Jara, Faysal Fouzi, Ilaria Bechi Gabrielli, Mehdi Houssaini, Vânia Miranda Pereira

## The question

How should Sony plan demand, production and materials for the PS5 family (PS5 Base and PS5 Pro) over the next 18 months? We start from three years of daily shipment data and follow the planning chain step by step: forecast demand, plan production capacity, schedule production, plan the materials down to the memory chips, and set inventory policies.

## How to read the workbook

Open the **Read Me** sheet first: it is the table of contents and links to every sheet. The **Key figures** sheet collects the headline results, each one linked to the sheet that computes it. Each step below names the sheet where it is done.

---

## Step 1. Understand the product and its supply chain (sheet M1)

We mapped how the PS5 is made and sold: external component suppliers, assembly, Sony as designer and integrator, distribution and retail. We drew the value-adding network and the bill of materials (processor and memory from AMD and Micron, storage with Kioxia NAND chips, power system, and so on). This bill of materials is what we later follow in the material planning of step 8.

## Step 2. Analyse and clean the demand data (sheet A3)

We set the forecasting goal (monthly shipments of the PS5 family, 3 to 18 months ahead, to support capacity and procurement decisions) and wrote down our assumptions. We then analysed the daily shipments from August 2023 to September 2026. Isolated outliers outside a 95% confidence interval were corrected (7 days); the November-December peaks were kept, because they are real demand. We compared daily, weekly and monthly data and chose the month as planning period, because it removes most of the noise while keeping the seasonality visible. The result is 36 monthly totals, on average about 5,700 consoles a month. The Pro model is a stable third of the volume.

## Step 3. Test for seasonality (sheet A4-A5, part 1)

An autocorrelation test checks whether demand repeats itself. The correlation at a 12-month lag is 0.60, well above the significance limit of 0.33: demand follows a yearly cycle, low in February and June and high in November-December, with a slight upward trend. This makes Holt-Winters, a forecasting method for trend and seasonality, the right model.

## Step 4. Build and optimise the forecast (sheets A4-A5 part 2, A6 Optimization)

We initialised the Holt-Winters model with a starting level, trend and seasonal index for each month, and tested it on the last year of data. We then searched for the best smoothing coefficients, which decide how fast the model reacts to new data: alpha = 0.1, beta = 0.1, with gamma fixed at 0.9. The forecast error (MAPE) is about 3%.

## Step 5. Produce the demand plan (sheet A6 Demand plan & performance)

The optimised model gives an 18-month demand plan from September 2026 to February 2028: 117,775 consoles in total, with a peak of 9,149 in December 2027. We measured the forecast errors (ME, MAE, MPE, MAPE) and recorded the coach's feedback and what we changed.

## Step 6. Plan production capacity (sheets A7)

The aggregate plan decides how many workers to employ each month to meet the demand plan, using the course's costs (labour, holding stock, backorders, hiring, layoffs). We compared three strategies:

| Strategy | Idea | Total cost |
|---|---|---|
| Level | Same production every month, stock absorbs the peaks | CHF 5.27 million |
| Chase | Workforce follows demand month by month | CHF 5.02 million |
| Hybrid (selected) | Mostly stable workforce, adjusted for the peak | CHF 5.02 million (cheapest) |

## Step 7. Schedule production week by week (sheets A8)

We broke the monthly plan into a weekly master production schedule (MPS) for November 2026 to October 2027. A rough-cut capacity check showed that the proposed schedule exceeded labour capacity in 8 of 12 months, so we adjusted it and chose the cheapest option (a little overtime in September). The authorized MPS is 76,084 consoles; 18 coherence checks confirm it ties back to the plans.

## Step 8. Plan the materials (sheets A9)

Material requirements planning (MRP) turns the console schedule into orders for its parts. We followed one branch of the bill of materials: console, storage module, SSD board, and the NAND flash chips (six per board), with lead times and lot sizes for each level. 76,084 consoles require 456,504 NAND chips. We also computed the economic order quantity (EOQ) for each level from estimated ordering and holding costs, and compared it with the MRP lot sizes.

## Step 9. Set inventory policies (sheets A10 and A11)

We applied the course's inventory models to the PS5:

| Model | What it decides | Result |
|---|---|---|
| EPQ | Production run size for the storage module | 1,676 units per run |
| Quantity discount | Best NAND order size with supplier discounts | 22,000 chips per order |
| Safety stock | Buffer for a 95% service level | 157 consoles, reorder point 1,742 |
| Periodic review | Order-up-to level when stock is checked every 2 days | 2,442 consoles |
| Newsvendor | How many units of a one-off Christmas bundle to order | 11,422 units |

## Step 10. Check everything ties together (Appendix)

The appendix sheets hold the raw and cleaned data, the forecast engine, and a final audit that checks totals, weekly and monthly ties, MRP balances and the inputs of every model, with an OK or CHECK result for each.

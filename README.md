# E-commerce Performance Analysis | Power BI & DAX

Academic business intelligence project exploring e-commerce sales, order profitability, customer activity, delivery performance and discount scenarios.

## Business questions
- How do revenue, profit and orders vary across products, customers and dates?
- How do actual and scheduled shipping times differ?
- How does a user-selected discount affect a simulated sales amount?

## Tools and model
Power BI Desktop and DAX. The original model references `FactSales`, `DimDate`, `DimCustomer`, `DimProduct`, and `Measures_Table`. Measures use `SUMX`, `DISTINCTCOUNT`, `DIVIDE`, `CALCULATE`, `DATESMTD`, `DATESYTD`, and `RELATED`.

## DAX evidence
See [selected_measures.dax](selected_measures.dax) for authentic formulas copied from the original Power BI model. These are **original expressions, not independently tested or corrected versions**.

| Measure | Purpose |
| --- | --- |
| Total Sales | Quantity × order-item price summed over fact rows |
| Total Profit | Sum of reported order profit |
| Total Orders | Distinct count of order IDs |
| Profit per Order | Reported profit divided by orders |
| Avg Delay Days | Average actual minus scheduled shipping time |
| Sales Simulation | Simulates discounted revenue using the model's parameter |

## Interpretation and limitations
- `Total Order Items` is defined as a distinct count of order IDs, identical to `Total Orders`, and therefore does not count individual items.
- `Late Deliveries (Count)` counts fact rows while `Late Delivery Rate %` divides by distinct orders. Their grain may differ.
- `Orders Missing Order Date` counts distinct blank date values, not the number of affected orders.
- Time intelligence mixes shipping-date, order-date and `DimDate` references. Relationships need review before interpreting results.
- The formulas were exported from Power BI Desktop but **have not been independently reconciled against underlying data**.

**Reproducibility:** A compatible semantic model is required to run the DAX; this repository does not include the dataset or PBIX.

**Author:** Sabilia Djamaldiev · BDEEM Master's programme

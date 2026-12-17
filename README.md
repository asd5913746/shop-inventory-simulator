# Shop Inventory Simulator

A small, dependency-free browser tool for experimenting with inventory policies in shop-management games and illustrative retail scenarios. This is an independent early-stage open-source project.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern browser. No server, account, installation, or API key is required.
3. Set opening stock, average demand, fluctuation, reorder point, target stock, supplier lead time, selling price and unit cost.
4. Run the simulation and inspect daily stock movements, stockouts, fill rate and gross margin. Export the results as CSV.

## Model

- Demand is reproducible using a user-specified random seed.
- Deliveries arrive at the beginning of the due day. Sales are capped at available inventory.
- At the end of each day, the simulator places a replenishment order if inventory position (on-hand plus outstanding orders) is at or below the reorder point. Orders raise the position to the order-up-to target.
- Revenue and gross margin use integer hundredths of the illustrative currency unit. Gross margin does not account for wages, rent, taxes or overhead. Order spend is recorded on the order date.
- Unfilled demand counts as lost sales; there are no backorders.

## Reproducible test case

Set opening stock to 10, daily demand to 8, fluctuation to 0%, reorder point to 4, target stock to 12, lead time to 2 days and run 3 days. Day 1 ends with 2 units and a 10-unit order. Day 2 has 6 lost sales. Day 3 receives 10 units and sells 8. The simulation core was checked against these expected results.

## 店鋪庫存模擬器

直接下載並用瀏覽器開啟 index.html，即可調整庫存、銷量、補貨門檻、進貨時間與價格，觀察缺貨率與毛利。結果可匯出 CSV。這是獨立的初版模擬工具，不是完整遊戲或正式營運系統。

## Limitations and possible extensions

The current version models a single product and one supplier with fixed lead time; demand is synthetic. Multi-product inventory, variable lead times, perishability and automated browser tests are potential contributions. This is not a production inventory or accounting system.

Issues and pull requests are welcome. Please include reproducible examples for bug reports.

## License

MIT.

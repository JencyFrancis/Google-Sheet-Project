# Superhero Hub: Interactive Dashboard in Google Sheets

This is an interactive sales dashboard built entirely in Google Sheets. I started with raw sales data for a fictional company that sells superhero hoodies and T shirts, and turned it into a dashboard with charts, pivot tables, and slicers that filter everything at once.
Link to the project: https://drive.google.com/drive/folders/1wzm8lWHnq2KUtuhyRrMDp0SEQPfDrsZ2

## About the data

The sheet has about 336 rows of sales from 2023 and 2024. The columns are product category, state, month, units sold, revenue, and profit.

## What I did

1. **Added a Year column** with the `YEAR()` function, so the slicers can filter by year.
2. **Set up the dashboard sheet** with a merged, styled title banner and a logo.
3. **Added three slicers** for year, product category, and state. Each one is connected to the full data range, so all of the charts respond when a filter changes.
4. **Built the charts:**
   * Three scorecards for total units sold, revenue, and profit
   * A smooth line chart of revenue by month, with a trend line
   * A column chart of revenue by state
5. **Used pivot tables for the charts that needed them.** These charts did not work correctly straight from the raw data, so I built each one from a pivot table placed on the dashboard sheet, underneath the chart:
   * A comparison of hoodies and T shirts across both years
   * A geo map of the United States showing units sold by state
6. **Formatted the dashboard** by changing the slicer colors, setting the background colors, and turning off the gridlines.

## What I learned

* Slicers only work reliably with pivot tables when the pivot table is on the same sheet as the slicers.
* Chart data usually needs the Aggregate option turned on, or the chart will show every row instead of totals.
* Copying and pasting a chart is a quick way to make several similar ones. I only had to change the data column and the title.
* Formatting the data as currency before building the charts keeps the number formatting consistent.

## Skills used

Google Sheets formulas, slicers, scorecard charts, line charts with trend lines, column charts, pivot tables, geo maps, and dashboard formatting.

## Notes

The data is fictional and was provided for practice. A good next step would be to add more charts, such as profit by product category, or to try the same dashboard on a different dataset.

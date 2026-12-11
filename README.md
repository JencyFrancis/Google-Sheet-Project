**Superhero Hub: Google Sheets Sales Dashboard**

This was a practice project. I wanted to get better at working with sales data and turning it into something you can actually click around in, so I built a dashboard in Google Sheets. The data is made up: a pretend store selling superhero hoodies and T shirts, with about 336 sales records across 2023 and 2024. Each row has the product category, state, month, units sold, revenue and profit.

You can see the finished dashboard in my [Google Drive folder](https://drive.google.com/drive/folders/1wzm8lWHnq2KUtuhyRrMDp0SEQPfDrsZ2).

**How I built it**

I began with the raw data and added a Year column using the YEAR() formula, since I knew I'd want to filter by year later. After that I made a separate sheet for the dashboard and gave it a title and logo.

The part I cared about most was making it interactive, so I added slicers for year, product category and state. When I change one, everything on the page updates. The dashboard has scorecards for total units sold, revenue and profit, a line chart of revenue by month, a column chart comparing revenue across states, a pivot table putting hoodies and T shirts side by side for both years, and a US map showing units sold by state.

Quite a few of the charts wouldn't show the right thing until I put a pivot table behind them, so that took some trial and error. Once that was sorted I spent a while on the look of it, changing the colours, background and gridlines until it felt cleaner.

**What I learned**

I'd used some of these features on their own before, but never all together. Building this showed me how slicers, pivot tables and charts depend on each other. The biggest lesson was that a chart is only as good as the data feeding it. Once I aggregated things properly and set up the pivot tables sensibly, the charts started behaving.

**Tools**

Google Sheets, YEAR() formula, pivot tables, slicers, scorecards, line charts, column charts and geo maps.

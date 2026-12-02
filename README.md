# American Spend skills

Public skills to access the Spend Graph. Made by American Spend.

No account and no API key. The signed-in data server is a different repository.

## compare-brands

A chart of two brands, labeled with their canonical names. One brand, or three or more, needs the [American Spend MCP](https://docs.americanspend.com/products/mcp). So does a category, a place, a daily or weekly series, or a dollar total.

`view` is required. For who grew, and for an established seasonal business, `prior-year` with `layout=bar-table` is the latest full month against the same month a year earlier: one bar per brand, and a table of spend, customers, and spend per customer. Without `layout`, `prior-year` is the last six months, each against the same month a year earlier. `prior-month` is twelve months of bars, each month against the month before. `first-month` is two lines, each month against the first, which is zero. Card volume is the dollar amount of purchases. On the bar-table plate that figure is called spend.

```
npx skills add americanspend/skills --skill compare-brands
```

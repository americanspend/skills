# American Spend skills

Public skills to access the Spend Graph. Made by American Spend.

No account and no API key. The signed-in data server is a different repository.

## compare-brands

A chart of two brands, labeled with their canonical names. One brand, or three or more, needs a sign-up and the [American Spend MCP](https://www.americanspend.com/mcp/start/). So does a category, a place, a daily or weekly series, or a dollar total.

`view` is required. For who grew, and for an established seasonal business, `prior-year` is the latest full month against the same month a year earlier: one bar per brand, and a table of spend, customers, and spend per customer. `layout=chart-only` on that view is the last six months, each against the same month a year earlier. `prior-month` is twelve months of bars, each month against the month before. `first-month` is two lines, each month against the first, which is zero. Card volume is the dollar amount of purchases. On the bar-table plate that figure is called spend.

```
npx skills add americanspend/skills --skill compare-brands
```

`brand-vs-brand` is an alias for `compare-brands`. Same chart, same instructions.

```
npx skills add americanspend/skills --skill brand-vs-brand
```

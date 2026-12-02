# American Spend skills

Public skills. No account and no API key.

The signed-in data server is a different repository. These skills call public chart routes and return a picture.

## compare-brands

A chart of two brands, labeled with their canonical names. One brand, or three or more, needs the [American Spend MCP](https://docs.americanspend.com/products/mcp). So does a category, a place, a daily or weekly series, or a dollar total.

`view` is required. `prior-year` compares each of the last six months with the same month a year earlier, and it is the one to use for an established seasonal business. `prior-month` is twelve months of bars, each month against the month before. `first-month` is two lines, each month against the first, which is zero. Card volume is the dollar amount of purchases.

```
npx skills add americanspend/skills --skill compare-brands
```

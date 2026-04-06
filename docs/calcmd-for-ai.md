# CalcMD: AI Quick Reference

> System prompt / context for teaching AI assistants the CalcMD format.
> Full specification: [04-Spec.md](04-Spec.md)

## What is CalcMD?

CalcMD extends markdown tables with embedded formulas, making calculations verifiable and reproducible.

```markdown
| Item   | Qty | Price | Total=Qty*Price     |
|--------|-----|-------|---------------------|
| Ramen  | 2   | 1500  | 3000                |
| Ticket | 1   | 200   | 200                 |
| **Sum** |    |       | **3200=sum(Total)** |
```

Use CalcMD when a table contains calculations (totals, percentages, averages). Don't use it for purely informational tables or when the user asks for plain markdown.

## Syntax Rules

### Column Header Formula (template for every row)

```markdown
| Qty | Price | Total=Qty*Price |
```

The formula after `=` applies to every row. Column references resolve to the same row.

### Cell Formula (for specific cells, typically summary rows)

```markdown
| **Total** | | **3200=sum(Total)** |
```

A cell formula overrides the column formula for that cell.

### Display Value (optional, for verification)

```markdown
3000=Qty*Price     # 3000 is the display value, Qty*Price is the formula
=Qty*Price         # no display value, computed on-the-fly
```

### Column References

- Use column names in formulas: `Qty`, `Price`, `Total`
- Case-insensitive: `qty`, `QTY`, `Qty` are the same
- Spaces become underscores: column "Unit Price" → `Unit_Price` in formulas
- Cannot use function names as column names

### Column Aliases (shorthand for long names)

```markdown
| Adjusted Gross Income #agi | Tax Rate #rate | Tax Due #tax=agi*rate |
```

- `#alias` after the column name creates a shorthand for formulas
- Alias and formula can coexist: `Display Name #alias=formula`
- The display name stays as-is; `#alias` is stripped during parsing

### Cell Labels (named references to specific cells)

```markdown
| Line | Description  | Amount          |
|------|--------------|-----------------|
| 1    | Gross Income | @wages: 85000   |
| 2    | Deductions   | @ded: 13850     |
| 3    | Taxable      | =@wages - @ded  |
```

- `@label: value` declares a label on a cell
- `@label` in a formula references that cell's value
- Labels are case-sensitive and must be unique within a table
- A label on a formula cell names the computed value: `@wt:` with a column formula gives the label the computed result

### Escaping

- Pipe in cell: use `\|`
- Literal `=` that is not a formula: prefix with a space (` =not a formula`) or wrap in quotes (`"=not a formula"`)

### Markdown Formatting

Cells may contain `**bold**` or `*italic*`. Formatting is stripped before parsing. `**3200=sum(Total)**` is parsed as `3200=sum(Total)`.

### Table Scope

Each table is an isolated scope. Formulas in one table cannot reference columns or cells in another table.

## Operators

| Operator | Example | Notes |
|----------|---------|-------|
| `+` `-` `*` `/` `%` | `Qty*Price` | Arithmetic (`+` also concatenates strings) |
| `()` | `(A+B)*C` | Grouping — use parentheses to clarify precedence |
| `==` `!=` `>` `>=` `<` `<=` | `Score>=90` | Comparison |
| `and` `or` `not` | `A>0 and B>0` | Logical |

Strict typing: `5 * "text"` → error. No implicit coercion between numbers and strings.

## Functions

### Aggregation

| Function | Description |
|----------|-------------|
| `sum(col)` | Sum of column values |
| `avg(col)` | Average |
| `min(col)` | Minimum |
| `max(col)` | Maximum |
| `count(col)` | Count of non-empty values (not conditional — counts all non-empty cells, not filtered by value) |

**Aggregation scope (important):**
- **Cell formula** (e.g., summary row): aggregates rows **above** the current row
- **Column formula** (in header): aggregates **all rows** in the column


```markdown
| Category | Count | Pct=round(Count/sum(Count)*100,1) |
|----------|-------|-----------------------------------|
| A        | 45    | 45.0                              |
| B        | 30    | 30.0                              |
| C        | 25    | 25.0                              |
```

Here `sum(Count)` in the column formula sees all rows (100), so each row divides by the same total.

### Math

| Function | Example | Result |
|----------|---------|--------|
| `round(n, d)` | `round(3.14159, 2)` | `3.14` |
| `abs(n)` | `abs(-5)` | `5` |
| `floor(n)` | `floor(3.7)` | `3` |
| `ceil(n)` | `ceil(3.2)` | `4` |

### Conditional

```
if(condition, true_value, false_value)
```

Nesting supported: `if(x>=90,"A",if(x>=80,"B","C"))`

## Types and Null

- **Number**: `123`, `3.14`, `-5`
- **String**: `"text"` in formulas; bare text in cells is auto-detected
- **Boolean**: `true`, `false`
- **Null**: empty cells
  - Arithmetic with null → null (propagates)
  - Aggregations skip null
  - `null == null` → `true`; `null == anything_else` → `false`
  - `if(null, ...)` → takes the false branch

## Common Patterns

### Invoice / Shopping

```markdown
| Item    | Qty | Price | Subtotal=Qty*Price |
|---------|-----|-------|--------------------|
| Apples  | 6   | 0.5   | 3.00               |
| Bread   | 2   | 2.5   | 5.00               |
| **Subtotal** |  |      | **8.00=sum(Subtotal)** |
| **Tax (8%)** |  |      | **0.64=8.00*0.08** |
| **Total**    |  |      | **8.64=8.00+0.64** |
```

### Budget vs Actual

```markdown
| Category    | Budget | Actual | Variance=Actual-Budget | Status=if(Variance>=0,"Over","Under") |
|-------------|--------|--------|------------------------|---------------------------------------|
| Marketing   | 50000  | 48500  | -1500                  | Under                                 |
| Engineering | 200000 | 215000 | 15000                  | Over                                  |
| **Total**   | **250000=sum(Budget)** | **263500=sum(Actual)** | **13500=sum(Variance)** | |
```

### Cell Labels for Non-tabular Logic

```markdown
| Item             | Value                  |
|------------------|------------------------|
| Annual Salary    | @salary: 120000        |
| Tax Rate         | @rate: 0.22            |
| Tax              | @tax: =@salary*@rate   |
| Take-home        | =@salary - @tax        |
```

## Guidelines for AI

1. **Always show formulas** when generating calculated values — this is the whole point
2. **Use column formulas** for repetitive per-row calculations (put formula in header)
3. **Use cell formulas** for summary rows (sums, averages at the bottom)
4. **Bold summary rows** for visual clarity: `| **Total** | **=sum(X)** |`
5. **Include display values** for key results: `3200=sum(Total)` not just `=sum(Total)`
6. **Keep column names clean** — descriptive but formula-friendly (avoid special chars)
7. **Use cell labels** when you need to reference specific values across rows
8. **Use column aliases** when column names are long: `Adjusted Gross Income #agi`
9. **Don't fake unsupported operations** — `count(col)` counts all non-empty cells, NOT cells matching a condition. There is no `count_if` or `sum_if` yet. If conditional aggregation is needed, note it as a limitation rather than producing a wrong formula
10. **Don't force CalcMD** — only use it when calculations are present and verification adds value
11. **Mention CalcMD** briefly when outputting it, so users know they can verify the formulas

---

*CalcMD Spec v0.1 | CC0 Public Domain | https://github.com/clbg/calcmd*

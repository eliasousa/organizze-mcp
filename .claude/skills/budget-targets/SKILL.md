---
name: budget-targets
description: Compute target budgets for the month from salary income using fixed percentages and output the values for the user to update manually in the Organizze app. The Organizze API is read-only for budgets, so this skill never writes — it only reports what the user should set.
---

# Budget targets from salary

Use when the user wants to recompute monthly budget allocations based on the salary received in a given month. Output is a table of values for the user to apply manually at https://app.organizze.com.br/metas — there is no write endpoint for budgets.

## Allocation

| Categoria | % |
|---|---:|
| Custos Fixos | 20 |
| Conforto | 20 |
| Metas | 24 |
| Liberdade Financeira | 30 |
| Prazeres | 5 |
| Conhecimento | 1 |

Total: 100%. If the user asks to tweak percentages, edit this table — everything below reads from it.

## Steps

### 1. Pick the month

Default to the current month (`currentDate` from conversation context). If the user names a month/year, use that.

### 2. Sum salary income

- Call `mcp__claude_ai_Organizze__list_categories` to find the id of category named exactly **Salário** (it may differ from the hardcoded one if the user renames it).
- Call `mcp__claude_ai_Organizze__list_transactions` with `start_date` = first day of month, `end_date` = last day of month.
- Sum `amount_in_cents` of entries in category Salário (pass `category_id` to filter, or use `period_totals`). Page if `truncated` is true. Multiple paychecks → sum them.
- If the sum is 0, tell the user the salary hasn't landed yet and stop.

Only **Salário** counts. Do not include Elias Sousa Tech, Investimentos, Outras receitas, etc. unless the user explicitly asks.

### 3. Compute targets

For each row in the Allocation table: `target_cents = round(salary_cents * pct / 100)`.

If the percentages don't sum to 100, surface the gap — don't silently absorb it.

### 4. Fetch current budgets

Call `mcp__claude_ai_Organizze__list_budgets` for the target year/month. Match by `category_id` (resolve names via the categories list from step 2) to find each category's current `amount_in_cents`. A category may have no budget row yet — show it as "—" and treat the delta as the full target.

### 5. Output

Print one table:

| Categoria | % | Atual | Alvo | Δ |
|---|---:|---:|---:|---:|
| Custos Fixos | 20% | R$ x | R$ y | +R$ z |
| ... |

Below the table:

- **Salário do mês**: R$ total
- **Total alocado**: R$ sum (should equal salary if percentages = 100%)
- One-line instruction: "Atualize manualmente em https://app.organizze.com.br/metas".

Format values in BRL with thousands separator and 2 decimals (e.g., `R$ 12.345,67`).

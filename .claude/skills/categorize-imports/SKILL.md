---
name: categorize-imports
description: Review and categorize Organizze transactions imported today via a tmp markdown file. The user syncs in the Organizze app, then invokes this skill to batch-categorize new transactions through edit-and-apply.
---

# Categorize Organizze imports

Use this when the user says they synced Organizze and wants to categorize newly-imported transactions. The flow is **list → write tmp file → user edits → apply via API**.

## Step 1 — Fetch today's imports

Today = `currentDate` from the conversation context.

The official API does not expose `created_at`. Find today's batch by creation order instead:

1. Call `mcp__claude_ai_Organizze__list_transactions` with `start_date` = today − 40 days, `end_date` = today, `list_mode` = `all_transactions`, `order_by` = `created_at_desc`, `per_page` = 40. (40 days covers the current credit-card invoice cycle, which can straddle months.)
2. Page (`page` = 2, 3, …) until the transaction IDs show a clear jump down. IDs from one sync are near-contiguous; the previous sync's IDs are much lower. Everything above the jump is today's batch.
3. Optionally cross-check with `mcp__claude_ai_Organizze__get_latest_imports` (unread imports per account).
4. Installments far in the future (next year) come in the same batch but fall outside the date range. Skip them and mention it to the user.

The user reviews **everything** in the batch, including ones already auto-categorized.

## Step 2 — Fetch categories

Call `mcp__claude_ai_Organizze__list_categories` once. Keep the full list in context — you need it to:
- Show the current category name in the table (`category_id` → name).
- Map loose names from the user's edits back to `category_id` when applying.

## Step 3 — Write the tmp file

Path: `tmp-categorize-YYYY-MM-DD.md` in the project root.

Call `mcp__claude_ai_Organizze__list_accounts` and `mcp__claude_ai_Organizze__list_credit_cards` if needed. Transactions already carry the account/card name in `account` and the card final in `card_last4`.

Group transactions by account (checking accounts) or credit card, one `##` section per account/card. Within each section, sort by `date` ascending and number sequentially starting at 1 (reset per section). Format:

````markdown
# Revisão de transações importadas em YYYY-MM-DD

## Como usar

- **Sugestão**: edite livremente. Substitua por outra categoria, mantenha "manter", ou apague pra não mexer.
- Quando terminar, me avise e eu aplico.

## Legenda
- `manter` = aceitar a categoria atual do app
- `?` = preciso de contexto seu
- Categorias válidas: <comma-separated list of all category names from list_categories>

## <Account or Card Name>

| # | TX ID | Data | Descrição | Valor | Atual | Sugestão |
|---:|---:|---|---|---:|---|---|
| 1 | <transaction_id> | MM-DD | <description> | <amount in R$> | <current category name> | <your suggestion> |
...

## <Next Account or Card Name>

| # | TX ID | Data | Descrição | Valor | Atual | Sugestão |
|---:|---:|---|---|---:|---|---|
...
````

For the **Sugestão** column, pre-fill with your best guess:
- `manter` if the current category seems correct.
- A specific category name if it's clearly wrong (e.g., FARMACIASEDSON in "Outros" → `Saúde`).
- `?` if the description is ambiguous (PIX to an unknown person, generic merchant like "AMAZON MARKETPLACE" without a clue).

Be conservative. Don't fight auto-categorizations that are reasonable.

## Step 4 — Wait for the user

Tell the user the file is ready and to ping you when done. Do **not** apply anything yet.

## Step 5 — Apply edits

When the user signals they're done, re-read the tmp file. For each row:

1. **Skip** if Sugestão is `manter`, `?`, empty, or matches the current category.
2. Otherwise, map the user's loose name to a real `category_id`. The user writes shorthand — examples observed:
   - `ifood`, `Ifood` → **Comida fora & Ifood**
   - `cartao adicional`, `cartões adicionais` → **Cartões adicionais**
   - `saude` → **Saúde**
   - `roupas` → **Roupas**
   - `mercado` → **Mercado**
   - `casa` → **Casa**
   - `pet` → **Pet**
   - `carros` → **Carros**
   - `presentes` → **Presentes e Doações**
   - `conforto` → **Conforto**
   - `streaming` → **Streaming & Assinaturas**
   - `viagens` → **Viagens**
   - `outros` → **Outros**
   - `familia` → **Familia**

   When in doubt, fuzzy-match against the categories list (case-insensitive, accent-insensitive, substring match). If nothing matches, ask the user before applying.

3. Call `mcp__claude_ai_Organizze__update_transactions_categories` once with all changes (`updates`: list of `{transaction_id, category}`, category by exact name, max 200 per call).

4. Report: count of changes by target category, plus any rows you skipped or flagged.

## Step 6 — Cleanup

After applying, ask the user if you should delete `tmp-categorize-YYYY-MM-DD.md`. Don't delete proactively.

## Notes

- The Organizze API does not expose which additional cardholder made a purchase. If the user asks, tell them — don't guess.
- Some Organizze auto-categorizations look odd (e.g., refund tagged "Transferencia interna"). Surface these in the table as-is; the user will correct them.
- Prazeres vs. Comida fora & Ifood: both apply to restaurants. The user has a deliberate distinction — don't normalize. When unsure, prefer `manter`.

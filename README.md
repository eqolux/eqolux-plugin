# Eqolux

Analyze your restaurant and hotel purchasing data from [Eqolux](https://www.eqolux.com) in a conversation: spend by supplier, establishment and category, product prices and how they evolve, savings opportunities, origins and carbon footprint. Import your recipe sheets (technical sheets) from your files into Eqolux, as drafts to review.

Eqolux reads supplier invoices, delivery notes and credit notes and turns them into structured purchase data. This plugin connects your Eqolux account and adds three skills that know how to read that data correctly and how to import recipes with your approval.

## What's included

- **Eqolux connector** (`https://mcp.eqolux.com/mcp`):
  - purchasing data, read only, through three tools: `list_organizations`, `describe_data` and `run_sql_query`;
  - recipes, for organizations where Eqolux's menu engineering module (Menus) is enabled: `list_recipes`, `list_ingredients` and `list_recipe_folders` read them, `prepare_recipe_import` checks recipe sheets and returns a recap without saving anything, and `import_recipes` imports a recap you approved.
- **Purchasing analysis skill**: spend by supplier, establishment, category or month, product prices and their evolution, origins, carbon footprint.
- **Savings opportunities skill**: the same product bought at very different prices, price increases, purchases above a negotiated price.
- **Recipe import skill**: reads recipe sheets from your spreadsheets, documents or PDFs (ingredients, quantities, yields, sub-recipes, steps, allergens, prices), shows you a recap, and imports the sheets you approve as drafts to review in Eqolux.

## Use it

1. Install the plugin, then connect the Eqolux connector and sign in with your Eqolux account.
2. Ask, for example:
   - "Who were my 10 biggest suppliers over the last 12 months?"
   - "How did spend evolve month by month in each of my hotels this year?"
   - "Which product prices increased the most in the last 6 months?"
   - "Where could I save money on my food purchases?"
   - "Import the recipe sheets in this workbook into Eqolux."

Answers link to the products, documents, suppliers and recipes in the Eqolux app.

## Recipe import

- Recipe import is available for organizations where Eqolux's menu engineering module (Menus) is enabled. Otherwise the assistant tells you it is not available; your Eqolux administrator or Eqolux support can help.
- Nothing is imported without your approval. The assistant first shows a recap: the sheets to create, the ingredients Eqolux will create because your catalogue does not have them yet, the prices and costs read from your files, and the points to check. It imports only after you approve that recap in a later message.
- Imported recipes are drafts marked "imported, to review": you review them in Eqolux, then validate them. The import never validates, archives or deletes a recipe, and a sheet already imported from the same file and tab or page is not imported again.
- The assistant does not invent a price, quantity or allergen your files do not give: it notes it on the sheet as a point to check.

## Data

- Purchasing analysis only reads data. The connector writes to Eqolux only to import recipes you approved: it creates the recipe sheets, as drafts, and the ingredients they need in your recipe catalogue.
- Every answer and every import is limited to the organizations, establishments, suppliers, documents and product categories your Eqolux account can access, with the same permissions as in the Eqolux app.
- What the connector returns is sent to the AI assistant you use (Claude or ChatGPT) to answer you. For a recipe import, the assistant sends Eqolux the recipe sheets it read from your files. The plugin sends no data anywhere else and stores nothing itself.
- The Eqolux server keeps a technical log of each query (user, organization, query text, duration) and of each recipe import (user, organization, number of sheets, outcome) for security and support.

See the [Eqolux privacy policy](https://www.eqolux.com/privacy-policy/) and [terms](https://www.eqolux.com/terms/).

## Support

[www.eqolux.com/contact](https://www.eqolux.com/contact/)

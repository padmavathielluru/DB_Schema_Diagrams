# MedVeda – DB Schema Diagrams

Static viewer for **PlantUML** ER and flow diagrams used by **EHealth-Backend**.

## What’s here

| File pattern | Source of truth (copy when updating) |
|--------------|--------------------------------------|
| `01_` … `08_*.puml` | `../EHealth-Backend/docs/DB_Schema_Diagrams/` |
| `signup_*.puml`, `login_*.puml` | `../EHealth-Backend/docs/uml/` |
| `index.html` | Loads the `.puml` files at runtime (no duplicate sources in JS). |

**Recommended diagram:** `06_consolidated_signup_trust_er.puml` (matches `app/models`).  
**Admin approval (doctor + org):** `07_admin_approval_er.puml` — `vendor_profiles.approval_*`, `approved_by`, `organization_applications` review fields.  
**Promotions engine:** `08_promo_engine_er.puml` — schema `promo` (discounts, coupons, banners, usage).  
`01_legacy_er_db_schema.puml` mirrors the older conceptual schema for comparison.

## Run locally

`index.html` uses `fetch()` to read `.puml` files. **file:// will not work** in most browsers.

```bash
cd DB_Schema_Diagrams
npx --yes serve .
# Open http://localhost:3000
```

Then pick a tab → **Preview** (uses plantuml.com for rendering).

## Deploy (e.g. Vercel)

Deploy this folder with **all** `.puml` files next to `index.html`.  
`vercel.json` is empty so static files are not rewritten away.

## Sync from backend after schema changes

```bash
cp ../EHealth-Backend/docs/DB_Schema_Diagrams/*.puml .   # includes 07_admin_approval_er.puml
cp ../EHealth-Backend/docs/uml/signup_sequence.puml \
   ../EHealth-Backend/docs/uml/signup_activity.puml \
   ../EHealth-Backend/docs/uml/login_sequence.puml \
   ../EHealth-Backend/docs/uml/login_activity.puml .
```

# DB Schema & Workflow Diagrams

Single-page web viewer to **preview**, **generate**, and **download** PlantUML diagrams for EHealth Backend (DB schema, signup/login flows).

## Contents

- **DB Schema (tables & relations)** – Core, access, org, vendor tables and relationships.
- **Signup – Sequence** – Solo doctor signup flow (API sequence).
- **Signup – Activity** – Signup flow for all roles (activity diagram).
- **Login – Sequence** – Login flow (API sequence).
- **Login – Activity** – Login flow (activity diagram).

## How to use

1. **Open** `index.html` in a browser (e.g. double-click, or `open docs/DB_Schema_Diagrams/index.html` on macOS).
2. **Select** a diagram from the tabs.
3. **Preview** – Click **Preview** to render via [PlantUML server](https://www.plantuml.com/plantuml) (requires internet). Choose **SVG** or **PNG** for the preview.
4. **Edit** – Optionally edit the PlantUML source in the right panel, then Preview again.
5. **Download** – Click **Download** to save the current diagram as SVG or PNG.

## Source of diagrams

The embedded diagrams are derived from:

- `EHealth-Backend/docs/uml/db_schema.puml`
- `EHealth-Backend/docs/uml/signup_sequence.puml`
- `EHealth-Backend/docs/uml/signup_activity.puml`
- `EHealth-Backend/docs/uml/login_sequence.puml`
- `EHealth-Backend/docs/uml/login_activity.puml`

To update the web viewer after changing those `.puml` files, copy the contents into the `DIAGRAMS` object in `index.html`.

## Deploy to Vercel

You can deploy this folder as a static site on [Vercel](https://vercel.com):

1. Push your repo to GitHub (if not already).
2. In [Vercel](https://vercel.com), click **Add New** → **Project** and import your repository.
3. Set **Root Directory** to `docs/DB_Schema_Diagrams` (click **Edit** next to the root and enter `docs/DB_Schema_Diagrams`).
4. Leave **Build and Output Settings** as default (no build command; Vercel will serve `index.html` as a static site).
5. Click **Deploy**.

Your diagram viewer will be live at `https://your-project.vercel.app`. Preview and Download will work because the page loads pako from a CDN and calls the PlantUML server from the browser.

## Technical note

Rendering uses the public PlantUML server; the page encodes the diagram with deflate + PlantUML’s custom base64 and requests the image URL. Download fetches that image and triggers a file save.

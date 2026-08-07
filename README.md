# Forge Model Viewer

A browser-based 3D BIM model viewer built with the **Autodesk Platform Services (APS) Viewer API v7**. Developed during my role as Application Developer at **Aecon Group Inc.** to enable engineers and project managers to inspect live construction models directly in the browser — no desktop software required.

## What It Does

- Loads and renders full 3D BIM models (Mechanical, Structural) in the browser using WebGL
- Supports **multi-model switching** via a dropdown — swap between model disciplines in real time without reloading the page
- Handles **OAuth 2.0 client credentials flow** end-to-end: fetches a scoped access token from the Autodesk auth endpoint (`/authentication/v2/token`) and passes it to the viewer's `getAccessToken` callback
- Resolves model **URNs** (Base64-encoded Forge document identifiers) and loads the default geometry from each document

## Context

At Aecon, construction projects generate large BIM files (Revit, Navisworks) that are uploaded to **Autodesk Construction Cloud (ACC)**. This viewer was built to let non-CAD stakeholders — project managers, site engineers, QA teams — review model geometry directly in a browser tab, linked from internal dashboards. The initial models were from the **CAPE HJ** project (Mechanical + Structural disciplines).

## Tech Stack

| Layer | Technology |
|---|---|
| Viewer SDK | Autodesk Platform Services (Forge) Viewer v7 |
| Auth | OAuth 2.0 — client credentials grant (`data:read`, `data:create` scopes) |
| Storage | Autodesk Model Derivative API (URN-based) |
| Frontend | Vanilla HTML / JavaScript (no framework) |

## How It Works

```
Browser
  └── initializeViewer()
        ├── OAuth token fetch → Autodesk /authentication/v2/token
        ├── Autodesk.Viewing.Initializer (env: AutodeskProduction2)
        ├── GuiViewer3D mount on #viewer div
        ├── Dropdown populated from models array (name + URN)
        └── Autodesk.Viewing.Document.load(urn)
              └── getRoot().getDefaultGeometry() → viewer.loadDocumentNode()
```

## Setup

1. Create an app at [Autodesk Platform Services](https://aps.autodesk.com/) and obtain a Client ID and Client Secret.
2. Copy `config.example.js` to `config.js` and fill in your credentials:

```js
const FORGE_CLIENT_ID = 'your_client_id';
const FORGE_CLIENT_SECRET = 'your_client_secret';
```

3. Add your model URNs to the `models` array in `index.html`:

```js
const models = [
  { name: 'My Mechanical Model', urn: 'urn:dXJuOmFkc2s...' },
  { name: 'My Structural Model', urn: 'urn:dXJuOmFkc2s...' }
];
```

4. Open `index.html` in a browser (or serve with any static server — no backend needed).

> **Note:** Never commit real credentials. The `config.js` file is in `.gitignore`.

## Related Skills

- Autodesk Forge / APS Viewer API
- OAuth 2.0 (client credentials)
- BIM / Autodesk Construction Cloud integration
- Vanilla JavaScript DOM manipulation

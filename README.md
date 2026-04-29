  Full-stack version of a small app for managing catering jobs. The backend takes a pasted WhatsApp message describing a
   service, parses out the date, location, time and subcategories, prices the job from a small set of rules and stores
  everything in SQLite. The frontend is a single-page PWA that talks to the API.

  The backend can be deployed standalone (it's the same code as the `servicos-backend` repo) and the frontend can be
  hosted as a static site or installed as a PWA on the phone.

  ## Project layout

  .
  ├── backend/
  │   ├── main.py            # FastAPI app, models, parsing and pricing
  │   ├── requirements.txt
  │   └── Procfile
  └── frontend/
      ├── index.html         # SPA — UI, styles and logic in a single file
      └── service-worker.js  # PWA service worker

  ## Backend

  FastAPI + SQLAlchemy with the async `databases` library, SQLite for persistence.

  ### Run locally

  ```bash
  cd backend
  python -m venv venv
  source venv/bin/activate        # Windows: venv\Scripts\activate
  pip install -r requirements.txt
  uvicorn main:app --reload
```
  Swagger docs at http://localhost:8000/docs.

  Endpoints

  ┌────────┬─────────────────────────────┬──────────────────────────────────────┐
  │ Method │            Path             │             Description              │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ POST   │ /adicionar_servico          │ Create a job from a WhatsApp message │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ GET    │ /pendentes                  │ List jobs not yet done               │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ GET    │ /realizados                 │ List jobs already done               │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ POST   │ /marcar_como_realizado/{id} │ Mark a job as done                   │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ POST   │ /marcar_como_pago/{id}      │ Mark a job as paid                   │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ GET    │ /resumo                     │ Totals and per-month breakdown       │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ DELETE │ /limpar_servicos            │ Wipe all jobs                        │
  ├────────┼─────────────────────────────┼──────────────────────────────────────┤
  │ POST   │ /popula_servicos_fixos      │ Seed the database with sample data   │
  └────────┴─────────────────────────────┴──────────────────────────────────────┘

  Pricing rules

  ┌──────────────────────┬─────────┬───────┐
  │    Subcategories     │  Time   │ Price │
  ├──────────────────────┼─────────┼───────┤
  │ Montagem + Aperitivo │ < 08:00 │  97 € │
  ├──────────────────────┼─────────┼───────┤
  │ Montagem + Aperitivo │ ≥ 08:00 │  90 € │
  ├──────────────────────┼─────────┼───────┤
  │ Chegada + Bolo       │ —       │  95 € │
  ├──────────────────────┼─────────┼───────┤
  │ Jantar + Fim         │ —       │ 110 € │
  ├──────────────────────┼─────────┼───────┤
  │ Jantar + Bolo        │ —       │  50 € │
  └──────────────────────┴─────────┴───────┘

  Frontend

  Single index.html with all CSS and JS inline. Three tabs: pending jobs, completed jobs (grouped by month) and a
  summary view with totals. Uses a service worker so it can be installed as a PWA on mobile.

  By default it talks to a deployed backend URL (hard-coded as DEFAULT_API_BASE in index.html). The URL can be changed
  at runtime — double-click the header to open the settings modal — and is persisted in localStorage.

  ### Run locally

  ```bash
  Anything that serves static files works. For example:

  cd frontend
  python -m http.server 5500

  Then open http://localhost:5500. Double-click the header and point it at your local backend (http://localhost:8000).
```
  Notes

  - CORS is wide open in the backend (allow_origins=["*"]). Tighten it for production.
  - The frontend hits /health to check connectivity but the backend doesn't actually expose that route — the connection
  indicator stays red even when the API is reachable. Adding a simple @app.get("/health") returning {"ok": True} would
  fix it.
  - The SQLite file is created at startup in the backend's working directory.
  - Frontend is a single file by design — easy to host anywhere, no build step.
  - UI text is in Portuguese.

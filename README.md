# Urban Services 2.0

A home-service marketplace portfolio prototype built on an existing Django academic project. Two modes are included: an interactive browser-only showcase and the original Django application with targeted backend improvements.

## Interactive showcase (recommended for LinkedIn)
Open `docs/index.html` in a modern browser, or run `python -m http.server 8000 --directory docs` and visit http://localhost:8000. The showcase includes searchable/filterable service cards, price sorting, scheduling, booking history, simulated payment, cancellation, downloadable text receipts, provider listing CRUD, live metrics, dark mode and local browser persistence. All records are fictional; no real payment, provider verification or appointment is made. The showcase does not connect to Django or PostgreSQL.

## GitHub Pages
1. Create a public GitHub repository named `urban-services`.
2. Upload the contents of this folder (not the ZIP itself) to the repository root.
3. In Settings → Pages, choose Deploy from a branch, main, `/docs`, then Save.
4. Open the published URL shown by GitHub and verify the demo. Add that URL and the repository URL to LinkedIn Featured.

## Django backend (local)
Python 3.11 or 3.12 recommended.
```
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000/user/home/ or /admin/. SQLite is default; PostgreSQL is optional via environment variables in `env.example`. Use Django admin to create bookable Item records. Existing templates and theme assets are retained. Provider listing ownership and customer booking checks have been tightened; booking and invoice creation are atomic. The legacy provider Service and customer Item models remain separate. No real payment gateway is included.

## Architecture
Browser showcase: HTML/CSS/JavaScript → localStorage. Django mode: templates → URLs/views/forms → Django ORM → SQLite/PostgreSQL. The two modes are independent.

## Verification and limitations
JavaScript syntax and Python compilation checked. Django runtime tests require installed dependencies. This is a portfolio prototype, not production-ready software. Original third-party assets are retained; review their licenses before public redistribution. No real credentials or database are needed for the showcase.

The optional legacy template export tool writes to `legacy-demo/`, not the interactive `docs/` showcase. Do not enter real personal information in the demo.

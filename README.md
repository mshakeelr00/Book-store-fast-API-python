# FastAPI Bookstore Management API

A Python project for a small bookstore. Use the interactive Swagger interface to
create, read, update, and archive books, manage inventory, record sales, and
review inventory and sales totals.

## Requirements

- Python 3.10 or newer
- Visual Studio Code (optional)
- SQLite (included in Python; no database installation needed)

## How to run on Windows

Extract the ZIP and open the extracted `bookstore-fastapi` folder in VS Code.
Open **Terminal > New Terminal**. Run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

If PowerShell blocks activation, use these commands instead, without activation:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

For macOS/Linux, use `python3 -m venv .venv`, `source .venv/bin/activate`,
then the same pip and uvicorn commands.

Open http://127.0.0.1:8000/docs in your browser. SQLite creates
`bookstore.db` automatically on first startup and keeps records after restart.
The API is intended for local development, not public deployment.

## Folder structure

```text
bookstore-fastapi/
├── app/
│   ├── __init__.py
│   ├── main.py        # Routes and business logic
│   ├── database.py    # SQLite tables and transactions
│   └── schemas.py     # Pydantic validation
├── tests/
│   ├── __init__.py
│   └── test_api.py
├── requirements.txt
├── .gitignore
└── README.md
```

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | / | Welcome |
| POST | /books | Create book |
| GET | /books | List, search, filter and paginate |
| GET | /books/{book_id} | Get one book |
| PATCH | /books/{book_id} | Update book details |
| DELETE | /books/{book_id} | Archive a book with zero stock |
| POST | /inventory/{book_id}/adjust | Add or remove stock with reason |
| GET | /inventory/low-stock | List stock at/below threshold (default 5) |
| GET | /inventory/movements | Audit stock changes |
| POST | /sales | Complete a sale and deduct inventory |
| GET | /sales | List sales |
| GET | /sales/{sale_id} | Read a sale |
| GET | /dashboard | Inventory and sales summaries |

## Step-by-step Swagger demo

For each request, expand its endpoint, click **Try it out**, enter the request
body or URL parameters, then click **Execute**.

### 1. Create a book — POST /books

```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "9780132350884",
  "category": "Programming",
  "price": "2500.00",
  "stock": 10
}
```

The server returns 201 Created. Remember the returned `id`.

### 2. View books — GET /books

Try the optional search parameter `clean`, or category `Programming`.
Get the single book at `/books/1` (use your returned ID).

### 3. Update book details — PATCH /books/1

```json
{
  "price": "2750.00"
}
```

Only the fields you send are updated. Stock is not directly editable here.

### 4. Restock — POST /inventory/1/adjust

```json
{
  "quantity_change": 5,
  "reason": "New supplier delivery"
}
```

The stock becomes 15. A negative quantity is used for removals or damaged items.

### 5. Record a sale — POST /sales

```json
{
  "customer_name": "Ali",
  "items": [
    {
      "book_id": 1,
      "quantity": 3
    }
  ]
}
```

The stock becomes 12 and the sale total is 8250.00 in your store's currency.
The API uses the current saved book price, not a price supplied by the client.
If any line has insufficient stock, the entire sale fails, leaving stock unchanged.

### 6. Review /dashboard and /inventory/movements

The dashboard shows count of active book records, available stock, low and
out-of-stock titles, inventory retail value, total sales and total revenue.
Inventory movements record opening stock, adjustments and sales.

### 7. Archive — DELETE /books/1

For data integrity, first adjust remaining stock to zero with a valid reason.
The DELETE endpoint then archives the book, rather than erasing historical
activity. Archived books cannot be sold or listed, and their ISBN stays reserved.

## Validation and HTTP status codes

- 200 OK: successful reads/updates
- 201 Created: new book or sale
- 204 No Content: successful book archive
- 404 Not Found: unknown/archived book, unknown sale
- 409 Conflict: duplicate ISBN, negative stock, or stock-related conflict
- 422 Unprocessable Entity: invalid or missing request data

ISBN values must be unique (case-insensitive), but ISBN check digits are not
validated in this starter project. Monetary amounts are stored as integer
hundredths to avoid floating-point rounding issues; API responses represent
decimal money as strings. The project assumes one currency configured by the
store and does not process payments.

## Run tests

Stop the server if desired, then run:

```bash
python -m unittest discover -s tests -v
```

Tests use a temporary database and do not alter your bookstore database.

## Possible next steps

- JWT authentication and admin/staff roles
- Separate customer, supplier and purchase order tables
- Returns, refunds, invoices and payment processing
- PostgreSQL and SQLAlchemy
- A responsive HTML/React management dashboard
- Reporting by date and CSV exports

This starter is a local API backend with Swagger, not an authenticated production
system or customer-facing storefront.

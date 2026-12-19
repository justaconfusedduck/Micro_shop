# Micro-Shop

A microservices-based e-commerce web app with role-based dashboards (**Buyer**, **Seller**, **Admin**), built with **8 Flask + MongoDB microservices** and a **React + Vite + Tailwind CSS** frontend.

## Architecture

| Service | Port | File | Responsibility |
| --- | --- | --- | --- |
| `user_service` | `5001` | `Backend/user_services.py` | Registration, login, JWT access/refresh cookies, optional CAPTCHA & Mailgun OTP, admin user/role management |
| `product_service` | `5002` | `Backend/product_services.py` | Product CRUD, full-text search, admin delete |
| `inventory_service` | `5003` | `Backend/inventory_services.py` | Stock lookup, atomic decrease/increase (for rollback), admin stock updates, auto-seeding |
| `cart_service` | `5004` | `Backend/cart_services.py` | Per-user shopping cart |
| `order_service` | `5005` | `Backend/order_services.py` | Order orchestration (cart → product → inventory → payment → order → clear cart with stock rollback), buyer history, seller/admin stats & analytics |
| `wishlist_service` | `5006` | `Backend/wishlist_service.py` | Per-user wishlist |
| `payment_service` | `5007` | `Backend/payment_service.py` | Mock payment gateway (simulated latency, 80% success / 20% `402` failure) |
| `review_service` | `5008` | `Backend/review_service.py` | Verified-purchase reviews, average ratings, admin moderation |

- **Frontend** (`Frontend/`): React 19, Vite, Tailwind CSS, Recharts.
  - `src/Auth.jsx` — Login, register, OTP/CAPTCHA flows, token refresh
  - `src/views/BuyerDashboard.jsx` — Storefront, search, cart, wishlist, mock checkout, orders, reviews
  - `src/views/SellerDashboard.jsx` — Product management, sales stats, product reviews
  - `src/views/AdminDashboard.jsx` — Analytics charts, user role management, products, inventory, review moderation

## Local Setup (without Docker)

### 1. Backend
```bash
python3 -m venv venv_pj
venv_pj/bin/pip install -r Backend/requirements.txt
cp Backend/.env.example Backend/.env
```
Edit `Backend/.env` and set `SECRET_KEY` and all 7 `*_DB_URI` values (a single free MongoDB Atlas connection string works for all 7 — each service selects its own DB name).

Start each service from the repo root:
```bash
venv_pj/bin/python Backend/user_services.py
venv_pj/bin/python Backend/product_services.py
venv_pj/bin/python Backend/inventory_services.py
venv_pj/bin/python Backend/cart_services.py
venv_pj/bin/python Backend/order_services.py
venv_pj/bin/python Backend/wishlist_service.py
venv_pj/bin/python Backend/payment_service.py
venv_pj/bin/python Backend/review_service.py
```

### 2. Frontend
```bash
npm --prefix Frontend install
```
Create `Frontend/.env`:
```env
VITE_API_HOST=http://127.0.0.1
VITE_CAPTCHA_ENABLED=false
```
Run the dev server:
```bash
npm --prefix Frontend run dev
```
Open `http://localhost:5173`.

## Running with Docker Compose
With `Backend/.env` configured:
```bash
docker compose -f Backend/docker-compose.yml up --build
```
`docker-compose.yml` automatically passes internal Docker hostnames (`http://product_service:5002`, etc.) to `order_service` and `review_service`.

## Deployment (Vercel + Render)

### Backend on Render
1. Push this repo to GitHub.
2. In Render, choose **New → Blueprint** and select the repo — [render.yaml](render.yaml) creates all 8 services running under `gunicorn`.
3. Fill in the prompted `SECRET_KEY`, `*_DB_URI`, and `FRONTEND_URL` values.
4. Once deployed, set the internal URLs:
   - On `micro-shop-order`: `PRODUCT_SERVICE_URL`, `INVENTORY_SERVICE_URL`, `CART_SERVICE_URL`, `PAYMENT_SERVICE_URL`
   - On `micro-shop-review`: `ORDER_SERVICE_URL`

### Frontend on Vercel
1. Import this repo in Vercel and set **Root Directory** to `Frontend`.
2. Add environment variables:
   - `VITE_CAPTCHA_ENABLED=false`
   - `VITE_USER_API`, `VITE_PRODUCT_API`, `VITE_INVENTORY_API`, `VITE_CART_API`, `VITE_ORDER_API`, `VITE_WISHLIST_API`, `VITE_REVIEW_API` (your `https://micro-shop-*.onrender.com` URLs)
3. Set `FRONTEND_URL` on all 8 Render services to your Vercel URL (for CORS).

## Notes
- `OTP_ENABLED=true` requires Mailgun credentials in `Backend/.env`.
- `COOKIE_SECURE=true` is enabled in `render.yaml` for cross-origin HTTPS cookies (`SameSite=None; Secure`); keep `false` for local HTTP.
- `cart`, `wishlist`, `inventory/decrease`, `orders/check-purchase`, and `payment/process` do not currently enforce JWT authentication — add auth before using this for production data.


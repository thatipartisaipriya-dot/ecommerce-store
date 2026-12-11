# Little Market — E-Commerce Demo

A full-stack shop demo with a product catalog, customer accounts, server-side cart, inventory-aware checkout, and order history.

## Run locally
Requires Node.js 20 or newer. From this folder run:

1. `npm.cmd install` (PowerShell on Windows; `npm install` in other terminals)
2. `npm.cmd start`
3. Open [http://localhost:3000](http://localhost:3000)
4. Create the first account. The first account becomes the store admin and can add, edit, and remove products. Later accounts are customers.

The app creates `market.db` automatically and seeds a small example catalog the first time it starts. Cart and order records persist there. Local sign-in sessions reset when the server stops.

## Features
- Browse, search, and filter products by category.
- Register, sign in, and sign out; passwords are stored as bcrypt hashes.
- Add products to a persistent cart and adjust quantities.
- Checkout creates an order, saves item snapshots, and updates stock in one database transaction.
- See your own order history and manage products from the admin account.

## API
| Method | Endpoint | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Sign in |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/auth/me` | Current account |
| GET | `/api/products` | Browse/search products |
| POST / PUT / DELETE | `/api/products` or `/api/products/:id` | Admin product management |
| GET | `/api/cart` | View your cart |
| POST | `/api/cart/items` | Add a cart item |
| PUT / DELETE | `/api/cart/items/:productId` | Update/remove cart item |
| GET / POST | `/api/orders` | List your orders / check out |

This is a learning demo. Before public deployment, set a strong `SESSION_SECRET`, use HTTPS, configure persistent production sessions, and review security, payment, tax, and privacy requirements. No payment card information is collected.

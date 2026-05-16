# ShopHub – Full-Stack eCommerce Application
**DevelopersHub Corporation – Full-Stack Development Internship**

A complete eCommerce web application built with React, Node.js, Express, and MongoDB.

## Live Features
- Browse & search products by name or category
- Product detail pages with quantity selector
- Shopping cart (guest + logged-in users)
- User authentication (Register / Login) with JWT
- Admin panel: Add, edit, delete products + seed sample data
- Fully responsive for desktop and mobile

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React.js, React Router v6, Axios, CSS3 |
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT (JSON Web Tokens) + bcryptjs |
| Deployment | Render (backend) + Vercel (frontend) |

## Project Structure
```
ecommerce-fullstack-design/
├── backend/
│   ├── models/         # Product.js, User.js
│   ├── routes/         # products, auth, cart, admin
│   ├── middleware/     # auth.js (JWT + role check)
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/ # Navbar, Footer, ProductCard
│       ├── context/    # AuthContext, CartContext
│       ├── pages/      # Home, Products, Detail, Cart, Login, Register, Admin
│       ├── App.js
│       └── index.css
└── README.md
```

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/ecommerce-fullstack-design.git
cd ecommerce-fullstack-design
```

### 2. Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env — set MONGO_URI and JWT_SECRET
npm run dev
```
Backend runs on: `http://localhost:5000`

### 3. Frontend Setup
```bash
cd frontend
npm install
npm start
```
Frontend runs on: `http://localhost:3000`

### 4. Seed Sample Products
After both servers are running, register an admin user then call:
```
POST http://localhost:5000/api/admin/seed
Authorization: Bearer <your-admin-token>
```
Or use the "Seed Sample Data" button in the Admin Panel.

### 5. Create Admin User
In MongoDB, find your user document and manually set `role: "admin"`, or register with:
```json
{ "name": "Admin", "email": "admin@shop.com", "password": "admin123" }
```
Then in MongoDB Compass update `role` to `"admin"`.

## API Endpoints

### Auth
| Method | Route | Description |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login + get token |
| GET  | /api/auth/me | Get current user |

### Products
| Method | Route | Description |
|---|---|---|
| GET | /api/products | All products (search, filter) |
| GET | /api/products/:id | Single product |

### Cart (requires login)
| Method | Route | Description |
|---|---|---|
| GET | /api/cart | Get user cart |
| POST | /api/cart | Add item |
| PUT | /api/cart/:productId | Update quantity |
| DELETE | /api/cart/:productId | Remove item |
| DELETE | /api/cart | Clear cart |

### Admin (requires admin role)
| Method | Route | Description |
|---|---|---|
| GET | /api/admin/products | All products |
| POST | /api/admin/products | Create product |
| PUT | /api/admin/products/:id | Update product |
| DELETE | /api/admin/products/:id | Delete product |
| POST | /api/admin/seed | Seed 12 sample products |

## Deployment

### Backend on Render
1. Push code to GitHub
2. Create new Web Service on Render
3. Set environment variables: `MONGO_URI`, `JWT_SECRET`, `NODE_ENV=production`
4. Build command: `npm install` | Start command: `npm start`

### Frontend on Vercel
1. Import GitHub repo on Vercel
2. Set `REACT_APP_API_URL` to your Render backend URL
3. Deploy

---
*Built for DevelopersHub Corporation Full-Stack Internship | June 2026*

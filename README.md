# ShopEase - E-Commerce Platform
---

## Tech Stack
- **Backend:** Node.js + Express.js
- **Templating:** EJS
- **Database:** In-memory (no setup required)
- **CI/CD:** Jenkins + SonarQube + Nexus + Ansible
- **Server:** Ubuntu 22.04 + IIS

---

## Quick Start (Local)

```bash
cd app
npm install
npm start
```

Open: http://localhost:3000

**Admin Login:** `admin` / `admin123`

---

## Features
- 17 Indian brand products across 7 categories
- Product search and category filter
- Shopping cart (session-based)
- Checkout and order placement
- Order tracking by email
- Admin panel: product CRUD, order management, status updates

---

## DevOps Pipeline

```
Git Push → Jenkins → npm install → Jest Tests
        → SonarQube Analysis → Quality Gate
        → Package ZIP → Nexus Upload
        → Ansible Deploy → PM2 on Ubuntu Server
        → App live at localhost:3000
```

---

## Project Structure

```
shopease-node/
├── app/
│   ├── server.js              ← Entry point
│   ├── package.json
│   ├── models/db.js           ← In-memory database
│   ├── routes/
│   │   ├── shop.js            ← Storefront routes
│   │   ├── admin.js           ← Admin routes
│   │   └── auth.js            ← Login/logout
│   ├── middleware/auth.js     ← Admin auth middleware
│   ├── views/                 ← EJS templates
│   ├── public/css/style.css   ← Stylesheet
│   └── tests/db.test.js       ← Jest unit tests
├── jenkins/Jenkinsfile
├── ansible/
│   ├── setup.yml
│   ├── deploy.yml
│   └── inventory/hosts.ini
└── sonarqube/sonar-project.properties
```

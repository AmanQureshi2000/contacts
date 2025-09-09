# 📇 Contacts REST API (Node.js + Express + PostgreSQL)

A simple **REST API** for managing contacts using **Node.js**, **Express**, and **PostgreSQL** with the `pg` package.

---

## 🚀 Features
- Create, Read, Update, Delete (CRUD) contacts  
- PostgreSQL database connection using `pg`  
- Environment variables for secure DB credentials (`.env`)  
- Clean project structure (Routes + Controllers)  

---

## 📂 Project Structure
```
contacts-api/
│── index.js               # Entry point
│── db.js                  # Database connection
│── routes/
│    └── contacts.js       # Routes for contacts
│── controllers/
│    └── contactsController.js  # Business logic
│── .env                   # Environment variables
│── package.json
│── README.md
```

---

## 🛠️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/contacts-api.git
cd contacts-api
```

### 2. Install dependencies
```bash
npm install
```

### 3. Setup environment variables  
Create a `.env` file in the root:

```env
DB_USER=your_db_user
DB_HOST=your_db_host
DB_NAME=your_db_name
DB_PASSWORD=your_db_password
DB_PORT=5432
```

### 4. Create PostgreSQL database & table
```sql
CREATE DATABASE contacts_db;

\c contacts_db;

CREATE TABLE contacts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    phone VARCHAR(15),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Run the server
```bash
node index.js
```

Server runs at:  
LOCAL: `http://localhost:3000`
PRODUCTION : `https://contacts-7qmp.onrender.com/contacts`
---

## 📌 API Endpoints

### Get all contacts
```http
GET /contacts
```

### Get a contact by ID
```http
GET /contacts/:id
```

### Create a new contact
```http
POST /contacts
Content-Type: application/json

{
  "name": "Aman Qureshi",
  "email": "aman@example.com",
  "phone": "9876543210"
}
```

### Update a contact
```http
PUT /contacts/:id
Content-Type: application/json

{
  "name": "Updated Name",
  "email": "updated@example.com",
  "phone": "1234567890"
}
```

### Delete a contact
```http
DELETE /contacts/:id
```

---

## 🔗 Example with `curl`

```bash
# Create a contact
curl -X POST http://localhost:3000/contacts \\
-H "Content-Type: application/json" \\
-d '{"name":"Aman Qureshi","email":"aman@example.com","phone":"9876543210"}'

# Get all contacts
curl http://localhost:3000/contacts

# Get one contact
curl http://localhost:3000/contacts/1

# Update contact
curl -X PUT http://localhost:3000/contacts/1 \\
-H "Content-Type: application/json" \\
-d '{"name":"Updated Name","email":"updated@example.com","phone":"1234567890"}'

# Delete contact
curl -X DELETE http://localhost:3000/contacts/1
```

---

## 🧰 Tools & Tech
- [Node.js](https://nodejs.org/)  
- [Express.js](https://expressjs.com/)  
- [PostgreSQL](https://www.postgresql.org/)  
- [pg](https://www.npmjs.com/package/pg)  
- [dotenv](https://www.npmjs.com/package/dotenv)  

---

## 📜 License
MIT License © 2025  

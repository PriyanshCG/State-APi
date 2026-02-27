# State Statistics Management API

A complete REST API built using **Node.js** and **Express.js** to manage statistical data of Indian states using an **in-memory JSON array**.

This project demonstrates full REST implementation including:

* GET
* POST
* PUT
* PATCH
* DELETE

No database is used. All operations modify the in-memory array dynamically.

---

## 🚀 Features

* Full REST API implementation
* Dynamic route handling
* Proper HTTP status codes
* Difference between PUT and PATCH
* Resource deletion logic
* Express middleware usage (CORS + JSON parsing)

---

## 📁 Project Structure

```
state-api
│── index.js
│── package.json
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```
git clone <your-repo-link>
cd state-api
```

### 2️⃣ Install Dependencies

```
npm install
```

### 3️⃣ Run Server

Development mode:

```
npm run dev
```

OR

```
node index.js
```

Server will start at:

```
http://localhost:3000
```

---

## 📊 Data Structure

Each state follows this format:

```json
{
  "id": 1,
  "name": "Gujarat",
  "population": 63872399,
  "literacyRate": 78.03,
  "annualBudget": 243965,
  "gdp": 21000000
}
```

---

## 📌 API Endpoints

Base URL:

```
http://localhost:3000
```

---

# 🟢 GET Routes

## 1. Get All States

```
GET /states
```

Returns list of all states.

Status: **200 OK**

---

## 2. Get State By ID

```
GET /states/:id
```

Example:

```
GET /states/3
```

Status:

* 200 → Found
* 404 → State not found

---

## 3. Get State With Highest GDP

```
GET /states/highest-gdp
```

Returns one state having maximum GDP.

Status: **200 OK**

---

# 🔵 POST Route

## 4. Create New State

```
POST /states
```

Body:

```json
{
  "name": "New State",
  "population": 1000000,
  "literacyRate": 75,
  "annualBudget": 50000,
  "gdp": 2000000
}
```

Status: **201 Created**

---

# 🟠 PUT Routes

PUT replaces data completely.

---

## 5. Replace Entire State

```
PUT /states/:id
```

Status:

* 200 → Updated
* 404 → Not found

---

## 6. Update Budget

```
PUT /states/:id/budget
```

Body:

```json
{
  "annualBudget": 250000
}
```

---

## 7. Update Population

```
PUT /states/:id/population
```

Body:

```json
{
  "population": 5000000
}
```

---

# 🟡 PATCH Routes

PATCH partially updates data.

---

## 8. Update Literacy Rate

```
PATCH /states/:id/literacy
```

---

## 9. Update GDP

```
PATCH /states/:id/gdp
```

---

## 10. Update Any Fields

```
PATCH /states/:id
```

Example:

```json
{
  "annualBudget": 300000
}
```

---

# 🔴 DELETE Routes

---

## 11. Delete By ID

```
DELETE /states/:id
```

Status:

* 200 → Deleted
* 404 → Not found

---

## 12. Delete By Name

```
DELETE /states/name/:stateName
```

Example:

```
DELETE /states/name/Gujarat
```

---

## 13. Delete Low Literacy States

```
DELETE /states/low-literacy/:percentage
```

Example:

```
DELETE /states/low-literacy/70
```

Response:

```json
{
  "deletedCount": 2
}
```

---

## 🧪 Testing

Use **Postman** to test all routes except GET routes which can be tested in browser.

---

## 🛠️ Technologies Used

* Node.js
* Express.js
* CORS
* Nodemon

---

## 📌 HTTP Status Codes Used

| Code | Meaning    |
| ---- | ---------- |
| 200  | Success    |
| 201  | Created    |
| 204  | No Content |
| 404  | Not Found  |

---

## 👨‍💻 Author

Priyansh Patel

---

## 📜 License

This project is for educational purposes.


## postman documantation
https://documenter.getpostman.com/view/50839212/2sBXcHhyfM
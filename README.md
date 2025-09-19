# 🦠 Covid-19 India Portal

A RESTful API built with **Node.js**, **Express.js**, and **SQLite** to manage Covid-19 statistics across states and districts in India.  
This project includes **🔐 JWT authentication** for secure access and provides endpoints to perform CRUD operations on the `state` and `district` tables.

---

# 📌 Tech Stack

- ⚡ **Node.js**  
- 🚀 **Express.js**  
- 🗄️ **SQLite**  
- 🔑 **JWT Authentication**

---

## 📂 Project Structure

- 🗃️ **Database**: `covid19IndiaPortal.db`  
  - Tables: `state`, `district`, `user`  

- 💻 **Server**: `app.js`  
  - Exposes API endpoints to interact with the database  

---

## 🗄️ Database Schema

### **📍 State Table**

| Column      | Type    |
|-------------|---------|
| state_id    | INTEGER |
| state_name  | TEXT    |
| population  | INTEGER |

### **🏙️ District Table**

| Column        | Type    |
|---------------|---------|
| district_id   | INTEGER |
| district_name | TEXT    |
| state_id      | INTEGER |
| cases         | INTEGER |
| cured         | INTEGER |
| active        | INTEGER |
| deaths        | INTEGER |

---

## 🔑 Authentication

Authentication is handled using **JWT (JSON Web Tokens)**.  
- A user must first log in using valid credentials to receive a token.  
- This token must be passed in the **Authorization header** for subsequent requests.  

### ⚠️ Error Handling

- ❌ Missing or invalid token:  
  - Status Code: `401`  
  - Response: `"Invalid JWT Token"`

#### ✅ Sample Valid User Credentials

```json
{
  "username": "christopher_phillips",
  "password": "christy@123"
}
```

---

## 🚀 API Endpoints

### 🔹 API 1: Login

- **Path**: `/login/`  
- **Method**: `POST`

**Request**
```json
{
  "username": "christopher_phillips",
  "password": "christy@123"
}
```

**Responses**

- Invalid User → `400` → `"Invalid user"`  
- Invalid Password → `400` → `"Invalid password"`  
- Success → Returns JWT Token  

```json
{
  "jwtToken": "ak2284ns8Di32......"
}
```

---

### 🔹 API 2: Get All States

- **Path**: `/states/`  
- **Method**: `GET`

**Response**
```json
[
  {
    "stateId": 1,
    "stateName": "Andaman and Nicobar Islands",
    "population": 380581
  }
]
```

---

### 🔹 API 3: Get State by ID

- **Path**: `/states/:stateId/`  
- **Method**: `GET`

**Response**
```json
{
  "stateId": 8,
  "stateName": "Delhi",
  "population": 16787941
}
```

---

### 🔹 API 4: Add a District

- **Path**: `/districts/`  
- **Method**: `POST`

**Request**
```json
{
  "districtName": "Bagalkot",
  "stateId": 3,
  "cases": 2323,
  "cured": 2000,
  "active": 315,
  "deaths": 8
}
```

**Response**
```
District Successfully Added
```

---

### 🔹 API 5: Get District by ID

- **Path**: `/districts/:districtId/`  
- **Method**: `GET`

**Response**
```json
{
  "districtId": 322,
  "districtName": "Palakkad",
  "stateId": 17,
  "cases": 61558,
  "cured": 59276,
  "active": 2095,
  "deaths": 177
}
```

---

### 🔹 API 6: Delete District

- **Path**: `/districts/:districtId/`  
- **Method**: `DELETE`

**Response**
```
District Removed
```

---

### 🔹 API 7: Update District

- **Path**: `/districts/:districtId/`  
- **Method**: `PUT`

**Request**
```json
{
  "districtName": "Nadia",
  "stateId": 3,
  "cases": 9628,
  "cured": 6524,
  "active": 3000,
  "deaths": 104
}
```

**Response**
```
District Details Updated
```

---

### 🔹 API 8: Get State Statistics

- **Path**: `/states/:stateId/stats/`  
- **Method**: `GET`

**Response**
```json
{
  "totalCases": 724355,
  "totalCured": 615324,
  "totalActive": 99254,
  "totalDeaths": 9777
}
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/nethajisaineeraj/Social-Media-Backend-API.git
cd twitter-clone-backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the server**
```bash
node app.js
```

4. **Server will run on**
```bash
http://localhost:3000
```

---

## 🧑‍💻 Author  

**👤 Sai Neeraj Mahanthi**  

- GitHub: [nethajisaineeraj](https://github.com/nethajisaineeraj)

# 🔐 FastAPI JWT Authentication API

<p align="center">

<img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />

<img src="https://img.shields.io/badge/FastAPI-0.100%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white" />

<img src="https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />

<img src="https://img.shields.io/badge/JWT-Authentication-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />

<img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />

<img src="https://img.shields.io/badge/uv-Package_Manager-6C47FF?style=for-the-badge" />

</p>

<h2 align="center">🚀 Secure User Registration & Login API</h2>

<p align="center">
A complete authentication backend built with
<b>FastAPI + SQLAlchemy + SQLite + JWT + Argon2</b>.
</p>

---

## 🌟 Project Overview

This project demonstrates how to build a secure authentication system using **FastAPI**.

Users can:

🔹 Create an account
🔹 Store users in a database
🔹 Securely hash passwords
🔹 Login using username and password
🔹 Receive a JWT access token
🔹 Access protected API endpoints
🔹 Validate JWT tokens
🔹 Retrieve authenticated user information

The application is designed to be simple enough for learning while following a real backend authentication flow.

---

## 🧰 Technologies Used

| Technology       | Purpose                        |
| ---------------- | ------------------------------ |
| 🐍 Python        | Programming language           |
| ⚡ FastAPI        | REST API framework             |
| 🗄️ SQLAlchemy   | Database ORM                   |
| 🪶 SQLite        | Database                       |
| 🔐 JWT           | Authentication                 |
| 🛡️ Argon2       | Password hashing               |
| 📦 uv            | Python package/project manager |
| 🚀 Uvicorn       | ASGI server                    |
| 📄 python-dotenv | Environment variables          |

---

## 📁 Project Structure

```text
fastapi_jwt/
│
├── 📁 .venv/
│
├── 🔐 .env
│
├── 🐍 main.py
│
├── 🗄️ users.db
│
├── 📄 pyproject.toml
│
├── 🔒 uv.lock
│
└── 📘 README.md
```

---

# ⚡ Installation & Setup

## 1️⃣ Create the Project

Open PowerShell:

```powershell
cd C:

mkdir fastapi_jwt

cd fastapi_jwt
```

Initialize the project:

```powershell
uv init
```

---

## 2️⃣ Install Dependencies

Run:

```powershell
uv add fastapi
```

```powershell
uv add uvicorn
```

```powershell
uv add sqlalchemy
```

```powershell
uv add python-jose
```

```powershell
uv add "pwdlib[argon2]"
```

```powershell
uv add python-multipart
```

```powershell
uv add python-dotenv
```

---

# 🔑 Environment Configuration

Create a `.env` file:

```powershell
New-Item .env
```

Open it:

```powershell
code .env
```

Add:

```env
SECRET_KEY=your-super-secret-jwt-key-change-this
```

⚠️ **Never commit your real `.env` file to GitHub.**

Add `.env` to `.gitignore`:

```text
.env
.venv/
__pycache__/
*.pyc
users.db
```

---

# 🧠 Authentication Architecture

```text
                    👤 USER
                       │
                       ▼
              ┌─────────────────┐
              │    REGISTER     │
              │ username        │
              │ email           │
              │ password        │
              └────────┬────────┘
                       │
                       ▼
              🔐 Argon2 Hashing
                       │
                       ▼
              ┌─────────────────┐
              │   SQLite DB     │
              │    users.db     │
              └─────────────────┘


                    👤 USER
                       │
                       ▼
              ┌─────────────────┐
              │      LOGIN      │
              │ username        │
              │ password        │
              └────────┬────────┘
                       │
                       ▼
              🔍 Verify Password
                       │
                       ▼
              ┌─────────────────┐
              │   Create JWT    │
              │     Token       │
              └────────┬────────┘
                       │
                       ▼
                🎟️ ACCESS TOKEN
                       │
                       ▼
              ┌─────────────────┐
              │ Protected API   │
              │     /me         │
              └────────┬────────┘
                       │
                       ▼
                👤 USER DATA
```

---

# 🛠️ Run the Application

Start FastAPI using `uv`:

```powershell
uv run uvicorn main:app --reload
```

Expected output:

```text
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
```

🎉 Your API is now running!

---

# 🌐 API Documentation

FastAPI automatically generates interactive documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

You can test:

```text
POST /register
POST /login
GET  /me
GET  /
```

---

# 🔵 API Endpoints

## 🏠 GET `/`

Checks whether the API is running.

### Request

```http
GET /
```

### Response

```json
{
  "message": "JWT Authentication API is running"
}
```

---

# 🟢 POST `/register`

Creates a new user.

### Request

```text
POST /register
```

Example:

```text
username = samba
email = samba@gmail.com
password = password123
```

### Response

```json
{
  "message": "User registered successfully",
  "username": "samba",
  "email": "samba@gmail.com"
}
```

The password is securely hashed before being stored.

---

# 🟡 POST `/login`

Authenticates an existing user.

### Request

```text
POST /login
```

Example:

```text
username = samba
password = password123
```

### Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

🎟️ The `access_token` is the JWT token.

---

# 🔴 GET `/me`

This is a **protected endpoint**.

A valid JWT token is required.

### Request

```http
GET /me
Authorization: Bearer <JWT_TOKEN>
```

### Response

```json
{
  "id": 1,
  "username": "samba",
  "email": "samba@gmail.com"
}
```

---

# 💻 Test Everything from Terminal

You don't need Swagger to test the application.

Open a second PowerShell terminal.

## ✅ 1. Test Server

```powershell
curl.exe http://127.0.0.1:8000/
```

Expected:

```json
{
  "message": "JWT Authentication API is running"
}
```

---

## ✅ 2. Register User

```powershell
curl.exe -X POST "http://127.0.0.1:8000/register?username=samba&email=samba@gmail.com&password=password123"
```

Expected:

```json
{
  "message": "User registered successfully",
  "username": "samba",
  "email": "samba@gmail.com"
}
```

---

## ✅ 3. Login

```powershell
curl.exe -X POST "http://127.0.0.1:8000/login" -H "Content-Type: application/x-www-form-urlencoded" -d "username=samba&password=password123"
```

You will receive:

```json
{
  "access_token": "YOUR_JWT_TOKEN",
  "token_type": "bearer"
}
```

---

## ✅ 4. Access Protected Endpoint

Replace `YOUR_JWT_TOKEN` with the token received from login:

```powershell
curl.exe http://127.0.0.1:8000/me -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

Expected:

```json
{
  "id": 1,
  "username": "samba",
  "email": "samba@gmail.com"
}
```

---

# 🧪 Test Invalid Authentication

Try:

```powershell
curl.exe http://127.0.0.1:8000/me
```

Expected:

```json
{
  "detail": "Not authenticated"
}
```

This confirms that `/me` is protected.

---

# 🔐 Password Security

Passwords are **never stored as plain text**.

For example, the user enters:

```text
password123
```

The application converts it into a secure hash similar to:

```text
$argon2id$v=19$m=65536,t=3,p=4$...
```

The database stores the hash instead of:

```text
password123
```

During login:

```text
Password
   │
   ▼
Argon2 Verification
   │
   ├── ❌ Invalid → 401 Unauthorized
   │
   └── ✅ Valid
          │
          ▼
       Create JWT
```

---

# 🎟️ JWT Authentication Flow

```text
👤 User
   │
   │ username + password
   ▼
🔑 /login
   │
   ▼
🔍 Verify Password
   │
   ▼
🎟️ Generate JWT
   │
   ▼
📱 Client receives token
   │
   │ Authorization: Bearer TOKEN
   ▼
🔒 Protected Endpoint
   │
   ▼
🔍 Validate JWT
   │
   ▼
👤 Return User
```

---

# 🗄️ Database

The application uses:

```text
SQLite
```

Database:

```text
users.db
```

Table:

```text
users
```

Columns:

```text
id
username
email
hashed_password
```

Example:

```text
┌────┬──────────┬───────────────────┬────────────────────┐
│ ID │ Username │ Email             │ Password           │
├────┼──────────┼───────────────────┼────────────────────┤
│ 1  │ samba    │ samba@gmail.com   │ Argon2 Hash        │
└────┴──────────┴───────────────────┴────────────────────┘
```

---

# 🧩 Important Components

### ⚡ FastAPI

Handles HTTP requests and API endpoints.

### 🗄️ SQLAlchemy

Provides ORM functionality for communicating with SQLite.

### 🔐 Argon2

Securely hashes and verifies passwords.

### 🎟️ JWT

Creates authentication tokens after successful login.

### 🚀 Uvicorn

Runs the FastAPI application.

### 📦 uv

Manages the Python environment and dependencies.

---

# 🧑‍💻 Useful `uv` Commands

Create a project:

```powershell
uv init
```

Install FastAPI:

```powershell
uv add fastapi
```

Install Uvicorn:

```powershell
uv add uvicorn
```

Install SQLAlchemy:

```powershell
uv add sqlalchemy
```

Install JWT:

```powershell
uv add python-jose
```

Install password hashing:

```powershell
uv add "pwdlib[argon2]"
```

Run Python:

```powershell
uv run python main.py
```

Run FastAPI:

```powershell
uv run uvicorn main:app --reload
```

Check installed packages:

```powershell
uv pip list
```

---

# 📊 Project Features

| Feature                  | Status |
| ------------------------ | :----: |
| 👤 User Registration     |    ✅   |
| 🔑 User Login            |    ✅   |
| 🔐 Password Hashing      |    ✅   |
| 🎟️ JWT Authentication   |    ✅   |
| 🗄️ SQLite Database      |    ✅   |
| 🧩 SQLAlchemy ORM        |    ✅   |
| 🛡️ Protected Routes     |    ✅   |
| 📖 Swagger Documentation |    ✅   |
| 💻 Terminal Testing      |    ✅   |
| 📦 uv Package Management |    ✅   |

---



---

# 🎯 Learning Outcomes

After completing this project, you will understand:

✅ FastAPI project creation
✅ REST API development
✅ SQLAlchemy ORM
✅ SQLite database integration
✅ Secure password hashing
✅ JWT token generation
✅ JWT token validation
✅ Protected API routes
✅ OAuth2 password authentication
✅ API testing using terminal
✅ Swagger API documentation
✅ Python dependency management using `uv`

---

# 🏁 Quick Start

```powershell
cd C:\

uv sync

uv run uvicorn main:app --reload
```

Then open:

```text
http://127.0.0.1:8000/docs
```

Or test directly:

```powershell
curl.exe http://127.0.0.1:8000/
```

---

<h2 align="center">🔐 FastAPI + SQLAlchemy + JWT</h2>

<p align="center">
<b>Secure Authentication • Database • Password Hashing • JWT</b>
</p>



# 🏍️ Motorcycle API - CRUD Documentation

This wiki provides documentation on how to use the Motorcycle API built with PHP and MongoDB.

---

## 📦 Base URL



---

## 🔧 Endpoints Overview

| Method | Endpoint       | Description             |
|--------|----------------|-------------------------|
| POST   | create.php     | Create a motorcycle     |
| GET    | read.php       | Read all motorcycles    |
| PUT    | update.php     | Update a motorcycle     |
| DELETE | delete.php     | Delete a motorcycle     |

---

## 1. 🔨 Create Motorcycle

**Endpoint:** `/create.php`  
**Method:** `POST`  
**Headers:** `Content-Type: application/json`

### Request Body

```json
{
  "brand": "Yamaha",
  "model": "MT-15",
  "year": 2023,
  "engine_size": "155cc"
}

## 2. 🔨 Edit Motorcycle

**Endpoint:** `/edit.php`  
**Method:** `POST`  
**Headers:** `Content-Type: application/json`

### Request Body

```json
{
  "brand": "Yamaha",
  "model": "MT-15",
  "year": 2023,
  "engine_size": "155cc"
}



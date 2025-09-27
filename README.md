# Token Auth API — Postman Test Guide

A minimal guide to install, run, and test this JWT-based auth API using Postman.

## Requirements
- Node.js and npm installed
- MongoDB running locally at: `mongodb://127.0.0.1:27017/tokenAuthApp`

## Install
```cmd
npm install
```

## Start the server
```cmd
node app.js
```
Server runs at: `http://localhost:3000`

## Base URL
`http://localhost:3000/api/auth`

## Endpoints

### 1) Register
- Method: POST
- URL: `/register`
- Body (raw JSON):
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "secret123"
}
```
- Success response (200):
```json
{ "message": "User registered successfully!" }
```
- Notes:
  - `username` and `email` must be unique.
  - If duplicates or validation errors occur, you may see a 500 error.
![alt text](<img/Screenshot 2025-09-27 150702.png>)
### 2) Login
- Method: POST
- URL: `/login`
- Body (raw JSON):
```json
{
  "email": "john@example.com",
  "password": "secret123"
}
```
- Success response (200):
```json
{ "token": "<JWT_TOKEN>" }

```
![alt text](<img/Screenshot 2025-09-27 150746.png>)
- Notes:
  - If the email does not exist or the password is wrong, you will get a 400 error.

### 3) Get Profile (Protected)
- Method: GET
- URL: `/profile`
- Headers:
  - `Authorization: Bearer <JWT_TOKEN>` (use the token returned from Login)
- Success response (200): example
![alt text](<img/Screenshot 2025-09-27 151200.png>)
```json
{
  "_id": "665f0d8f9f1a1a0012345678",
  "username": "johndoe",
  "email": "john@example.com",
  "__v": 0
}
```
- Notes:
  - If the token is missing, you will get 401.
  ![alt text](<img/Screenshot 2025-09-27 151120.png>)
  - If the token is invalid/expired, you will get 400.

## How to test with Postman (simple)
1. Start MongoDB and the Node server.
2. In Postman, create a new request:
   - Register: POST `http://localhost:3000/api/auth/register` with the Register JSON body.
   - On success, you should see the success message.
3. Create another request:
   - Login: POST `http://localhost:3000/api/auth/login` with the Login JSON body.
   - Copy the `token` value from the response.
4. Create a third request:
   - Profile: GET `http://localhost:3000/api/auth/profile`.
   - Add header `Authorization` with value `Bearer <paste-token-here>`.
   - Send and verify you get user info (without password).

## Troubleshooting
- If the server does not start, ensure MongoDB is running and port 3000 is free.
- If registration fails due to duplicates, try a different `username` and `email` or clear the `tokenAuthApp` database.
- The JWT secret and DB URL are hardcoded for local testing in the code. Do not use these defaults in production.

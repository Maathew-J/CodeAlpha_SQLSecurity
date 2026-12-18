# CodeAlpha SQL Security System

## Project Overview
A web-based SQL Security System built using Node.js, Express.js and PostgreSQL. It provides secure user authentication and protected API access.

## Features
- User Registration
- User Login
- Password Hashing using bcrypt
- JWT-based Authentication
- Protected User Profile API
- PostgreSQL Database Integration
- Environment Variable Configuration

## Technologies Used
- Node.js
- Express.js
- PostgreSQL
- JavaScript
- bcrypt
- JSON Web Token (JWT)
- Postman

## Project Structure
- config/
- controllers/
- middleware/
- public/
- routes/
- utils/
- server.js

## Installation

1. Clone the repository.
2. Install dependencies:

`npm install`

3. Configure your `.env` file.
4. Start the server:

`npm run dev`

## API Testing
APIs were tested using Postman, including registration, login and protected profile access.

## Security
Passwords are hashed before storage. JWT authentication protects private routes.

## Author
Maathew Caleb J

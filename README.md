# Node Express EJS CRUD Blog

A simple **Blog CRUD application** built using **Node.js, Express, MongoDB, and EJS**.  
This project demonstrates a **RESTful routing pattern** for creating, reading, updating, and deleting blog posts.

---

## Features

- Create blog posts
- View all blog posts
- View a single blog post
- Edit blog posts
- Delete blog posts
- RESTful routes
- MongoDB database integration
- Input sanitization
- Method override for PUT and DELETE requests

---

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- EJS Template Engine
- Body-parser
- Method-override
- Express-sanitizer

---


## Installation

### 1. Clone Repository

```bash
git clone https://github.com/username/node-express-ejs-crud.git
cd node-express-ejs-crud
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run MongoDB

If using **local MongoDB**

```bash
mongod
```

Or using **Docker**

```bash
docker compose up
```

### 4. Run Application

```bash
node app.js
```

Open browser:

```
http://localhost:3000
```

---

## Database Connection

The application connects to MongoDB using:

```javascript
mongodb://mongo1:27017/blogDB
```

Make sure MongoDB is running before starting the application.

---

## RESTful Routes

| Method | Route | Description |
|------|------|-------------|
| GET | / | Redirect to blogs |
| GET | /blogs | Show all blogs |
| GET | /blogs/new | Show form to create blog |
| POST | /blogs | Create new blog |
| GET | /blogs/:id | Show single blog |
| GET | /blogs/:id/edit | Show edit form |
| PUT | /blogs/:id | Update blog |
| DELETE | /blogs/:id | Delete blog |

---

## Blog Schema

```javascript
title: String
image: String
body: String
created: Date
```

---

## Security

The application uses:

```
express-sanitizer
```

to prevent **XSS attacks** by sanitizing user input.

---

## Run With Docker (Optional)

```bash
docker compose up --build
```

---

## Author

Ghifar

---

## License

This project is for learning purposes.
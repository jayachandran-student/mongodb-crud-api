# 🧩 MongoDB CRUD API with Express & Mongoose

A fully functional backend API built using **Node.js**, **Express.js**, and **MongoDB (Mongoose)**.  
This project supports full CRUD operations with built-in validation and global error handling.

---

## 🚀 Live Demo (Optional)

You can deploy this project easily on **Render**.  
Example URL:  
https://your-mongodb-crud-api.onrender.com

yaml
Copy code

---

## ⚙️ Tech Stack

- **Node.js** – runtime environment
- **Express.js** – backend framework
- **MongoDB Atlas** – cloud database
- **Mongoose** – ODM for MongoDB
- **dotenv** – manage environment variables
- **Postman** – API testing

---

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/jayachandran-student/mongodb-crud-api.git
   cd mongodb-crud-api
   Install dependencies:
   ```

bash
Copy code
npm install
Create .env file:

env
Copy code
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/usersdb
PORT=4000
Start server:

bash
Copy code
npm run dev
Server runs on → http://localhost:4000

🧠 API Endpoints
Method Endpoint Description
POST /users Create a new user
GET /users Get all users
PUT /users/:id Update a user
DELETE /users/:id Delete a user

🧪 Example Requests
➕ Create User
bash
Copy code
POST /users
{
"name": "Jay",
"email": "jay@example.com"
}
🧾 Response
json
Copy code
{
"success": true,
"data": {
"\_id": "664f7b3c1234567890abcd12",
"name": "Jay",
"email": "jay@example.com"
}
}
⚠️ Validation & Error Handling
Empty fields or invalid emails return:

json
Copy code
{
"success": false,
"errors": ["Name is required", "Please enter a valid email address"]
}
Duplicate emails return:

json
Copy code
{
"success": false,
"message": "Duplicate field value entered"
}
🧰 Folder Structure
pgsql
Copy code
mongodb-crud-api/
├── index.js
├── models/
│ └── User.js
├── .env
├── package.json
└── README.md
🌱 Future Improvements
Add JWT authentication

Connect to a React frontend

Deploy on Render & Netlify

👨‍💻 Author
Jayachandran K
Full Stack Developer | MERN | AWS Cloud
📧 jayachandran.k30@gmail.com

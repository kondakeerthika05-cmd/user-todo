# user-todo
1) Supabase Database Schema (IMPORTANT)
✅ Users Table

Run in Supabase SQL Editor:

create table if not exists users (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  email text not null unique,
  password text not null,
  created_at timestamp default now()
);

✅ Todos Table (with Foreign key + CASCADE)
create table if not exists todos (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text,
  is_completed boolean default false,
  user_id uuid not null,
  created_at timestamp default now(),

  constraint fk_user
    foreign key (user_id)
    references users(id)
    on delete cascade
);


✅ Cascade delete is now enforced at DB level.

✅ 2) Project Structure
user-todo-backend/
│── src/
│   ├── config/
│   │    └── supabaseClient.js
│   ├── controllers/
│   │    ├── userController.js
│   │    └── todoController.js
│   ├── routes/
│   │    ├── userRoutes.js
│   │    └── todoRoutes.js
│   ├── validations/
│   │    ├── userValidation.js
│   │    └── todoValidation.js
│   └── server.js
│── .env
│── package.json

✅ 3) Install Dependencies
npm init -y
npm install express dotenv @supabase/supabase-js bcrypt
npm install nodemon --save-dev


package.json script:

"scripts": {
  "start": "node src/server.js",
  "dev": "nodemon src/server.js"
}

✅ 4) Environment Variables (.env)
PORT=5000
SUPABASE_URL=YOUR_SUPABASE_URL
SUPABASE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY


⚠️ Use SERVICE_ROLE_KEY for backend.

✅ 5) Supabase Client (src/config/supabaseClient.js)
const { createClient } = require("@supabase/supabase-js");
require("dotenv").config();

const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_KEY);

module.exports = supabase;

✅ 6) Validations
src/validations/userValidation.js
const validateSignup = ({ name, email, password }) => {
  if (!name || !email || !password) {
    return "Name, Email, and Password are required";
  }
  if (!email.includes("@")) {
    return "Invalid email format";
  }
  if (password.length < 6) {
    return "Password must be at least 6 characters";
  }
  return null;
};

module.exports = { validateSignup };

src/validations/todoValidation.js
const validateCreateTodo = ({ title, userId }) => {
  if (!title || !userId) return "Title and userId are required";
  return null;
};

module.exports = { validateCreateTodo };

✅ 7) User Controller (Signup + Delete user)
src/controllers/userController.js
const supabase = require("../config/supabaseClient");
const bcrypt = require("bcrypt");
const { validateSignup } = require("../validations/userValidation");

exports.signupUser = async (req, res) => {
  try {
    const errorMsg = validateSignup(req.body);
    if (errorMsg) return res.status(400).json({ success: false, message: errorMsg });

    const { name, email, password } = req.body;

    // check duplicate email
    const { data: existingUser } = await supabase
      .from("users")
      .select("id")
      .eq("email", email)
      .single();

    if (existingUser) {
      return res.status(409).json({ success: false, message: "Email already registered" });
    }

    const hashedPassword = await bcrypt.hash(password, 10);

    const { data, error } = await supabase
      .from("users")
      .insert([{ name, email, password: hashedPassword }])
      .select()
      .single();

    if (error) return res.status(500).json({ success: false, message: error.message });

    res.status(201).json({
      success: true,
      message: "User created successfully",
      user: { id: data.id, name: data.name, email: data.email }
    });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// delete user (CASCADE deletes todos automatically)
exports.deleteUser = async (req, res) => {
  try {
    const { userId } = req.params;

    const { data, error } = await supabase
      .from("users")
      .delete()
      .eq("id", userId)
      .select()
      .single();

    if (error) return res.status(400).json({ success: false, message: error.message });
    if (!data) return res.status(404).json({ success: false, message: "User not found" });

    res.status(200).json({ success: true, message: "User deleted (todos deleted via CASCADE)" });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

✅ 8) Todo Controller (CRUD)
src/controllers/todoController.js
const supabase = require("../config/supabaseClient");
const { validateCreateTodo } = require("../validations/todoValidation");

// POST /add-todo
exports.createTodo = async (req, res) => {
  try {
    const msg = validateCreateTodo(req.body);
    if (msg) return res.status(400).json({ success: false, message: msg });

    const { title, description, userId } = req.body;

    // check user exists
    const { data: user } = await supabase
      .from("users")
      .select("id")
      .eq("id", userId)
      .single();

    if (!user) return res.status(404).json({ success: false, message: "User not found" });

    const { data, error } = await supabase
      .from("todos")
      .insert([{ title, description, user_id: userId }])
      .select()
      .single();

    if (error) return res.status(400).json({ success: false, message: error.message });

    res.status(201).json({ success: true, message: "Todo created", todo: data });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// GET /get-my-todo/:userId
exports.getTodosByUser = async (req, res) => {
  try {
    const { userId } = req.params;

    // ensure user exists
    const { data: user } = await supabase
      .from("users")
      .select("id")
      .eq("id", userId)
      .single();

    if (!user) return res.status(404).json({ success: false, message: "User not found" });

    const { data, error } = await supabase
      .from("todos")
      .select("*")
      .eq("user_id", userId)
      .order("created_at", { ascending: false });

    if (error) return res.status(400).json({ success: false, message: error.message });

    res.status(200).json({ success: true, todos: data });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// PUT /update-todo/:todoId
exports.updateTodo = async (req, res) => {
  try {
    const { todoId } = req.params;
    const updates = req.body;

    // check todo exists
    const { data: existingTodo } = await supabase
      .from("todos")
      .select("*")
      .eq("id", todoId)
      .single();

    if (!existingTodo) {
      return res.status(404).json({ success: false, message: "Todo not found" });
    }

    const { data, error } = await supabase
      .from("todos")
      .update(updates)
      .eq("id", todoId)
      .select()
      .single();

    if (error) return res.status(400).json({ success: false, message: error.message });

    res.status(200).json({ success: true, message: "Todo updated", todo: data });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

// DELETE /delete-todo/:todoId
exports.deleteTodo = async (req, res) => {
  try {
    const { todoId } = req.params;

    const { data, error } = await supabase
      .from("todos")
      .delete()
      .eq("id", todoId)
      .select()
      .single();

    if (error) return res.status(400).json({ success: false, message: error.message });
    if (!data) return res.status(404).json({ success: false, message: "Todo not found" });

    res.status(200).json({ success: true, message: "Todo deleted" });
  } catch (err) {
    res.status(500).json({ success: false, message: err.message });
  }
};

✅ 9) Routes
src/routes/userRoutes.js
const express = require("express");
const { signupUser, deleteUser } = require("../controllers/userController");

const router = express.Router();

router.post("/signup", signupUser);
router.delete("/delete-user/:userId", deleteUser);

module.exports = router;

src/routes/todoRoutes.js
const express = require("express");
const {
  createTodo,
  getTodosByUser,
  updateTodo,
  deleteTodo
} = require("../controllers/todoController");

const router = express.Router();

router.post("/add-todo", createTodo);
router.get("/get-my-todo/:userId", getTodosByUser);
router.put("/update-todo/:todoId", updateTodo);
router.delete("/delete-todo/:todoId", deleteTodo);

module.exports = router;

✅ 10) Server Setup
src/server.js
const express = require("express");
require("dotenv").config();

const userRoutes = require("./routes/userRoutes");
const todoRoutes = require("./routes/todoRoutes");

const app = express();
app.use(express.json());

app.use("/api/users", userRoutes);
app.use("/api/todos", todoRoutes);

app.get("/", (req, res) => {
  res.json({ message: "User–Todo Management API Running ✅" });
});

app.listen(process.env.PORT, () => {
  console.log(`Server running on port ${process.env.PORT}`);
});

✅ 11) Postman Testing APIs
✅ User Signup

POST http://localhost:5000/api/users/signup

{
  "name": "Keerthika",
  "email": "keerthi@gmail.com",
  "password": "123456"
}

✅ Create Todo

POST http://localhost:5000/api/todos/add-todo

{
  "title": "Finish Assignment",
  "description": "Submit by tomorrow",
  "userId": "USER_UUID_HERE"
}

✅ Get User Todos

GET http://localhost:5000/api/todos/get-my-todo/USER_UUID_HERE

✅ Update Todo

PUT http://localhost:5000/api/todos/update-todo/TODO_UUID_HERE

{
  "is_completed": true
}

✅ Delete Todo

DELETE http://localhost:5000/api/todos/delete-todo/TODO_UUID_HERE

✅ Delete User (CASCADE check)

DELETE http://localhost:5000/api/users/delete-user/USER_UUID_HERE

👉 This must automatically delete all todos of that user.

🔥 Interview Gold Question Answer
✅ Why is cascade delete better handled at database level than application level?

Because:

✅ Database guarantees integrity even if app crashes
✅ No risk of orphan todos remaining
✅ Faster and optimized (one transaction in DB)
✅ Works even if multiple apps/services access same DB
✅ Less code + fewer bugs

So DB-level CASCADE is more reliable and secure.

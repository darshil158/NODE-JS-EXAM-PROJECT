# NODE JS PRACTICAL EXAM

## Step-by-Step Setup & Installation

### 1. Clone the Repository from GitHub
Open your terminal and run:
```bash
git clone <your-github-repo-url>
cd jwt-lab
```
*(If the `jwt-lab` folder is inside a parent repository, navigate into it with `cd <repo-name>/jwt-lab`.)*

### 2. Install Dependencies
Run:
```bash
npm i
```
This installs `express`, `mongoose`, `bcryptjs`, `jsonwebtoken`, and `dotenv`.

### 3. Create the `.env` File
Create a `.env` file in the root of `jwt-lab/` and add the following variables:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/jwt_lab_db
JWT_SECRET=your_super_secret_exam_key_123
```
> **Note:** Never commit `.env` to GitHub. If you use MongoDB Atlas instead of local MongoDB, replace `MONGO_URI` with your Atlas connection string.

### 4. Start MongoDB
Make sure MongoDB is running locally on port `27017` (on Windows PowerShell as Administrator):
```powershell
net start MongoDB
```

### 5. Run the Server
Start the Express server:
```bash
npm start
```
*(Or run `node server.js`)*

You should see:
```text
Server started on port 5000
MongoDB connected
```

## Building a simple JWT-based Login + Profile REST API using :-

1. Node.js
2. Express.js
3. MongoDB
4. JWT
5. bcryptjs
6. dotenv
7. Postman

## Features :- 

1. User registration
2. Password hashing with bcrypt
3. Login authentication
4. JWT token generation
5. Middleware for protected routes
6. Accessing logged-in user profile



# POSTMAN VERIFICATION :- 
<img width="1916" height="990" alt="Screenshot 2026-11-30 171941" src="https://github.com/user-attachments/assets/1c41faeb-2879-4174-b05e-a04bbce0809b" />
<img width="1917" height="975" alt="Screenshot 2026-11-30 171956" src="https://github.com/user-attachments/assets/71836149-5846-4403-8b0b-61eb166f854c" />
<img width="1917" height="980" alt="Screenshot 2026-11-30 172004" src="https://github.com/user-attachments/assets/93057168-64ff-4f6f-b70c-4ad242f6f4ad" />
<img width="1917" height="935" alt="Screenshot 2026-11-30 172032" src="https://github.com/user-attachments/assets/4c34cdc2-9588-461b-abb8-55974aae0f1b" />
<img width="1917" height="960" alt="Screenshot 2026-11-30 172045" src="https://github.com/user-attachments/assets/a7ebee5a-655d-4043-acba-506a918bb041" />
<img width="1917" height="903" alt="Screenshot 2026-11-30 172848" src="https://github.com/user-attachments/assets/2963c0b7-ef58-47f3-9154-d95f37269fcf" />
<img width="1917" height="908" alt="Screenshot 2026-11-30 173120" src="https://github.com/user-attachments/assets/eda05c58-95cd-46c3-a8f8-60d8a96a4f12" />

# MONGODB :- 
<img width="1915" height="707" alt="Screenshot 2026-11-30 173139" src="https://github.com/user-attachments/assets/2ac1b491-8abb-4f87-9012-580d712a3304" />
<img width="1917" height="597" alt="Screenshot 2026-11-30 173152" src="https://github.com/user-attachments/assets/b91aa1a1-a038-4047-bfda-0abf324ec80d" />

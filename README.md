# DevTown Authentication Projects

This repository contains two projects for user authentication:

- **Task-1:** Password hashing using bcrypt with registration and login.
- **Task-2:** JWT authentication built on Task-1 with protected routes.

---

## How to Run

1. Clone this repository:

git clone https://github.com/Tejasva26/DevTown-Assignment-2.O.git
cd Devtown-Assignment-2.O

text

2. Navigate into the specific task folder, install packages, and run the server:

### Task-1

cd "DevTown web Auth Task-1"
npm install
node index.js

text

### Task-2

cd "../DevTown Web Auth Task-2"
npm install
node index.js

text

---

## Testing the APIs

Use `PowerShell` or `curl` to test these endpoints:

### Task-1: Register User

(Invoke-WebRequest -Uri http://localhost:3000/register -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"username":"newuser","password":"yourpassword"}').Content | ConvertFrom-Json

text

### Task-1: Login User

(Invoke-WebRequest -Uri http://localhost:3000/login -Method POST -Headers @{"Content-Type"="application/json"} -Body '{"username":"testuser","password":"yourpassword"}').Content | ConvertFrom-Json

text

---

### Notes

- Change `username` and `password` as needed.
- The Task-2 project similarly has `/register`, `/login` returning JWT tokens, and a `/profile` protected route.
- Use a tool like Postman for easier testing if preferred.

---

## About

Projects demonstrate backend user authentication techniques in Node.js using Express, bcrypt, and JWT tokens.

---

Feel free to report issues.

---

*Repo managed by Tejasva Jain*

"# "

# Trello Clone – taskflow-realtime

A full-stack, real-time task management application inspired by **Trello**, built using Angular, Node.js, Express.js, TypeScript, MongoDB, and Socket.IO.

The application allows users to create and manage boards, organize tasks into columns, and collaborate with other users through real-time updates without refreshing the page.

## 🚀 Features

- **User Authentication:** Secure user registration and login using JWT-based authentication.
- **Board Management:** Create, view, update, and delete task boards.
- **Column Management:** Organize boards into columns and manage their structure.
- **Task Management:** Create, update, and delete tasks within boards.
- **Real-Time Communication:** Socket.IO enables instant updates between connected users.
- **Collaborative Workspace:** Keep board and task changes synchronized across connected clients.
- **RESTful APIs:** Backend APIs built using Node.js and Express.js.
- **MongoDB Integration:** Store and manage application data using MongoDB and Mongoose.
- **TypeScript:** Improve code maintainability and type safety in the backend.

## 🛠️ Tech Stack

| Technology | Purpose                          |
| ---------- | -------------------------------- |
| Angular    | Frontend application             |
| TypeScript | Backend development              |
| Node.js    | JavaScript runtime               |
| Express.js | Backend framework                |
| MongoDB    | NoSQL database                   |
| Mongoose   | MongoDB object modeling          |
| Socket.IO  | Real-time communication          |
| JWT        | Authentication and authorization |
| bcryptjs   | Password hashing                 |

## 📁 Project Structure

```text
trello-socket-io-47-deployment/
│
├── client/                  # Angular frontend
│
├── server/                  # Node.js backend
│   ├── src/
│   │   ├── controllers/     # Request handling and business logic
│   │   ├── middlewares/     # Authentication middleware
│   │   ├── models/          # MongoDB models
│   │   ├── types/           # TypeScript types
│   │   ├── config.ts        # Application configuration
│   │   ├── helpers.ts       # Helper functions
│   │   └── server.ts        # Express and Socket.IO server
│   │
│   ├── dist/                # Compiled TypeScript output
│   ├── .env                 # Environment variables
│   ├── .gitignore
│   ├── package.json
│   └── tsconfig.json
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Faisal-Usmani/trello-socket-io-47-deployment.git

cd trello-socket-io-47-deployment
```

### 2. Backend Setup

Navigate to the server directory:

```bash
cd server
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=4001
NODE_ENV=development

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

CLIENT_URL=http://localhost:4200
```

Replace the placeholder values with your actual configuration.

### 3. Run the Backend

For development:

```bash
npm run dev
```

Build the TypeScript application:

```bash
npm run build
```

Start the production build:

```bash
npm start
```

The backend will run at:

```text
http://localhost:4001
```

### 4. Frontend Setup

Open another terminal and navigate to the Angular frontend:

```bash
cd client
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve
```

Open the application:

```text
http://localhost:4200
```

## 🔐 Authentication

The application uses JSON Web Tokens (JWT) for authentication.

- Users register and log in using the authentication APIs.
- The backend generates a JWT after successful login.
- Protected REST API requests use the authentication token.
- Socket.IO connections authenticate using the JWT supplied during the connection handshake.

## ⚡ Real-Time Communication

Socket.IO is used to synchronize board, column, and task operations between connected users.

The backend supports events such as:

| Event           | Description                   |
| --------------- | ----------------------------- |
| `boardsJoin`    | Join a board's real-time room |
| `boardsLeave`   | Leave a board's room          |
| `columnsCreate` | Create a column               |
| `columnsUpdate` | Update a column               |
| `columnsDelete` | Delete a column               |
| `tasksCreate`   | Create a task                 |
| `tasksUpdate`   | Update a task                 |
| `tasksDelete`   | Delete a task                 |
| `boardsUpdate`  | Update a board                |
| `boardsDelete`  | Delete a board                |

These events allow connected clients to receive updates when supported operations occur.

## 🌐 API Endpoints

Base URL:

```text
http://localhost:4001/api
```

### Authentication

| Method | Endpoint       | Description                    |
| ------ | -------------- | ------------------------------ |
| POST   | `/users`       | Register a user                |
| POST   | `/users/login` | Authenticate a user            |
| GET    | `/user`        | Get authenticated user details |

### Boards

| Method | Endpoint           | Description          |
| ------ | ------------------ | -------------------- |
| GET    | `/boards`          | Get all boards       |
| GET    | `/boards/:boardId` | Get a specific board |
| POST   | `/boards`          | Create a board       |

### Columns and Tasks

| Method | Endpoint                   | Description       |
| ------ | -------------------------- | ----------------- |
| GET    | `/boards/:boardId/columns` | Get board columns |
| GET    | `/boards/:boardId/tasks`   | Get board tasks   |

## 🚀 Deployment

The application can be deployed using cloud hosting services.

- **Frontend:** Deploy the Angular production build.
- **Backend:** Deploy the Node.js application.
- **Database:** Use MongoDB Atlas for cloud database hosting.
- **Environment Variables:** Configure database credentials, JWT secret, port, and frontend origin in the hosting provider.

Never commit `.env` files or expose database credentials and JWT secrets in the repository.

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Full-stack application development using Angular and Node.js.
- REST API development using Express.js.
- MongoDB database integration.
- JWT-based authentication.
- Real-time application development using Socket.IO.
- Event-driven communication between frontend and backend.
- TypeScript-based backend development.
- Deployment and environment configuration.

## 👨‍💻 Author

**Mohammed Faisal Usmani**

- GitHub: [Faisal-Usmani](https://github.com/Faisal-Usmani)
- LinkedIn: [Mohammed Faisal Usmani](https://www.linkedin.com/in/mohammed-faisal-usmani-4ba00320b/)

---

⭐ If you find this project useful, consider giving it a star!

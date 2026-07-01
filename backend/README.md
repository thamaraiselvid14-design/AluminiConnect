# AlumniConnect Backend API Server

This is the server-side REST API application built using **Node.js**, **Express.js**, and **PostgreSQL**.

## 📁 Directory Layout

```text
backend/
├── src/
│   ├── config/         # Database and third-party API clients configuration (db.ts)
│   ├── controllers/    # Route handler controllers (authController.ts, userController.ts)
│   ├── middleware/     # Auth verifications, body validations (authMiddleware.ts)
│   ├── models/         # Database models and table queries (User.ts, Event.ts)
│   ├── routes/         # Express endpoint router definitions (authRoutes.ts, userRoutes.ts)
│   ├── utils/          # Token utilities, cryptography helpers (jwt.ts, logger.ts)
│   └── app.ts          # Core app entrypoint
├── tests/              # Controller, model, and route integration tests
├── .env.example        # Environment configuration template
├── package.json        # Dependencies & package scripts
└── tsconfig.json       # TypeScript configuration
```

## 🛠 Script Commands

*   `npm run dev`: Starts the local API server with hot-reloading (nodemon).
*   `npm run start`: Runs built production server.
*   `npm run test`: Executes unit and integration test suite.

<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

[circleci-image]: https://img.shields.io/circleci/build/github/nestjs/nest/master?token=abc123def456
[circleci-url]: https://circleci.com/gh/nestjs/nest

  <p align="center">A progressive <a href="http://nodejs.org" target="_blank">Node.js</a> framework for building efficient and scalable server-side applications.</p>
    <p align="center">
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="Package License" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/dm/@nestjs/common.svg" alt="NPM Downloads" /></a>
<a href="https://circleci.com/gh/nestjs/nest" target="_blank"><img src="https://img.shields.io/circleci/build/github/nestjs/nest/master" alt="CircleCI" /></a>
<a href="https://discord.gg/G7Qnnhy" target="_blank"><img src="https://img.shields.io/badge/discord-online-brightgreen.svg" alt="Discord"/></a>
<a href="https://opencollective.com/nest#backer" target="_blank"><img src="https://opencollective.com/nest/backers/badge.svg" alt="Backers on Open Collective" /></a>
<a href="https://opencollective.com/nest#sponsor" target="_blank"><img src="https://opencollective.com/nest/sponsors/badge.svg" alt="Sponsors on Open Collective" /></a>
  <a href="https://paypal.me/kamilmysliwiec" target="_blank"><img src="https://img.shields.io/badge/Donate-PayPal-ff3f59.svg" alt="Donate us"/></a>
    <a href="https://opencollective.com/nest#sponsor"  target="_blank"><img src="https://img.shields.io/badge/Support%20us-Open%20Collective-41B883.svg" alt="Support us"></a>
  <a href="https://twitter.com/nestframework" target="_blank"><img src="https://img.shields.io/twitter/follow/nestframework.svg?style=social&label=Follow" alt="Follow us on Twitter"></a>
</p>
  <!--[![Backers on Open Collective](https://opencollective.com/nest/backers/badge.svg)](https://opencollective.com/nest#backer)
  [![Sponsors on Open Collective](https://opencollective.com/nest/sponsors/badge.svg)](https://opencollective.com/nest#sponsor)-->

## Description

This project is an **Authentication API** built with NestJS, using **TypeORM + PostgreSQL**.  
It provides a complete example of **JWT-based authentication** with **access + refresh tokens**, plus basic **role-based authorization**.

The goal is to learn how to structure a real-world auth system in NestJS, not just a demo login route.

## Tech stack

- **Framework**: NestJS (TypeScript)
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Auth**: Passport, `@nestjs/passport`, `@nestjs/jwt`
- **Security**: `bcrypt` for password hashing, JWT access + refresh tokens

## High-level architecture

At a high level, the app is split into:

- **`AuthModule`**: login, register, refresh token, logout, JWT strategies, guards.
- **`UsersModule`**: user entity, user repository/service, user-related endpoints.
- **`DatabaseModule`**: TypeORM + Postgres configuration.
- **`Common` utilities**: shared guards, decorators, interceptors.

### Suggested folder structure

```bash
src
├── auth
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── strategies
│   │   ├── jwt-access.strategy.ts
│   │   └── jwt-refresh.strategy.ts
│   ├── guards
│   │   ├── jwt-access.guard.ts
│   │   └── jwt-refresh.guard.ts
│   ├── dtos
│   │   ├── login.dto.ts
│   │   └── register.dto.ts
│   └── interfaces
│       └── jwt-payload.interface.ts
│
├── users
│   ├── users.module.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── entities
│       └── user.entity.ts
│
├── common
│   ├── decorators
│   │   ├── get-user.decorator.ts
│   │   └── roles.decorator.ts
│   └── guards
│       └── roles.guard.ts
│
├── database
│   ├── database.module.ts
│   └── ormconfig.ts (or TypeOrmModule.forRoot in app.module.ts)
│
├── app.module.ts
└── main.ts
```

## Modules and responsibilities

- **`AuthModule`**
  - Handles **register**, **login**, **refresh**, **logout**.
  - Generates and signs **access tokens** (short-lived) and **refresh tokens** (longer-lived).
  - Configures **JWT strategies** and **guards**.

- **`UsersModule`**
  - Owns the **`User` entity** (TypeORM).
  - Responsible for finding/creating users and hashing passwords.
  - Does **not** know about tokens – it only deals with user data.

- **`Common`**
  - `@GetUser()` decorator to easily get the current user from `request.user`.
  - `@Roles()` decorator and `RolesGuard` for role-based authorization.

- **`Database`**
  - Central place to configure **TypeORM + Postgres**.
  - Exposes `TypeOrmModule` to other modules.

## Auth flow (JWT with access + refresh tokens)

- **Register (`POST /auth/register`)**
  - Accepts email + password (and optional fields).
  - Hashes the password with `bcrypt` and saves the user in Postgres.

- **Login (`POST /auth/login`)**
  - Verifies email + password.
  - If valid, issues:
    - **Access token** (e.g. 15 min)
    - **Refresh token** (e.g. 7 days), usually stored **hashed** in the DB.

- **Refresh (`POST /auth/refresh`)**
  - Protected by a **refresh-token guard**.
  - Validates the refresh token, checks it against what is stored in the DB.
  - If valid, returns **new access + refresh tokens** (rotation).

- **Logout (`POST /auth/logout`)**
  - Clears/invalidates the stored refresh token for that user.

- **Protected routes (`GET /me`, etc.)**
  - Use the **access token** via `Authorization: Bearer <token>`.
  - Protected by an **access-token guard**.

- **Role-based routes**
  - Example: only `admin` can delete users.
  - Use `@Roles('admin')` on the route handler + `RolesGuard`.

## TypeORM + Postgres configuration

Configure TypeORM in `app.module.ts` or in a dedicated `DatabaseModule`:

```ts
// app.module.ts (example)
@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      host: process.env.DB_HOST || 'localhost',
      port: parseInt(process.env.DB_PORT ?? '5432', 10),
      username: process.env.DB_USER || 'postgres',
      password: process.env.DB_PASSWORD || 'postgres',
      database: process.env.DB_NAME || 'auth_api',
      autoLoadEntities: true,
      synchronize: true, // use only in development
    }),
    UsersModule,
    AuthModule,
  ],
})
export class AppModule {}
```

You’ll also need environment variables (e.g. in `.env`):

```bash
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=auth_api

JWT_ACCESS_SECRET=your_access_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
```

## Auth module wiring (high level)

```ts
// auth.module.ts (high-level idea)
@Module({
  imports: [
    JwtModule.register({}), // secrets & expiresIn usually via ConfigModule
    UsersModule,
    PassportModule,
  ],
  controllers: [AuthController],
  providers: [
    AuthService,
    JwtAccessStrategy,
    JwtRefreshStrategy,
  ],
})
export class AuthModule {}
```

The **strategies** validate tokens and attach the user to `request.user`.  
The **guards** (`JwtAccessGuard`, `JwtRefreshGuard`) decide if a request is allowed, usually by wrapping the strategies with `AuthGuard('jwt-access')`, etc.

## Running locally

- **Install dependencies**

```bash
npm install
```

- **Start Postgres**
  - Run a local PostgreSQL instance and create a database named `auth_api`.

- **Create `.env` file**
  - Fill in DB and JWT variables as shown above.

- **Run the app**

```bash
# development
npm run start:dev
```

The API will be available on `http://localhost:3000` (by default).  
You can now try hitting:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`
- `GET /me` (protected)

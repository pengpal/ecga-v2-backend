# E-CGA v2 backend

REST API for [ecga-v2-frontend](https://github.com/pengpal/ecga-v2-frontend), a web app nurses use to screen the health of older patients. It replaces the Express API from 2021, [ecga-backend](https://github.com/pengpal/ecga-backend), with NestJS and TypeScript, and was written in 2022.

## Built with

NestJS 8, TypeORM, PostgreSQL and Passport with JWT. It also has a Dockerfile, a VS Code dev container and a GitHub Actions workflow that builds the image.

## Endpoints

All paths start with `/api`.

| Method | Path | What it does | Login needed |
|---|---|---|---|
| POST | `/user` | Register a nurse | No |
| POST | `/auth/sign-in` | Log in and get a token | No |
| GET | `/auth/me` | Current nurse | Yes |
| POST, GET | `/patient` | Add or list patients | Yes |
| GET, PATCH, DELETE | `/patient/:id` | Read, edit or delete a patient | Yes |
| POST, GET | `/result` | Save or list assessment results | Yes |
| GET | `/result/:id` | Read one result | Yes |
| GET | `/health` | Database health check | No |

Thunder Client requests are in `docs/thunder-tests`.

## Run it

Use Node 16 and a running PostgreSQL database.

```sh
cp .env.example .env
npm install
npm run dev
```

Before starting, edit `.env`:

- Add `SECRET` with any random text. Login tokens are signed with it, and the example file only has the unused `JWT_SECRET`.
- Set the `DB_` values for your database.
- Change `DB_DROP` to `false`, or every start deletes all data.

## Known issues

- Anyone can register, and every nurse can see every patient.
- The API accepts requests from any website (CORS is fully open).
- The `ADMIN_INIT_` settings are read but never used, so no admin account is created.

## Team

[@pasaweez](https://github.com/pasaweez) and [@pengpal](https://github.com/pengpal)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-backend-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-backend-dark.svg" alt="Back to pengpal's profile"></a>

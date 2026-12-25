<div align="center">

<img src="icon.svg" alt="" width="112">

# E-CGA v2 backend

The API for [E-CGA v2](https://github.com/pengpal/ecga-v2-frontend), a web app that helps nurses assess the health of older patients.

`NestJS 8` `TypeScript` `TypeORM` `PostgreSQL` `Passport` `Docker`

[Frontend](https://github.com/pengpal/ecga-v2-frontend) · [Version 1](https://github.com/pengpal/ecga-backend)

</div>

We built it in 2022 to replace the first version, which used Express and MySQL.

## Quick start

You need Node.js 16 and PostgreSQL.

```sh
git clone https://github.com/pengpal/ecga-v2-backend.git
cd ecga-v2-backend
cp .env.example .env
npm install
npm run dev
```

Before starting, edit `.env`:

- Add `SECRET` with any random text. Login tokens are signed with it, and the example file only has the unused `JWT_SECRET`.
- Set the `DB_` values for your database.
- Change `DB_DROP` to `false`, or every start deletes all data.

## How it works

A nurse has many patients, and a patient has many results. Each result is saved as one `jsonb` column, so adding an assessment doesn't need a new table:

```ts
@Entity({ name: 'result' })
export class ResultEntity extends BaseEntity {
  @Column({ type: 'jsonb' })
  result: IFormResult

  @ManyToOne(() => PatientEntity, (patient) => patient.result)
  @JoinColumn()
  patient: PatientEntity
}
```

Passport handles login in two steps. The local strategy checks the username and password, then the JWT strategy reads the token on every other request.

```
src/
├── auth/  user/  patient/  result/   one module each
├── health/                           database check
└── pkg/                              entities, guards, strategies, config
```

The repo also has a Dockerfile, a VS Code dev container and a GitHub Actions workflow that builds the image.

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

## Known issues

- Anyone can register, and every nurse can see every patient.
- The API accepts requests from any website (CORS is fully open).

## Team

[@pasaweez](https://github.com/pasaweez), [@pengpal](https://github.com/pengpal)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-backend-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-v2-backend-dark.svg" alt="Back to pengpal's profile"></a>

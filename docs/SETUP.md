# PM Cosmetics — Local Setup

## Requirements

- Node.js 20 or later and npm
- Docker Compose
- Git

## 1. Clone and install

```bash
git clone https://github.com/PMCOSMETICSHUB/PMCOSMETICSHUB.git
cd PMCOSMETICSHUB
npm install
```

## 2. Create local secrets

Copy the example file to the Compose/Node dotenv filename. The real `.env` file is ignored by Git.

```bash
cp .env.example .env
openssl rand -hex 32
```

Generate two different random values. Put the first value in both `POSTGRES_PASSWORD` and the password portion of `DATABASE_URL`. Put the second value in `JWT_SECRET`. Do not commit `.env`, paste secrets into issues, or reuse credentials from another environment.

## 3. Start local dependencies

```bash
docker compose up -d
docker compose ps
```

PostgreSQL and Redis bind to loopback only; they are not exposed on public network interfaces by this configuration.

## 4. Build and run

The current `package.json` defines `build`, `dev`, and `start`.

```bash
npm run build
npm run dev
```

After a successful build, use `npm start` to run the compiled application.

## Security notes

- The repository previously contained a fixed database credential. Treat it as exposed if it was ever used against a reachable database: rotate the database password at the database provider, update every dependent secret store, and verify connections before retiring the old credential.
- Replacing a credential in Git does not erase it from Git history, forks, clones, caches, or prior artifacts. Review history and rotate any credential that was real or reused.
- Never run destructive database reset commands against production.
- Keep the commercial publication and payment activation gates closed until a separate release review is completed.

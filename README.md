# Business Manager API

NestJS API for business accounts, product records, transactions and cloud storage. Module wiring lives in `src/app.module.ts`. Authentication strategies are in `src/auth/strategies/`.

## Local development

Set `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `SECRET_JWT` and `EXPIRES_IN_JWT`. Use an isolated MySQL database because TypeORM synchronizes the schema at startup. Configure test storage before uploading files.

```sh
npm ci
npm run start:dev
```

Run `npm run build` to check the production build locally.

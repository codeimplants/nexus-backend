# Notes for agents

## Do not use the Neon database

The local `.env` may still have a `DATABASE_URL` pointing at Neon (`*.neon.tech`). That
database is **retired**: Nexus moved to self-hosted Postgres on the VPS on 2026-08-14 (see
CLAUDE.md). Neon is months out of date and is not used by any environment.

- Do not run `prisma migrate`, `db push`, `db execute`, `migrate diff` or scripts against it,
  and do not treat what it contains as the state of any environment.
- If `DATABASE_URL` points at `neon.tech`, stop and say so instead of connecting.
- To check a real environment, use the VPS (`ssh nexus-vps`, checkouts at
  `~/nexus-backend-<dev|preprod|prod>`, databases `nexus_<env>` on `localhost:5432`), e.g.
  `cd ~/nexus-backend-prod && npx prisma migrate status`.

## To do: local database via SSH tunnel

Planned: point local `.env` at `nexus_dev` through an SSH tunnel to the VPS
(Postgres listens on localhost only), e.g. `ssh -N -L 55432:localhost:5432 nexus-vps` and
`DATABASE_URL=postgresql://nexus:<password>@localhost:55432/nexus_dev`. Not set up yet.

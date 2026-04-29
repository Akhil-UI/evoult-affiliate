# Evoult AI OS

Single-operator, human-gated affiliate-marketing system. See [`CLAUDE.md`](./CLAUDE.md)
for the full PRD, architecture, conventions, and build phases — it is the source of
truth for every session.

## Quick start

```bash
pnpm install
cp .env.example .env.local   # fill in keys
pnpm dev                     # http://localhost:3000
pnpm typecheck
pnpm test
pnpm lint
```

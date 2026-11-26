# visualm68000

A phosphor-lab visualization of the Motorola MC68000. Companion to
[visualZ80](https://github.com/jakobhostdk/visualZ80) — same aesthetic,
same deploy pipeline, different silicon.

Current status: **scaffold** — the register/bus activity is a synthetic
animation. The emulator, disassembler and stepper are the next things to
grow in here.

## Run locally

```bash
open index.html
# or
docker build -t visualm68000 . && docker run --rm -p 8080:80 visualm68000
```

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualm68000.traeck.it](https://visualm68000.traeck.it) via
`.github/workflows/deploy.yml`.

### One-time setup

1. **DNS.** `visualm68000.traeck.it` CNAME → `fixit.traeck.it`.
2. **GitHub secrets** on the repo:
   - `SWARM_HOST` — e.g. `fixit.traeck.it`
   - `SWARM_USER` — e.g. `jaho`
   - `SWARM_SSH_KEY` — private SSH key authorized on the swarm
   - `SWARM_KNOWN_HOSTS` — output of `ssh-keyscan <SWARM_HOST>`

### Release flow

1. Push to `main`.
2. Workflow builds `ghcr.io/jakobhostdk/visualm68000:<sha>` and pushes to GHCR.
3. SSH to the swarm, `docker login ghcr.io`, `docker stack deploy
   --with-registry-auth` with `VISUALM68000_IMAGE` pinned to the SHA.
4. Traefik on the swarm (router priority 100000, `websecure`,
   `cloudflare` resolver) serves it over TLS.

Rollback: revert the commit.

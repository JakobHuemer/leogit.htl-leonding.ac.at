# Setup Forgejo

## Docker Compose

The servers (Forgejo, Woodpecker, git-pages, Caddy) are one compose project in
`compose/`. Every runner is its own compose project in `compose/runners/`, so it
can run on any host that reaches the server domains.

### Servers

In `compose/`, copy `.env.template` to `.env` and fill in the secrets. How the
secret can be generated is in the comment above each secret.

Caddy terminates TLS on ports 80 and 443 and gets the certificates from Let's
Encrypt. Point the DNS records for `FORGEJO_DOMAIN`, `WOODPECKER_DOMAIN`,
`WOODPECKER_GRPC_DOMAIN` and `*.pages.<domain>` at the host. Pages certificates
are issued per host on the first request, and only for hosts git-pages has a
site for.

Then run:

```
docker compose up -d
```

Registration is disabled, so create an admin user:

```
docker compose exec -u git forgejo forgejo admin user create \
    --admin --username <yourname> --email <yourmail> --password '<a secure password>'
```

### Woodpecker server

Add an OAuth2 App to Forgejo and name it Woodpecker.
Add this redirect URL to the OAuth2 app:

`https://<woodpecker domain>/authorize`

Copy the Client ID and Client Secret into `WOODPECKER_FORGEJO_CLIENT` and
`WOODPECKER_FORGEJO_SECRET`, then run `docker compose up -d` again.

### Forgejo Actions runner

Users can add their own repo and org level runners, so this one is only the
shared instance level runner.

Generate a secret and register the runner, in `compose/`:

```
S=$(openssl rand -hex 20)
docker compose exec -u git forgejo forgejo forgejo-cli actions register \
    --name <runner name> --scope <user or org> --secret $S
```

The first 16 characters of the secret are the runner identifier. Hex encode
them and format the result as a UUID:

```
printf %s "${S:0:16}" | xxd -p | \
    sed 's/\(.\{8\}\)\(.\{4\}\)\(.\{4\}\)\(.\{4\}\)\(.\{12\}\)/\1-\2-\3-\4-\5/'
```

In `compose/runners/forgejo-runner/`, copy `.env.template` to `.env`, put that
UUID in `FORGEJO_RUNNER_UUID` and the full secret in `FORGEJO_RUNNER_TOKEN`, then
run `docker compose up -d` there.

For another runner, copy the folder and register it with its own name and
secret.

The labels in the runner config in `compose.yaml` decide which image a job runs
in. Every image has to be available for arm64 or the job will not start on the
Pi.

> NOTE: The runner image runs as uid 1000 and may not be allowed to use the
> host docker socket. If it logs a permission error, add `group_add` with the
> gid from `getent group docker` to the service.

### Woodpecker agent

In `compose/runners/woodpecker-agent/`, copy `.env.template` to `.env`, set
`WOODPECKER_GRPC_DOMAIN` and use the same `WOODPECKER_AGENT_SECRET` as the
server, then run `docker compose up -d` there. The agent connects over TLS on
port 443 through Caddy.

### YouTrack

Create an access token in Forgejo with read and write permission on the
repositories. Write is needed so YouTrack can create the webhook.

In YouTrack, add a VCS integration to the project, pick Gitea as the server,
enter the repository URL and the token.

Commands in commit messages need the `#` prefix:

```
fix the thing #TES-1 In Progress
```

The commit author is matched by email, so the address in git has to be the one
of the YouTrack account and the account has to be in the Committers group of the
integration. Without a match the commit is still linked but the command is
dropped.

## TODO

The Woodpecker agent and the Forgejo runner both use the host docker socket at
the moment, which gives every pipeline root on the host. Both have to be moved
to a docker-in-docker daemon.

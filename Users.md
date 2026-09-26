## Add

```bash
score server users add \
  --username JOHN_DOE \
  --password LOUVRE \
  --team admin
```

The `--force` flag overwrites an existing user

### Teams

There are only three types of teams

1. **Admin**: admin user, view scores/checks & start/stop scoring cron
2. **Observer**: user who can see overview of all teams check status
3. **Competitior**: integer for the team, maps to agent team id

## List

```bash
score server users list
```

## Remove

```bash
score server users remove USERNAME
```

Removing the user does not disable their access, only prevents new logins.
Login username/password are converted into JWT which is used to authenticate to NATS and the Server.

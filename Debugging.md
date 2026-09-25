# Debugging

## NATS

```bash
# Verify that the connection works
nats account info --creds ./nsc/creds/score/score/admin.creds

# Add a reusable context to your local system
nats context add score --description="Score Server NATS" --creds ./nsc/creds/score/score/admin.creds --server nats://localhost:4222
# Switch to the new context
nats context select score

# List resources related to the scoring service
nats stream ls
nats kv ls
```

Monitoring scoring events

```bash
# Trigger a score trigger manually
nats pub events.score.noop ''

# Follow triggers when the server sends them account
nats sub "events.score.>"

# Follow results
nats sub "results.>"

# results.TEAM.CHECK.PASSED
nats sub "results.0.noop.0"
```

User login information

```bash
# List users
nats kv ls users

# Print out users information
nats kv get users user.admin
# {"username":"admin","team":"admin","password_hash":"$2a$10XYZ"}
```

Checks and team settings

```bash
nats kv ls settings
# check.dns
# check.icmp
# check.noop
# 0.settings
```

The items that start with "check." is a definition for a check.
To get the definition run `nats kv get settings check.dns`.
It is not recommended to modify checks settings this way, use the CLI to modify it instead

The setting keys store a map of the check names with the modifiable values

```bash
nats kv get settings 0.settings
# {"noop":{"pass":"false"}}
```

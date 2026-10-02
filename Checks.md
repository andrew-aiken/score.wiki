## Import

Reads json files from a directory and loads them into NATS

```bash
score server checks import --directory ./checks
```

## List

```bash
score server checks list
```

## Validate

Checks if the checks definition is setup correctly

```bash
score server checks validate CHECK
```

## Describe

Prints out the checks json

```bash
score server checks describe CHECK
```

## Export

Writes checks from NATS into a local directory

```bash
score server checks export --directory ./checks
```

## Remove

Remove a check from NATS

```bash
score server checks remove CHECK
```

## Purge

Deletes all checks from NATS

```bash
score server checks purge
```

Adding the `--force` flag skips confirmation

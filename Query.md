# Querying Results

The "Total Points" sum on the teams health webpage is good, but the database storing parameter on the server is more accurate.

To enable this on the server add the following flags:

- `--db` Enables server to persistently write results to the sqlite database
- `--db-path=/data/results.db` Set the database file location. Defaults to ./results.db

## Query Command

```txt
NAME:
   score query - Query prints summed team points over a time range

USAGE:
   score query [options]

OPTIONS:
   --db-path string  Path to sqlite database file (default: "results.db")
   --start time      Start of the time range (RFC3339); defaults to 24 hours ago
   --end time        End of the time range (RFC3339); defaults to now
   --team uint       Filter to a single team ID (default: 0)
   --check string    Filter to a single check name
```

```bash
# To simply see a list of the scores from the last 24 hours
score query --db-path outputs/results.db
# Team 0: 83  points
# Team 1: 100 points
# Team 2: 69  points
```

To query over a specific time range the flags `--start` and `--end` can be used and specify a RFC3339 (`YYYY-MM-DDTHH:MM:SSZ`) timestamp.

```bash
score query --db-path outputs/results.db --start 2026-01-01T09:00:00Z
```

## Reset Database

For whatever reason if the database gets removed or data gets corrupted you can retrigger the consumer to write all scoring results.
Its recommended to start the server in debug mode to verify the messages are being processed, look for the "Inserting batch of records" messages.

```bash
# Prints out information about the consumer
# See in the last delivered messages status to see where the consumer is currently at
nats consumer info results results-watcher

# Get the first sequence in the stream (first result message)
nats stream info results --json | jq '.state.first_seq'

# Reset the consumer to that point in time
nats consumer reset results results-watcher --sequence=FIRST_SEQ_NUMBER
```

The server should automatically process messages and write them into the sqlite database.
They can be queried from there again.

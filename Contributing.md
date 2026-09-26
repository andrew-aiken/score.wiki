## Testing

```bash
# Verify formatting is correct
gofmt -l .

# Lint
golangci-lint run

# Check for security findings, findings are allowed to be suppressed but need to be documented
gosec ./...

# Verify the tests all are functioning or just target a specific check being modified
go test -v -race ./...
```

## Coverage

Go code should aim to have at least a 80% test coverage

```bash
go test -coverprofile=coverage.out ./... && go tool cover -html=coverage.out
```

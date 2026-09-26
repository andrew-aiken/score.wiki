
## Install
Download the binary from the latest release

```bash
wget -O /tmp/score.tar.gz https://github.com/andrew-aiken/score/releases/latest/download/score_$(uname)_$(uname -m).tar.gz

tar -zxvf /tmp/score.tar.gz -C $HOME/.local/bin score

rm /tmp/score.tar.gz
```

### Local Build

```bash
git clone git@github.com:andrew-aiken/score.git

go build -C server -o $HOME/.local/bin/score ./cmd/cli/main.go
```

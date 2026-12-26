# limen

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/go.md`.

## Commands

```bash
go build ./... && go test -v ./... && go vet ./...
```

## Map

`main.go` starts the terminal launcher. `internal/` contains implementation packages and `testdata/` supplies fixtures.

## Traps

Use fixture hosts and sessions. A real selection may connect to SSH or attach to a running tmux session.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.

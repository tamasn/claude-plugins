# claude-plugins

A Claude Code plugin marketplace with two plugins:

- [rig](https://github.com/tamasn/rig) runs a reviewed, recorded and resumable task loop for AI
  agents across many git repositories.
- [memex](https://github.com/tamasn/memex-plugin) builds an agent-operated personal knowledge base
  in a git repository.

## Channels

Each channel lives on its own branch, and each branch carries a marketplace with its own name:

| Channel | Branch | Marketplace | What it serves |
|---------|--------|-------------|----------------|
| prod | `main` | `tamasn` | tagged releases that have passed every release gate |
| dev | `dev` | `tamasn-dev` | every change as soon as it is published |

Pick one channel per machine.

## Prod

```bash
claude plugin marketplace add tamasn/claude-plugins
claude plugin install rig@tamasn
claude plugin install memex@tamasn
```

## Dev

```bash
claude plugin marketplace add tamasn/claude-plugins#dev
claude plugin install rig@tamasn-dev
claude plugin install memex@tamasn-dev
```

Each plugin's own repository has its install, upgrade and contribution notes.

## License

MIT. See [LICENSE](LICENSE).

# rootsher-plugins

A marketplace of Claude Code plugins. Each plugin lives in its own repository; this one only lists them.

| Plugin | What it does |
|---|---|
| [`ai-sdlc`](https://github.com/rootsher/ai-sdlc-plugin) | Turns a GitHub issue into a spec-driven, gated, reviewed pull request |

## Terminal

```bash
$ claude plugin marketplace add rootsher/claude-plugins
$ claude plugin install <plugin>@rootsher-plugins
```

Add `--scope project` to both to share the plugin with everyone who works in the repository.

## Cloud

At [claude.ai/customize/plugins](https://claude.ai/customize/plugins) choose **Add > Add marketplace**, enter `rootsher/claude-plugins` and add the plugin you want.

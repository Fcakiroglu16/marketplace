# Grafana, Prometheus and incidents

Grafana's official skills for PromQL, LogQL and OpenTelemetry, plus blameless postmortems, with the Grafana MCP server in read-only mode.

Reviewed before publishing. Details, files and install options for every tool: https://playbookrun.com/p/grafana-observability

## Install

Claude Code:

```
/plugin marketplace add Fcakiroglu16/marketplace
/plugin install grafana-observability@playbookrun
```

Codex:

```
codex plugin marketplace add Fcakiroglu16/marketplace
codex plugin add grafana-observability@playbookrun
```

Cursor: a team admin imports https://github.com/Fcakiroglu16/marketplace as a team marketplace.

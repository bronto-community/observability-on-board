---
title: 'Claude Code has observability built in'
tool: 'Claude Code'
episode: 1
description: 'Claude Code ships an OpenTelemetry exporter for metrics, events and traces. One settings file turns all of it on, for one developer or a whole organisation.'
takeaway: 'Tokens, cost, tool decisions and every LLM request, exported with one settings file.'
signals: ['traces', 'metrics', 'logs']
docs: 'https://code.claude.com/docs/en/monitoring-usage'
blog: 'https://bronto.io/blog/sending-logs-from-claude-code-to-bronto'
video: 'https://www.youtube-nocookie.com/embed/9bP1stHfATg'
share: 'https://ote.li/with-claude'
verified: '2026-08-27'
---

## Switch it on

Add this to `~/.claude/settings.json`. Every session from the next one on exports
metrics, events and traces. Traces are beta; `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`
opts in.

`OTEL_LOG_TOOL_DETAILS` records each tool call's arguments: file paths, Bash
commands, URLs, agent types, skill and MCP tool names. Most questions about usage
need them. What tools return and what Claude replies stay out. The repository and
host settings split usage by project and by machine. Despite its name,
`OTEL_METRICS_INCLUDE_REPOSITORY` tags events and spans too; the tags appear when
Claude runs in a git repository with an `origin` remote.

<div class="ship ship-bronto">

<div class="knob-tabs">
  <button data-knob="basic" aria-pressed="true">Essentials</button>
  <button data-knob="full" aria-pressed="false">+15 more options</button>
</div>

<div class="knob-basic">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://ingestion.eu.bronto.io",
    "OTEL_EXPORTER_OTLP_HEADERS": "x-bronto-api-key=<BRONTO_API_KEY>,x-bronto-dataset=claude-code",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1"
  }
}
```

</div>
<div class="knob-full">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://ingestion.eu.bronto.io",
    "OTEL_EXPORTER_OTLP_HEADERS": "x-bronto-api-key=<BRONTO_API_KEY>,x-bronto-dataset=claude-code",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1",

    "OTEL_METRIC_EXPORT_INTERVAL": "60000",
    "OTEL_LOGS_EXPORT_INTERVAL": "5000",
    "OTEL_TRACES_EXPORT_INTERVAL": "5000",

    "OTEL_LOG_USER_PROMPTS": "0",
    "OTEL_LOG_ASSISTANT_RESPONSES": "0",
    "OTEL_LOG_TOOL_CONTENT": "0",
    "OTEL_LOG_RAW_API_BODIES": "0",
    "CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH": "61440",

    "OTEL_METRICS_INCLUDE_SESSION_ID": "true",
    "OTEL_METRICS_INCLUDE_VERSION": "true",
    "OTEL_METRICS_INCLUDE_ACCOUNT_UUID": "false",
    "OTEL_METRICS_INCLUDE_ENTRYPOINT": "true",
    "OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES": "true",
    "OTEL_RESOURCE_ATTRIBUTES": "service.namespace=dev-tooling",

    "CLAUDE_CODE_PROPAGATE_TRACEPARENT": "1"
  }
}
```

The groups after the essentials: export cadence, which content is captured, which
attributes ride on metrics and events, and trace-context propagation. Metrics go out
every 60 seconds, the default; dashboards don't need more points. The content limit
stays at its 60 KB default, sized for backends that cap attribute values at 64 KB.
The account UUID is off because `user.id` and `user.email` already identify the
user. Set `service.namespace` to your team's name. Delete what you don't want; the
[docs](https://code.claude.com/docs/en/monitoring-usage) describe every variable.

Claude Code hands each Bash command a `TRACEPARENT`, so the command's spans can join
the session's trace; `CLAUDE_CODE_PROPAGATE_TRACEPARENT` keeps that on behind a custom
`ANTHROPIC_BASE_URL`. Claude Code doesn't pass `OTEL_*` variables to those commands,
so a tool also needs the endpoint, for example from a SessionStart hook that writes
exports to `CLAUDE_ENV_FILE`. The tool has to speak OpenTelemetry itself or run under
a wrapper such as otel-cli.

In Bronto, `service.namespace` names the collection, so the logs land in
`dev-tooling/claude-code`.

</div>

Use an API key that can only ingest. The file can't expand shell variables, so the
key sits there in plain text; to keep it out, set `otelHeadersHelper` to a script
that prints the headers as JSON, for example one that reads the key from the macOS
keychain. `x-bronto-dataset` names the dataset.

In traces, `user.email`, `session.id` and the `vcs.*` repository attributes are span
attributes, not resource attributes: filter on `Span:user.email`, not
`Resource:user.email`.

</div>
<div class="ship ship-collector">

<div class="knob-tabs">
  <button data-knob="basic" aria-pressed="true">Essentials</button>
  <button data-knob="full" aria-pressed="false">+15 more options</button>
</div>

<div class="knob-basic">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4318",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1"
  }
}
```

</div>
<div class="knob-full">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4318",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1",

    "OTEL_METRIC_EXPORT_INTERVAL": "60000",
    "OTEL_LOGS_EXPORT_INTERVAL": "5000",
    "OTEL_TRACES_EXPORT_INTERVAL": "5000",

    "OTEL_LOG_USER_PROMPTS": "0",
    "OTEL_LOG_ASSISTANT_RESPONSES": "0",
    "OTEL_LOG_TOOL_CONTENT": "0",
    "OTEL_LOG_RAW_API_BODIES": "0",
    "CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH": "61440",

    "OTEL_METRICS_INCLUDE_SESSION_ID": "true",
    "OTEL_METRICS_INCLUDE_VERSION": "true",
    "OTEL_METRICS_INCLUDE_ACCOUNT_UUID": "false",
    "OTEL_METRICS_INCLUDE_ENTRYPOINT": "true",
    "OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES": "true",
    "OTEL_RESOURCE_ATTRIBUTES": "service.namespace=dev-tooling",

    "CLAUDE_CODE_PROPAGATE_TRACEPARENT": "1"
  }
}
```

The groups after the essentials: export cadence, which content is captured, which
attributes ride on metrics and events, and trace-context propagation. Metrics go out
every 60 seconds, the default; dashboards don't need more points. The content limit
stays at its 60 KB default, sized for backends that cap attribute values at 64 KB.
The account UUID is off because `user.id` and `user.email` already identify the
user. Set `service.namespace` to your team's name. Delete what you don't want; the
[docs](https://code.claude.com/docs/en/monitoring-usage) describe every variable.

Claude Code hands each Bash command a `TRACEPARENT`, so the command's spans can join
the session's trace; `CLAUDE_CODE_PROPAGATE_TRACEPARENT` keeps that on behind a custom
`ANTHROPIC_BASE_URL`. Claude Code doesn't pass `OTEL_*` variables to those commands,
so a tool also needs the endpoint, for example from a SessionStart hook that writes
exports to `CLAUDE_ENV_FILE`. The tool has to speak OpenTelemetry itself or run under
a wrapper such as otel-cli.

</div>

This assumes a Collector listening on `localhost:4318`; the
[Local Collector setup](/setup/#collector) shows how to start one.

</div>
<div class="ship ship-custom">

This uses the endpoint and auth header you saved in the
[setup guide](/setup/#custom).

<div class="knob-tabs">
  <button data-knob="basic" aria-pressed="true">Essentials</button>
  <button data-knob="full" aria-pressed="false">+15 more options</button>
</div>

<div class="knob-basic">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_HEADERS": "YOUR_AUTH_HEADER=YOUR_AUTH_VALUE",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "YOUR_OTLP_ENDPOINT",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1"
  }
}
```

</div>
<div class="knob-full">

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_HEADERS": "YOUR_AUTH_HEADER=YOUR_AUTH_VALUE",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "YOUR_OTLP_ENDPOINT",

    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_RESOURCE_INCLUDE_HOST": "1",

    "OTEL_METRIC_EXPORT_INTERVAL": "60000",
    "OTEL_LOGS_EXPORT_INTERVAL": "5000",
    "OTEL_TRACES_EXPORT_INTERVAL": "5000",

    "OTEL_LOG_USER_PROMPTS": "0",
    "OTEL_LOG_ASSISTANT_RESPONSES": "0",
    "OTEL_LOG_TOOL_CONTENT": "0",
    "OTEL_LOG_RAW_API_BODIES": "0",
    "CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH": "61440",

    "OTEL_METRICS_INCLUDE_SESSION_ID": "true",
    "OTEL_METRICS_INCLUDE_VERSION": "true",
    "OTEL_METRICS_INCLUDE_ACCOUNT_UUID": "false",
    "OTEL_METRICS_INCLUDE_ENTRYPOINT": "true",
    "OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES": "true",
    "OTEL_RESOURCE_ATTRIBUTES": "service.namespace=dev-tooling",

    "CLAUDE_CODE_PROPAGATE_TRACEPARENT": "1"
  }
}
```

The groups after the essentials: export cadence, which content is captured, which
attributes ride on metrics and events, and trace-context propagation. Metrics go out
every 60 seconds, the default; dashboards don't need more points. The content limit
stays at its 60 KB default, sized for backends that cap attribute values at 64 KB.
The account UUID is off because `user.id` and `user.email` already identify the
user. Set `service.namespace` to your team's name. Delete what you don't want; the
[docs](https://code.claude.com/docs/en/monitoring-usage) describe every variable.

Claude Code hands each Bash command a `TRACEPARENT`, so the command's spans can join
the session's trace; `CLAUDE_CODE_PROPAGATE_TRACEPARENT` keeps that on behind a custom
`ANTHROPIC_BASE_URL`. Claude Code doesn't pass `OTEL_*` variables to those commands,
so a tool also needs the endpoint, for example from a SessionStart hook that writes
exports to `CLAUDE_ENV_FILE`. The tool has to speak OpenTelemetry itself or run under
a wrapper such as otel-cli.

</div>

The endpoint is the base URL of your OTLP HTTP endpoint, without `/v1/traces`; Claude
Code appends the per-signal paths itself.

</div>

For a whole organisation, put the same `env` block into Claude Code's managed
settings file: `/Library/Application Support/ClaudeCode/managed-settings.json` on
macOS; the [docs](https://code.claude.com/docs/en/monitoring-usage) list the other
platforms.

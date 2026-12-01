---
title: 'Pulumi can trace every deploy'
tool: 'Pulumi'
episode: 15
description: 'The Pulumi CLI has OpenTelemetry built in. One flag on pulumi up exports the whole deploy as a trace, with every provider in it.'
takeaway: '80 teams took 2m 46s, not the two minutes you would expect. The trace put 133.6 s of it on saving the state file.'
signals: ['traces']
docs: 'https://www.pulumi.com/docs/iac/cli/commands/pulumi_up/'
verified: '2026-11-26'
video: 'https://www.youtube-nocookie.com/embed/45ZvrwXWui4'
hidden: true
---

## Switch it on

Add the `--otel-traces` flag to the `pulumi up` line in `bin/deploy`, the script your CI
runs. The next deploy is one trace, with the CLI, the language host and every provider in it.

<div class="ship ship-bronto">

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
OTEL="https://ingestion.eu.bronto.io"
OTEL+="?x-bronto-api-key=$BRONTO_API_KEY"
OTEL+="&x-bronto-dataset=pulumi"
pulumi up --stack production \
  --yes --skip-preview \
  --otel-traces "$OTEL"
```

</div>
<div class="ship ship-collector">

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
pulumi up --stack production \
  --yes --skip-preview \
  --otel-traces "http://localhost:4318"
```

This assumes a Collector listening on `localhost:4318`; the
[Local Collector setup](/setup/#collector) shows how to start one.

</div>
<div class="ship ship-custom">

This uses the endpoint and auth header you saved in the
[setup guide](/setup/#custom). Pulumi turns query parameters into headers and decodes
them, so `jq` percent-encodes the header first; a raw `+`, `&` or `#` would change it.

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
OTEL="YOUR_OTLP_ENDPOINT"
OTEL+="?$(jq -rn --arg h 'YOUR_AUTH_HEADER' --arg v 'YOUR_AUTH_VALUE' '"\($h|@uri)=\($v|@uri)"')"
pulumi up --stack production \
  --yes --skip-preview \
  --otel-traces "$OTEL"
```

</div>

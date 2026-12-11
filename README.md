# Listready MCP directory check

Check your remote MCP server against the **Claude** and **ChatGPT** directory guidelines on every push or pull request, and see the findings as GitHub code scanning alerts. It runs [`@listready/cli`](https://www.npmjs.com/package/@listready/cli), so the action and the CLI always report the same thing.

Catch missing tool annotations, tools that mix reads and writes, vague errors and a privacy policy that 404s before a reviewer does. [listready.dev](https://listready.dev)

## Usage

```yaml
name: listready
on: [push, pull_request]
permissions:
  contents: read
  security-events: write   # for the code scanning upload
jobs:
  listready:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kundlatsch/listready-action@v0.1.0
        with:
          url: https://mcp.example.dev/mcp
          privacy-policy: https://example.dev/privacy
          token: ${{ secrets.LISTREADY_TEST_TOKEN }}   # only for servers behind OAuth
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `url` | (required) | Public MCP endpoint (Streamable HTTP). |
| `directories` | `claude,chatgpt` | Directories to check. |
| `privacy-policy` | | Privacy policy URL (rule C12). |
| `token` | | Test bearer token, from a secret. Passed to the CLI as `LISTREADY_TOKEN`, never as a command-line argument. Use a test account. |
| `fail-on` | `fail` | Fail the job at this verdict: `fail`, `review` or `never`. |
| `upload-sarif` | `true` | Upload the report to code scanning. Needs `security-events: write`. Private repositories need GitHub Advanced Security for this; otherwise set it to `false` and read the log. |
| `source-file` | `README.md` | Repository file the alerts attach to. |
| `cli-version` | `latest` | `@listready/cli` version to run. Pin it for reproducible builds. |

## Outputs

| Output | Description |
|---|---|
| `sarif-file` | Path of the SARIF report. |
| `exit-code` | CLI exit code: 0 ok, 1 a verdict reached `fail-on`, 2 usage error. |

## Rules

Each finding links to its rule, the directory guideline it comes from and how to fix it. See the [rule list](https://listready.dev/#rules) or run `npx @listready/cli rules`.

Passing does not guarantee a directory will approve your connector. Listready is independent and is not affiliated with Anthropic or OpenAI.

## License

MIT

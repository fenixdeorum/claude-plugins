# medicaid

Lets Claude Code explore US Medicaid and CHIP open data from [data.medicaid.gov](https://data.medicaid.gov)
and the Medicaid datasets on [data.cms.gov](https://data.cms.gov): enrollment, eligibility renewals,
managed care, drug prices (NADAC), drug use and spending, opioid prescribing and quality measures.

It runs the [`medicaid-mcp`](https://pypi.org/project/medicaid-mcp/) server on your own computer. It
reads only public data and needs no account or API key.

## Install

You need [uv](https://docs.astral.sh/uv/). Download the server once first, so Claude Code doesn't wait
for it. Press Ctrl-C to stop it.

```bash
uvx medicaid-mcp@0.2.0
```

Then:

```bash
claude plugin marketplace add fenixdeorum/claude-plugins
claude plugin install medicaid@fenixdeorum
```

Start a new Claude Code session and ask, for example, "How has Ohio's Medicaid enrollment changed over
the last year?"

If you added the server yourself with `claude mcp add`, that copy is used instead of the plugin's.
Remove it to use the plugin: `claude mcp remove --scope user medicaid`.

## Update

```bash
claude plugin marketplace update fenixdeorum
claude plugin update medicaid@fenixdeorum
```

More on the [docs page](https://annalulushi.com/projects/medicaid-mcp/).

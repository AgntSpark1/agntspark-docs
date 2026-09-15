# AgntSpark Documentation

User documentation for the AgntSpark AI agent hosting platform: getting
started, guides, the runtime contract, the REST API, plans and architecture.

Everything here describes what the platform does today. When a feature
changes in `agntspark-gateway`, `agntspark-core`, `agntspark-sdk` or
`agntspark-templates`, update the matching page.

The site is intended for `docs.agntspark.com` but isn't published yet.

## Local development

```bash
pip install mkdocs mkdocs-material
mkdocs serve        # http://localhost:8000
mkdocs build --strict
```

## Structure

```
docs/
├── index.md
├── getting-started/   # quick start; API keys, SDK and CLI
├── guides/            # templates, custom images, access keys, scaling
├── reference/         # runtime contract, REST API, plans and usage
└── architecture/      # how the platform runs
```

## License

MIT — © 2026 AgntSpark LLC

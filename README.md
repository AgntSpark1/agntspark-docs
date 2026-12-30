# AgntSpark Documentation

User documentation for the AgntSpark agent hosting platform: getting
started, platform behaviour, guides, the runtime contract, the REST API,
plans, billing and architecture.

Everything here describes what the platform does today, as implemented in
`agntspark-gateway`, `agntspark-core`, `agntspark-sdk`, `agntspark-console`
and `agntspark-templates`. When a feature changes in one of those
repositories, update the matching page.

The site is intended for `docs.agntspark.com`. GitHub Pages currently
publishes it from `main`.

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
├── getting-started/   # quick start; API keys, SDK, CLI; console
├── platform/          # hosting, runtime, models, tools, memory, security
├── guides/            # templates, custom images, access keys, scaling
├── reference/         # runtime contract, REST API, plans and billing
└── architecture/      # how the platform runs; capability matrix
```

## License

MIT — © 2026 AgntSpark LLC

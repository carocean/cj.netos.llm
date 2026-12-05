# ECM Suite Multi-LLM Adapter

**Version:** 0.1.0. This is an independent ECM suite project, not an ECM core submodule.
Keep documentation and code on the same Git tag. See the [changelog](CHANGELOG.md).

Choose a registered provider and model through one Java interface. Failures never silently
send source or prompts to a different provider. This release includes non-streaming, text-only
adapters for OpenAI Chat Completions and Claude Messages plus an interface for local providers.
It does not require ECM core, store credentials, or implement tool calls or live-account tests.

## Quickstart

Use a full Java 8 JDK and Gradle 6.9.4 at this repository root:

```bash
gradle --no-daemon check
gradle --no-daemon checkModelProtocols --args=--loopback
```

These checks do not use paid APIs. The first verifies request and response contracts.
The second also exercises the HTTP transport on loopback.

## Guides

- [Provider configuration and limits](docs/PROVIDERS.md)
- [Java API and local example](docs/API.md)

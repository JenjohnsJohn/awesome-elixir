# Awesome Elixir

A curated, tested route from Elixir fundamentals to observable OTP applications.

> This is an independent learning resource, not an official project of the framework or language maintainers.

## Who this is for

Developers who want a small, production-minded Elixir learning path.

## Decision notes

- Immutable data and pattern matching make transformations easy to reason about.
- OTP supplies supervision, processes, and fault-isolation primitives.
- Mix and ExUnit provide a cohesive build and test workflow.

## Practical exercise

Create a Mix application containing a supervised GenServer-backed counter. Define a public API, test normal and restart behaviour with ExUnit, and document which state must survive a process restart.

### Review checklist

- [ ] Inputs are validated at the transport boundary.
- [ ] Error responses are intentional and covered by tests.
- [ ] Framework-specific state does not leak into the domain layer without a reason.
- [ ] Shutdown, timeouts, logging, and sensitive-data handling are documented.
- [ ] A small load test reflects the expected payload and middleware stack.

## Curated official resources

| Resource | Link |
|---|---|
| Elixir documentation | [Open](https://elixir-lang.org/docs.html) |
| Getting started | [Open](https://elixir-lang.org/getting-started/introduction.html) |
| Mix and OTP guide | [Open](https://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html) |
| Elixir source | [Open](https://github.com/elixir-lang/elixir) |

The machine-readable version is in [resources.json](resources.json). Each entry records why it belongs in the path and when it was last reviewed.

## Verify the directory

Requires Node.js 20 or newer. No packages are installed and the check does not make network requests.

```bash
npm test
```

The test checks the resource schema, unique HTTPS URLs, README coverage, project-specific notes, and required community files.

## Limitations

- This guide does not replace the language and OTP reference manuals.
- A GenServer is not automatically the right boundary for every piece of state.
- Distributed Erlang adds operational and security decisions beyond local supervision.
- Links are curated, not mirrored; upstream pages can move between review cycles.
- Inclusion is based on practical usefulness and official provenance, not sponsorship.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for link and content proposals. Please use [SECURITY.md](SECURITY.md) for private vulnerability reports. This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).

## License

MIT © 2026 Jen Johns John. See [LICENSE](LICENSE).

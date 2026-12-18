# Why

[![build](https://github.com/please-behave/why/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/please-behave/why/actions/workflows/ci.yml) [![license](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-3949ab.svg)](https://polyformproject.org/licenses/noncommercial/1.0.0/)

The shared Why of Please Behave holds its product principles, shared decisions and visual identity. Each component repository owns its own Why. Please Behave follows the [Why approach](https://github.com/why-first/why), which defines the artifact schemas, cross-repository references and the repository declaration.

## Layout

The [product Why](why/README.md) holds the principles and decisions shared across Please Behave. The [repository declaration](why/repository.yaml) records the repository identities used by shared artifacts.

## Repositories

| Repository | Responsibility |
|---|---|
| [Command-line interface](https://github.com/please-behave/cli) | The `please` executable handles configuration, checks, reviews and reports. |
| [GitHub Action](https://github.com/please-behave/action) | Installs and invokes the CLI. |
| [Gateway](https://github.com/please-behave/gateway) | Authenticates senders, validates attestations and forwards them to the ledger. |
| [GitHub Collector](https://github.com/please-behave/github-collector) | Reports repository inventory and default-branch heads to the ledger. |
| [Ledger](https://github.com/please-behave/ledger) | Stores attestations and serves them for reading. |
| [Cockpit](https://github.com/please-behave/cockpit) | Shows reported attestations to authorized viewers. |
| [Shared Why](https://github.com/please-behave/why) | Holds the product principles, shared decisions and visual identity. |

See the [repository declaration](why/repository.yaml) for the aliases assigned to these sources.

## Documents

- [Product](why/README.md): purpose, principles and the decisions that span components.
- [Visual identity](brand/README.md) documents the shared logo and brand tokens.
- [Interface palette](brand/palette.md) defines the shared interface tokens and verified contrast pairings.
- [Interface principles](brand/interface-principles.md) govern how Please Behave web views are organized and reviewed.
- [Personas](personas/README.md) describe the people the cockpit is built for and what each of them wants to see and do.
- [Cockpit restructure](restructure/cockpit.md) is the temporary target picture for restructuring the cockpit by what people ask.

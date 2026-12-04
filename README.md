<p align="center"><img src="https://raw.githubusercontent.com/mdgascar/.github/main/profile/assets/mark.png" alt="md.gascar" width="72"></p>

# malagasy-address-spec

The shared contract behind malagasy-address: the regions, districts, communes and fokontany of
Madagascar with an official source, and the test vectors every language port must pass.

[![CI](https://github.com/mdgascar/malagasy-address-spec/actions/workflows/ci.yml/badge.svg)](https://github.com/mdgascar/malagasy-address-spec/actions/workflows/ci.yml)

Spec version: see [`VERSION`](VERSION) · releases are tagged `vX.Y.Z`.

## Modules

| Module                             | What it does                                                   |
| ---------------------------------- | -------------------------------------------------------------- |
| [places](modules/places/README.md) | Regions, districts, communes and fokontany: find, list, search |

The folder holds:

- `README.md`: rules in plain words, sources, recorded disagreements
- `data.yaml`: the data, with its `source:` and `checked:` date
- `schema.json`: JSON Schema for `data.yaml`
- `tests.yaml`: shared test vectors (the contract)

Error codes shared by every language live in [`errors.yaml`](errors.yaml); the JSON Schemas
for sources, vectors and errors live in [`schemas/`](schemas).

```text
VERSION              spec version, tagged vX.Y.Z on release
errors.yaml          error codes shared by every language
modules/<name>/      README.md · data.yaml · schema.json · tests.yaml
schemas/             source, tests and errors JSON Schemas
tools/               validate, stale-data, style-check, new-module (dev only)
```

## Implementations

| Language   | Repository                                                               | Package                                  |
| ---------- | ------------------------------------------------------------------------ | ---------------------------------------- |
| JavaScript | [malagasy-address-js](https://github.com/mdgascar/malagasy-address-js)   | `@mdgascar/places` on npm                |
| PHP        | [malagasy-address-php](https://github.com/mdgascar/malagasy-address-php) | `mdgascar/malagasy-address` on Packagist |

Each implementation includes this repository as a git submodule at `spec/`, pinned to a spec
commit. A port is done when it passes every vector. Want another language? Open a
[new-language issue](https://github.com/mdgascar/malagasy-address-spec/issues/new/choose).

## Data and licence

The place data comes from the OCHA COD-AB for Madagascar and is published under CC BY-IGO: keep
the attribution in [`NOTICE`](NOTICE). The code and the rules are MIT.

## Known bugs

None.

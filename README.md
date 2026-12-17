<div align="center">

<img src="snap/gui/firecrawl.png" alt="Firecrawl logo" width="128" />

# Firecrawl Local

**Scrape, crawl and map websites from your terminal.**

[![firecrawl](https://snapcraft.io/firecrawl/badge.svg)](https://snapcraft.io/firecrawl)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Firecrawl Local](https://github.com/firecrawl/firecrawl/tree/main/apps/local), the standalone Firecrawl engine.

</div>

---

## Getting Started

<a href="https://snapcraft.io/firecrawl"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install firecrawl
firecrawl scrape https://example.com --markdown
```

Run `firecrawl serve` to use the local API at `http://127.0.0.1:3002` while the process is running.

## Configure

Use `firecrawl --help` for available commands. The snap keeps login and configuration data under `~/snap/firecrawl/common/.config`.

Search uses Firecrawl Cloud. For a single scrape that cannot load locally, the upstream default also allows a cloud fallback. Set `FIRECRAWL_CLOUD=off` for local-only requests or `FIRECRAWL_CLOUD=search` to allow search only.

To write crawl output to external storage, first run `sudo snap connect firecrawl:removable-media`.

## Limitations

- Local browser rendering and screenshots require Chromium and are unavailable. Static pages, document parsing and the local API still work.
- The built-in `mcp` command needs Node.js and `init` looks for host client settings. Use the local HTTP API from an external client.
- This packages Firecrawl Local. The full self-hosted server and its database, queue and workers are separate.

## Build

The recipe builds the [published Firecrawl Local crate](https://crates.io/crates/firecrawl-local) from source.

```bash
git clone https://github.com/sidalit/firecrawl-snap.git
cd firecrawl-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/firecrawl-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/firecrawl/firecrawl/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/firecrawl-snap/blob/main/LICENSE).

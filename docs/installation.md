# Installation

| Environment | Command |
|---|---|
| Rust / Cargo | `cargo add cbcp` |
| Node.js / npm | `npm install @corbet-labs/cbcp` |
| pnpm | `pnpm add @corbet-labs/cbcp` |
| Yarn | `yarn add @corbet-labs/cbcp` |
| Bun | `bun add @corbet-labs/cbcp` |
| Deno | `deno add jsr:@corbet-labs/cbcp` |
| Python / pip | `python -m pip install cbcp` |
| Python / uv | `uv add cbcp` |

Both JavaScript packages have zero dependencies. The npm package ships compiled
ESM (`import`), CommonJS (`require`) and TypeScript declarations for both module
modes, so plain Node.js 20+, Bun, bundlers and browsers load it without a
TypeScript loader. The JSR package publishes the `.ts` sources, which Deno
imports directly. Python 3.10+. Typst consumers vendor `typst/cbcp.typ`
alongside its notice, following the family snapshot practice.

Releases are uploaded to crates.io, npm and PyPI by the release route; JSR can trail
them. The Typst package is not on Typst Universe; the `typst-package` check builds its
`@local` archive (`cbcp-X.Y.Z-typst.tar.gz`), which is not a release file.

<p align="center">
  <a href="https://ethannov56.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
      <img src="assets/banner-light.svg" alt="EthanNOV56 — ethannov56.dev" width="100%">
    </picture>
  </a>
</p>

### `01` · Numerical & Quant Stack

Layered pure-Rust foundations for numerical linear algebra, tree ensembles, statistical computing, and quantitative research.

<p align="center">
  <a href="https://ethannov56.dev/#numerical">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg">
      <img src="assets/stack-light.svg" alt="Stack topology: LinearSpan powers ArborSum and is migrating underneath StatOxide and alfa.rs; ArborSum powers StatOxide and alfa.rs; StatOxide powers alfa.rs." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <sub>Solid arrows indicate active dependencies; dashed arrows indicate in-progress migrations onto LinearSpan.</sub>
</p>

| Layer | Project | Focus | Links |
| :--- | :--- | :--- | :--- |
| `00`&nbsp;·&nbsp;Foundation | [**LinearSpan**](https://github.com/EthanNOV56/LinearSpan) | Dense, sparse, and banded linear algebra in pure Rust — dual layouts, zero-allocation hot loops, AVX2+FMA kernels, and no third-party dependencies by default. | [Docs](https://linearspan.ethannov56.dev) · [crates.io](https://crates.io/crates/linearspan) |
| `01`&nbsp;·&nbsp;Trees | [**ArborSum**](https://github.com/EthanNOV56/ArborSum) | Tree models in pure Rust built on LinearSpan — histogram GBDT, Random Forest, ExtraTrees, Isolation Forest, exact TreeSHAP, and LightGBM/XGBoost codecs. | [Docs](https://arborsum.ethannov56.dev) · [crates.io](https://crates.io/crates/arborsum) |
| `02`&nbsp;·&nbsp;Statistics | [**StatOxide**](https://github.com/EthanNOV56/StatOxide) | Statistical computing in pure Rust built on ArborSum (migrating onto LinearSpan) — composable inference, zero-copy Python & native R surfaces, and the `so-r2` R-to-Rust compiler. | [Docs](https://statoxide.ethannov56.dev) · [crates.io](https://crates.io/crates/statoxide) · [PyPI](https://pypi.org/project/statoxide/)<br>[r&#8209;statoxide](https://github.com/EthanNOV56/r-statoxide) · [R&#8209;universe](https://ethannov56.r-universe.dev) |
| `03`&nbsp;·&nbsp;Quant | [**alfa.rs**](https://github.com/EthanNOV56/alfa.rs) | Point-in-time quantitative research built on ArborSum and StatOxide (migrating onto LinearSpan) — factor mining, convex portfolio optimization, and realistic execution with zero-copy Python bindings. | [Docs](https://alfars.ethannov56.dev) · [crates.io](https://crates.io/crates/alfars) · [PyPI](https://pypi.org/project/alfars/) |

### `02` · AI Systems

Full-stack AI-native companion architecture with continuous memory, strict privacy boundaries, and Extended MCP tooling.

| Project | Focus | Links |
| :--- | :--- | :--- |
| [**Silian**](https://github.com/EthanNOV56/Silian) | Full-stack AI-native companion platform in pure Rust — continuous cross-channel life history, strict privacy boundaries, multi-model hot-switching, single-binary Vue 3 Admin WebUI, and Extended MCP plugins. | <!-- [Docs](https://silian.ethannov56.dev) · -->[Repo](https://github.com/EthanNOV56/Silian)<br>[Plugin&nbsp;·&nbsp;Divination](https://github.com/EthanNOV56/silian-plugin-divination)<br>[Plugin&nbsp;·&nbsp;Minecraft](https://github.com/EthanNOV56/silian-plugin-minecraft) |

### Earlier Systems in Rust

- [**xvrsix**](https://github.com/EthanNOV56/xvrsix) — MIT 6.S081 xv6 operating system rewritten in Rust
- [**rs144**](https://github.com/EthanNOV56/rs144) — Stanford CS144 TCP/IP networking stack rewritten in Rust
- [**burstub**](https://github.com/EthanNOV56/burstub) — CMU 15-445 BusTub relational database rewritten in Rust

---

<p align="center">
  <a href="https://ethannov56.dev"><strong>ethannov56.dev</strong></a> &nbsp;·&nbsp;
  <a href="https://crates.io/users/EthanNOV56">crates.io</a> &nbsp;·&nbsp;
  <a href="https://pypi.org/user/EthanNOV56/">PyPI</a> &nbsp;·&nbsp;
  <a href="https://ethannov56.r-universe.dev">R-universe</a>
</p>

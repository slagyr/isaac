# 🍏 Isaac - AI Assistant, destined for the stars 🚀⭐

<img align="left" width="200" src="https://raw.githubusercontent.com/slagyr/isaac/main/isaac.png" alt="isaac" style="margin-right: 20px; margin-bottom: 10px;">

Isaac is a modular AI assistant foundation with a spaceship theme. Crews operate with persistent souls and append-only transcripts of their journeys, guided by declarative configuration rather than brittle code. Its berth system lets you extend tools, interfaces, and behaviors cleanly across surfaces while maintaining strict boundaries and verifiable history. Built for the long voyage, not the next hype cycle.

<br clear="left">

## Start here

**[Isaac Foundation](https://github.com/slagyr/isaac-foundation#readme)** has the
install guide and the quick start.

## Modules

Everything beyond the foundation is a module in its own repository.
[`modules.edn`](modules.edn) is the index: it names each module, its repository
and the version to install. Isaac reads it from here, so you can browse and
install by name:

```sh
isaac modules available
isaac modules install isaac.agent isaac.http
```

## License

MIT. See [`LICENSE`](LICENSE).

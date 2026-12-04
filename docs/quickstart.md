---
id: quickstart
title: Quickstart
sidebar_position: 1
description: Run soya:echo in five minutes.
---

# Quickstart

Download the [SoyaOS alpha release](https://github.com/soyaos/soyaos/releases/tag/v0.1.0-alpha.5)
for your platform, or run `brew install soyaos/soyaos/soyaos`. If you
install with Homebrew, use `soya` for the commands below.

## 1. Install

For example, on Apple Silicon:

```bash
curl -fL https://github.com/soyaos/soyaos/releases/download/v0.1.0-alpha.5/soya-darwin-arm64 -o soya
chmod +x soya
```

Verify:

```bash
./soya version
```

## 2. Start Solo

```bash
./soya start
```

Leave this terminal running. The OpenAI-compatible API listens on
`127.0.0.1:7474`.

## 3. Run the echo Agent

In another terminal, from the directory containing the binary:

```bash
./soya agent run echo "hello"
```

For more commands, run `./soya help`. Homebrew's
[third-party tap trust rule](https://docs.brew.sh/Tap-Trust) also applies after
the formula is repaired.

## 4. What next?

- Read [Architecture](./architecture.md) to understand Planet / Moon / Comet.
- Pick a deployment shape in [Editions](./editions.md).
- Browse the [SoyaPack v0 manifest reference](./soyapack-v0.md) to build
  your own Agent.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Fork of the n8n Self-hosted AI Starter Kit: n8n, Ollama, Qdrant and PostgreSQL in Docker Compose. Public repo.

## Commands

```bash
cp .env.example .env                        # then set the secrets
docker compose --profile cpu up -d          # or: --profile gpu-nvidia, --profile gpu-amd
```

## Architecture

- `docker-compose.yml`: `x-n8n` and `x-ollama` anchors. Ollama and its model-pull job are split by profile.
- n8n reads `.env` (required) and `OLLAMA_HOST` (default `ollama:11434`). Set it to `host.docker.internal:11434` to use Ollama on the Mac host.
- `n8n/demo-data/` holds the workflows and credentials that the `n8n-import` service loads on start.
- See also `ce-on-prem-ai`, a private variant with Open WebUI.
- Ollama (`11434`) and Qdrant (`6333`) have no authentication. Their host ports bind to `127.0.0.1` only. n8n reaches them on the `demo` network.

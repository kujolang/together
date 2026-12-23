# Kujo Together Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/together/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Together AI chat and native model services for Kujo. The current branch requires Kujo 1.4.0 or newer.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK v1.1.0.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/together@v0.2.0 \
  --alias together
kujo run /path/to/kennel/kennel.kujo -- install
export TOGETHER_API_KEY=your-key
```

## 30-second quick start

```kujo
from together import create_client, client_chat

client := create_client({})
request := {
    "model": "meta-llama/Llama-3.3-70B-Instruct-Turbo",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native layer preserves Together chat responses, tools, reasoning, vision, model metadata, and native embeddings. `client_models` returns the transport Result with the HTTP status and model-list body. `parse_stream` returns the parsed events and a `complete` flag when the provider sends the terminal marker. Images, audio, video, fine-tuning, files, and batch workflows remain provider-owned.

## AI SDK integration

`together_provider({"model": "meta-llama/Llama-3.3-70B-Instruct-Turbo"})` supplies normalized chat and streaming semantics through the compatible driver. Reasoning metadata is available in the raw response, and the driver assembles streamed tool arguments by call index.

## Authentication and security

Set `TOGETHER_API_KEY`. The native client defaults to `https://api.together.ai/v1`, requires HTTPS for overrides, and does not follow redirects. It caps responses at 8 MiB and redacts the configured credential before returning response details.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default test gate runs on offline fixtures. The installed-package check fetches the public tag and its pinned dependency. See [docs/](docs/) for implementation and Contract v1 evidence.

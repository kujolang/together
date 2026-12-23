# Changelog

## 0.2.0 - 2026-12-22

- Handle streamed replies without usage metadata and preserve tool calls.
- Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK v1.1.0.

- Require Kujo 1.4.0 for bounded native HTTP and byte-accurate streaming checks.
- Apply shared HTTPS, authentication, redirect, response size, and redaction rules to chat, embeddings, and model listing. Use Together’s documented API host.
- Preserve Together reasoning, tool turns, usage, and indexed tool fragments through the SDK driver. Reject malformed or incomplete chat responses.

## 0.1.1

- Standardized README, examples, and documentation layout.

## 0.1.0

- Initial Together client, reasoning/tool controls, and AI SDK driver.

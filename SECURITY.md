# Security

## Public security boundary

The BeachFinder MCP is a public, stateless, read-only discovery interface. It does not expose administrative operations, user accounts, provider contacts, moderation data or credentials.

- No booking, messaging, profile claim, moderation or write tools.
- No Supabase service-role credential in the MCP client or public repository.
- Strict input schemas, result caps, request-size limits, timeouts and distributed rate limiting.
- Provider output is limited to name, category, approximate public location and BeachFinder URL.
- Community output is aggregated and anonymous.
- Exact consented coordinates are never stored in application logs.
- Tool output never declares swimming safe.

## Reporting a vulnerability

Email `contact@getbeachfinder.com` with the subject `BeachFinder MCP security`. Include the affected URL, a reproducible description and the potential impact. Do not include live credentials or private user data.

Please allow a reasonable period for investigation before public disclosure. BeachFinder may temporarily disable an affected tool while a report is assessed.

## Repository scope

This repository contains only public manifests, documentation and marketing assets. It intentionally contains no server implementation, secret, private key, environment file, deployment token or automated publishing workflow.

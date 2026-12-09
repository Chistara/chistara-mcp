# Changelog

Versions follow the MCP Registry entry `ai.hoghogh/chistara` and the server's `serverInfo.version`.

## 1.4.0 — 2026-12-09
- The corpus figures follow the corpus: `search_law_articles` and the registry entry say 91,000+ articles and notes
  (was 70,000+). The library also holds 17,000+ laws and regulations, 21,000+ advisory opinions and 20,000+ official
  circulars and resolutions. Tools otherwise unchanged. The registry entry is published with the next release.

## 1.3.1 — 2026-12-09
- Registry entry: the description names Iranian law and the corpus (70,000+ articles and notes, 50,000+ court rulings,
  advisory opinions, circulars, 14 calculators) and says that tool calls need a paid account. Tools unchanged.
- Earlier registry versions are marked deprecated.

## 1.3.0 — 2026-11-17
- `calculate_delay_penalty` takes `from_judgment` and `payments`: what is still owed on a final judgment whose damages
  were fixed to a month on or after 1400/01, on one Central Bank index table.

## 1.2.0 — 2026-11-16
- `calculate_expert_fee` takes an optional `as_of` date for an earlier tariff.

## 1.1.1 — 2026-11-13
- **Sign in with OAuth:** `https://hoghogh.ai/mcp/connect` — Claude and ChatGPT connect by signing in to Chistara
  (OAuth 2.1, PKCE, dynamic client registration); no personal link to copy. `/mcp` and personal links keep working.
- The registry entry links this repository. Tools unchanged.

## 1.1.0 — 2026-10-27
- Tool calls need the user's personal connection link (a Chistara account with credit); tool listing stays public.
- The optional `Authorization: Bearer <token>` header is documented in the registry entry.
- 23 tools, all read-only.

## 1.0.0 — 2026-08-13
- First listing in the official MCP Registry.

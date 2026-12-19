# Pluxt Shop

Pluxt Shop is a local, self-hosted set of OpenCode skills for organizing personal used-item listings and managing their publication on marketplaces.

## Purpose

The project helps a single user:

- keep product facts and photos in local folders;
- prepare marketplace-specific titles, descriptions and attributes;
- review a complete preview before any external action;
- publish only after explicit confirmation;
- record listing IDs, URLs, status and operation history;
- pause or close linked listings when an item is reserved or sold.

## Mercado Livre integration

Mercado Livre operations use a locally configured MCP server connected to the official seller API through OAuth. The intended capabilities are listing creation, consultation, updates, pausing, reactivation and closing.

Credentials and OAuth tokens remain outside the project. The integration never publishes, edits or closes a listing silently.

## Security

- Personal, single-user use.
- No passwords or tokens in the repository.
- Explicit preview and confirmation before write operations.
- No automatic retry after an uncertain external result.
- No CAPTCHA bypass or bulk publishing.
- Local Markdown files remain the source of truth.

## Interface

Pluxt Shop is operated through natural-language requests in OpenCode. It has no public SaaS, payment processing, buyer messaging automation or hosted user database.

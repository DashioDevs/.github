<a href="https://dashio.net/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logo-white.webp">
    <img src="./logo-black.webp" alt="Dashio" width="160">
  </picture>
</a>

European software for compliance, domains and marketing, with transparent pricing and a focus on usability.

We’re a small team in Stuttgart, Germany. We build three products you can use independently.

| Product | What you can do |
| --- | --- |
| [Compliance Portal](https://dashio.net/solutions/compliance) | Assign an owner to an access review, link evidence to ISO 27001 controls and export a review snapshot for your auditor. |
| [Domains](https://dashio.net/solutions/domains) | Register or transfer domains, manage DNS records and track upcoming renewals. |
| [Marketing Portal](https://dashio.net/solutions/marketing) (Open Beta) | Reuse UTM presets for campaign links, generate QR codes and publish company email signatures. |

## Public API (beta)

Use the [Dashio API](https://docs.dashio.net/developers) to update DNS records, manage compliance risks or generate QR codes from your own tools. Each API token grants specific permissions in one workspace, which we call a Space.

To list domains and their expiration dates, [create a token](https://docs.dashio.net/developers/quickstart) with the `domains:read` scope and call `GET /api/v1/domains`.

[API reference](https://docs.dashio.net/api/reference) · [OpenAPI specification (JSON)](https://docs.dashio.net/openapi.json)

## MCP server

[Connect ChatGPT or Claude](https://docs.dashio.net/guides/ai-integrations) to our hosted MCP server at `https://app.dashio.net/mcp`. Sign in with OAuth, choose a Space and grant the permissions you need.

With read access to compliance risks, you can ask “Which risks are still open, and how did we score them?”

---

We develop most of Dashio in private repositories. Our [public roadmap](https://dashio.net/roadmap) includes plans for a Terraform provider.

[Website](https://dashio.net/) · [Documentation](https://docs.dashio.net/) · [Imprint](https://dashio.net/legal/imprint) · [Privacy](https://dashio.net/legal/privacy-policy)

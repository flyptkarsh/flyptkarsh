# Patrick Karsh

**Founder at [6767 Publishing](https://6767publishing.com/). I build products from the user’s first question through the software that makes the answer useful.**

My work connects product definition, application architecture, data models, and delivery. I build web applications, APIs, browser extensions, and interfaces for AI assistants. I focus on decisions that let a product keep improving after its first release.

## What I’m building

### 6767 Publishing: eight publications, shared infrastructure

A network of specialist travel tools and news products. The platform combines separate Next.js frontends with a shared Go API and PostgreSQL, while keeping each publication’s domain rules explicit.

- **Travel research:** [Lounge Frog](https://www.loungefrog.com/) for airport lounges and access; [Cruises Frog](https://www.cruisesfrog.com/) for ships, deck plans and ports; [Points Frog](https://www.pointsfrog.com/) for rewards and calculators; [Seats Frog](https://www.seatsfrog.com/) for aircraft layouts; and [Stays Frog](https://www.staysfrog.com/) for cities and neighborhoods.
- **News and data:** [567politics](https://www.567politics.com/), [567 Business](https://www.567business.com/), and [567 Movies](https://www.567movies.com/). The [startup funding directory](https://www.567business.com/funding) connects founders with sourced investor, grant, and accelerator profiles.

[Read the platform architecture case study](https://patrickkarsh.hashnode.dev/eight-sites-one-go-api-how-i-structure-6767-publishing).

The architectural question is where reuse stops helping. Shared publishing mechanics belong together; lounge eligibility, a political position, and a film’s source ratings need their own models.

### Public code you can inspect

- **[SEO/GEO Frog](https://github.com/flyptkarsh/seo-geo-frog):** an open-source Chrome side-panel auditor for SEO, structured data, AI-search signals, speed, and JavaScript diagnostics. Inspect the evidence model, navigation-race handling, regression tests, and [contribution workflow](https://github.com/flyptkarsh/seo-geo-frog/blob/main/CONTRIBUTING.md). [Explore the product](https://6767publishing.com/seo-geo-frog).
- **[Drive Doc Intel](https://github.com/flyptkarsh/drive-doc-intel):** a document-intelligence prototype connecting Drive documents, structured extraction, PostgreSQL, and source-linked queries. Its architecture decisions, SQL guard tests, and database integration tests show the engineering boundaries; the README also states the extraction-evaluation and live-API validation limitations.
- **[Split Flap](https://github.com/flyptkarsh/split-flap):** an MIT-licensed TypeScript display component with a plain-JavaScript API, themes, and reduced-motion behavior. Documented framework, Chrome, and iOS/WebView examples show integration approaches, rather than a verified cross-platform test matrix.

### 67 Lnk: a small interface with a publishing system behind it

[67 Lnk](https://67lnk.com/) helps creators and professionals organize their work on a customizable link page. The interesting decisions include preserving edits across sessions, keeping scheduled links consistent, and giving the studio and assistant interfaces the same publishing rules. [My own page](https://67lnk.com/6767link/patrick-karsh) is a working example.

## How I work

- **Start with a complete workflow.** Define the user’s next useful action before expanding the feature list.
- **Make boundaries deliberate.** Decide what the shared platform owns, what the domain owns, and how clients can evolve.
- **Keep claims attached to evidence.** Distinguish observed, estimated, unavailable, and stale information in the product.
- **Make maintenance visible.** Explain tradeoffs, document setup, and use checks that target the behavior a change could break.

My toolkit includes Go, TypeScript/Next.js, Ruby/Rails, PostgreSQL, Chrome extension APIs, and MCP. I choose the boundary and contract before the tool.

## Engineering notes and conversations

I write about the decisions behind these products on [Hashnode](https://patrickkarsh.hashnode.dev/) and [Medium](https://patrickkarsh.medium.com/), including the [public API and assistant interfaces at Hi Energy AI](https://app.hienergy.ai/api_documentation).

For product partnerships, technical collaboration, or a conversation about what I’m building, find me on [LinkedIn](https://www.linkedin.com/in/patrickarsh/) or use [my project and contact page](https://67lnk.com/6767link/patrick-karsh).

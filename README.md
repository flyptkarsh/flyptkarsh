# Patrick Karsh

**Founder of [6767 Publishing](https://6767publishing.com/), New York.**

6767 Publishing operates a portfolio of eight specialist travel and news publications, an iOS app, three Chrome extensions, and a link-page product for creators. I lead product, architecture and engineering across the portfolio.

The publications share one platform: a single Go API and PostgreSQL database behind a separate Next.js frontend for each brand. New publications launch on infrastructure that already exists, and every improvement to the platform reaches all of them. The approach is described in [Eight sites, one Go API](https://patrickkarsh.hashnode.dev/eight-sites-one-go-api-how-i-structure-6767-publishing).

## Portfolio

### Travel

| Publication | Focus |
|---|---|
| [Lounge Frog](https://www.loungefrog.com/) | Airport lounge directory: ratings, and which cards, programs and airline statuses grant access |
| [Cruises Frog](https://www.cruisesfrog.com/) | Cruise lines, ships, deck plans and ports |
| [Points Frog](https://www.pointsfrog.com/) | Rewards programs, point valuations and calculators |
| [Seats Frog](https://www.seatsfrog.com/) | Aircraft seat maps and layouts |
| [Stays Frog](https://www.staysfrog.com/) | Cities and neighborhoods for travelers choosing where to stay |

### News and data

| Publication | Focus |
|---|---|
| [567politics](https://www.567politics.com/) | Political news, elections and profiles |
| [567 Business](https://www.567business.com/) | Business news and a [startup funding directory](https://www.567business.com/funding) of investors, grants and accelerators |
| [567 Movies](https://www.567movies.com/) | Film coverage and box office data |

### Apps and browser extensions

| Product | Platform | Focus |
|---|---|---|
| [Lounge Frog for iOS](https://apps.apple.com/us/app/lounge-frog/id6820185411) | iPhone and iPad | The lounge directory as a native app ([overview](https://6767publishing.com/lounge-frog-app)) |
| [Lounge Frog for Chrome](https://chromewebstore.google.com/detail/lounge-frog/geakkbbaekmnfljjobfccdmincldalco) | Chrome extension | Airport lounges and seat maps beside a flight search ([overview](https://6767publishing.com/lounge-frog-extension)) |
| [SEO/GEO Frog](https://chromewebstore.google.com/detail/seogeo-frog/gelomjchfbcdggifnmebalieefihegcp) | Chrome extension | Audits SEO, structured data and AI-search readiness ([overview](https://6767publishing.com/seo-geo-frog)) |
| [Overhead Flights](https://chromewebstore.google.com/detail/overhead-flights/epjlljgiolofjndmicfenieidpepkjbe) | Chrome extension | The aircraft nearest you on a split-flap board ([overview](https://6767publishing.com/overhead-flights)) |
| [67 Lnk](https://67lnk.com/) | Web | Customizable link pages for creators and professionals ([example](https://67lnk.com/6767link/patrick-karsh)) |

### Built for other companies

| Product | Platform | Focus |
|---|---|---|
| [Hi Energy AI](https://chromewebstore.google.com/detail/hi-energy-rocket/ckilomnbielchallccjmgomchhkjccdf) | Chrome extension | Built for Hi Energy AI: affiliate programs, live deals and deep links on the sites you visit |

## Open source

- **[SEO/GEO Frog](https://github.com/flyptkarsh/seo-geo-frog)**: a Chrome side-panel auditor. Core audits run locally, and each finding is presented with the evidence behind it.
- **[split-flap](https://github.com/flyptkarsh/split-flap)**: a dependency-free, MIT-licensed split-flap display component, shown below. A related board runs in production on [Seats Frog](https://www.seatsfrog.com/flights-overhead).
- **[Cracking the Coding Interview: Ruby solutions](https://github.com/flyptkarsh/Cracking-The-Coding-Interview-Ruby-Solutions)**: a long-running reference repository.

[![Split-flap departures board changing destinations](https://raw.githubusercontent.com/flyptkarsh/split-flap/main/docs/demo-black.gif)](https://github.com/flyptkarsh/split-flap)

## Operating principles

- **Shared platform, distinct products.** Publishing mechanics are built once; each publication keeps its own domain model.
- **Evidence before claims.** Data is sourced and dated, and the products show when it was last checked.
- **Complete workflows first.** Each release finishes something a reader can use before the feature list grows.

**Technology:** Go, TypeScript and Next.js, PostgreSQL, Swift, Ruby on Rails, Chrome extension APIs, Model Context Protocol (MCP).

## Contact

For partnership, investment and press enquiries, reach me on [LinkedIn](https://www.linkedin.com/in/patrickarsh/) or through [my contact page](https://67lnk.com/6767link/patrick-karsh). I write about product and engineering decisions on [Hashnode](https://patrickkarsh.hashnode.dev/) and [Medium](https://patrickkarsh.medium.com/).

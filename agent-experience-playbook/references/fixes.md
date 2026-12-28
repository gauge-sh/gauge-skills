# The 20 fixes

Numbers match the article
[20 Agent Experience Fixes Every Team Should Ship Before 2027](https://x.com/FarbodMemarian_/status/2137661743291896261).
Figures come from Gauge's coding-agent sessions. They describe those sessions,
not a guaranteed gain for any one product.

| Surface | Fixes |
| --- | --- |
| Access and rendering | 13, 15 |
| Pages and docs | 1, 2, 7, 9, 10, 14, 17 |
| Errors and URLs | 4, 16 |
| Signup and pricing | 3, 5, 11 |
| CLI, MCP, and skill | 6, 8, 12, 19 |
| Measurement | 18, 20 |

Useful commands, with the user's own URLs:

```sh
curl -sL -o page.html -w '%{http_code} %{size_download} %{url_effective}\n' "$URL"
curl -sL -o /dev/null -w '%{http_code} %{content_type}\n' "$MD_URL"
curl -sL -o /dev/null -w '%{http_code} %{content_type}\n' -H 'Accept: text/markdown' "$URL"
```

`MD_URL` is the page path without a trailing slash, plus `.md`:
`https://example.com/docs/` becomes `https://example.com/docs.md`. For the
homepage, use `https://example.com/index.md`. Never append `.md` to a bare domain.

"User decides" marks a decision to get from the user before making that fix.

## 1. Serve a markdown version of every page

24.5% of docs fetches were explicit `.md` URLs. HTML spends tokens on navigation
and scripts.

- **Check:** the key pages return `text/markdown` at their `.md` URL, and for
  `Accept: text/markdown`.
- **Fix:** convert every page automatically, not only the main ones. Use what the
  docs platform already provides, or
  [agent-readable](https://github.com/gauge-sh/agent-readable), Gauge's
  open-source package for static sites, Next.js, and Node servers.

## 2. Publish an llms.txt with real context

`llms.txt` and bundled docs were 7.1% of docs fetches. It is often the first file
an agent reads.

- **Check:** `/llms.txt` returns 200, explains the product before it lists links,
  its links resolve, and pages link to it.
- **Fix:** open with what the product does, who it is for, pricing and free tier,
  how to start, and how to fetch `.md` pages. Then list the key links, each with a
  one-line note. Avoid both a bare link dump and one huge file. Link it from every
  page. See the
  [llms.txt guide](https://www.withgauge.com/blog/how-to-write-a-good-llms-txt-file/).

## 3. Let agents sign up and get an API key without a human

Many sessions end at a signup wall, or switch to a competitor that the agent can
connect immediately.

- **Check:** follow the quickstart from no account to a first call. Note every
  step that needs a browser, an email, or a card. Do not create real accounts
  without approval.
- **Fix:** recommend a CLI command or API endpoint that creates a rate-limited free
  account and returns a working key, and build it only after approval. Suggest enough usage for a prototype, such as
  about $1 of credit. Document the flow in the quickstart, docs, and `llms.txt`.
- **User decides:** whether to add this flow, its limits and abuse controls, and how a person later claims the
  account.

## 4. Make 404 pages and API errors say what to do next

Agents guess URLs and routes from memory.

- **Check:** request a plausible wrong docs URL, an invalid API route, and a call
  with a missing or malformed ID. Look for a next step in the raw response.
- **Fix the 404 page:** keep the 404 status. Render on the server the ten most
  similar real URLs and a short summary of the likely target.
- **Fix API and MCP errors:** return deterministic, structured errors that state
  what failed, the valid route or ID format, and the endpoint or tool to call
  next. Do not expose internal details or reveal whether a private resource exists.

Example 404 body:

```
Page not found: /docs/auth/tokens
Likely target: create and rotate API keys with POST /v1/projects/{id}/keys.
You might be looking for:
- /docs/api-keys.md - Create and rotate API keys
- /docs/quickstart.md - Make a first authenticated request
```

## 5. State prices, limits, and fees in plain text

Agents read pricing in almost every vendor comparison. When the page does not
parse, they fall back on old training data.

- **Check:** every price, limit, and fee is in the raw HTML, in a real `<table>`,
  with nothing hidden behind a toggle, tooltip, or script.
- **Fix:** give each plan's price, target user, hard limits, and usage fees. Define
  words such as "unlimited". Add worked examples for metered plans, and the
  context that justifies the price. Serve a `.md` version. If pricing is custom,
  still publish what each tier includes.

## 6. Ship a CLI with an instructions command

Guidance inside the CLI stays in step with the installed version.

- **Check:** `<cli> instructions` exists, matches current behavior, and is
  mentioned in the docs, README, and skill.
- **Fix:** add the command, and update its output with every release. Point to the
  skill or MCP server where relevant. If there is no CLI, recommend one only when
  installing or configuring the product would benefit.

## 7. List every feature in a homepage FAQ

Of 30,056 marketing-page reads, the homepage took 42.9% and pricing 27.6%. All
feature and product pages together took 8.3%.

- **Check:** the homepage's raw HTML names every main feature and integration.
- **Fix:** add a server-rendered FAQ with 8 to 15 questions: what the product is,
  who it is for, its features, how it differs from the main alternatives, pricing
  and free tier, and how to start.

## 8. Make the CLI non-interactive and guide agents in --help

Agents cannot answer terminal prompts, and they read `--help` first.

- **Check:** run setup with stdin closed (`<cli> init < /dev/null`) in a temporary
  directory. It should finish, or exit with an error that names the missing flag.
- **Fix:** give every prompt a flag, so that setup and auth can run in one command.
  Accept credentials from an environment variable. Add a short "For agents"
  section to `--help` that lists the non-interactive flags and the instructions
  command.

## 9. Keep docs pages under about 50 KB

Many agent tools truncate pages near 50 KB, or pass large pages to a smaller model
that drops facts.

- **Check:** measure the served size of the most-fetched docs and pricing pages, in
  both HTML and markdown.
- **Fix:** trim example JSON, cut boilerplate repeated per language, and move long
  samples to their own pages. Put the key facts first.

## 10. Repeat key facts on every high-traffic page

Agents often read one or two pages, and a sub-agent may summarize one page with no
other context.

- **Check:** read each page alone: homepage, pricing, docs home, quickstart, main
  feature pages, and README. Each should say what the product is, what it costs,
  how to start, and what makes it different.
- **Fix:** write one short block of facts and reuse it from a shared component or
  snippet, so that the copies cannot drift.

## 11. Offer a free tier and say so plainly

When a free path is not obvious, agents often assume the product costs money and
skip it.

- **Check:** the homepage, pricing page, docs home, quickstart, and `llms.txt` all
  state the free tier and its limits.
- **Fix:** state the existing terms on each page, including "no credit card
  required" only if that is true.
- **User decides:** whether to offer a free tier, and how much it includes.

## 12. Offer both a CLI and an MCP server

Agents can install a CLI and use it in the same session, but cannot see it until
they know about it. MCP tools are visible in context, but often need a restart to
load.

- **Check:** which of the two exist, and whether the docs say when to use each.
- **Fix:** use the CLI for setup and execution, and the MCP server for discovery in
  context. Link each from the other. Building a new one is a project of its own, so
  recommend it rather than starting it unasked.

## 13. Render key content on the server

Most agent fetch tools do not run JavaScript.

- **Check:** fetch the homepage, pricing page, and core docs with `curl`. The main
  text must be in the response, not an empty `<div id="root">`.
- **Fix:** move pricing tables, listings, product details, and schema scripts to
  server or static rendering.

## 14. Give one working code example for each core task

Tutorial and recipe pages were only 0.8% of docs reads, so examples there rarely
reach agents.

- **Check:** the quickstart and feature pages each show a complete example. Run it
  where that is safe.
- **Fix:** put one short, tested example on the page agents already fetch. Cover
  install, authentication, first call, and the most common integration. Show the
  expected output.

## 15. Unblock AI bots in robots.txt and the firewall

Default bot protection on hosts such as Cloudflare and Vercel often returns 403 to
coding agents and `curl`.

- **Check:** read `robots.txt`. Fetch the docs with `curl` and with a real coding
  agent's fetch tool, and look for 403s or challenge pages. A `curl` request with a
  copied user agent does not prove that the real agent gets through.
- **Fix:** propose the exact `robots.txt` change and a narrow firewall rule that
  allow AI search, AI user, and coding-agent user agents on the public pages the
  team wants read. Apply them only after approval.
- **User decides:** the bot policy, including training crawlers. User agents can be
  faked, so keep rate limits and never relax protection on login, account, or API
  routes.

## 16. Redirect the URLs agents invent

In one study, all 87 docs 404s across 95 sessions were direct fetches of URLs from
before a migration.

- **Check:** pull the most common 404s from server logs or agent traces. Without
  logs, try legacy URLs from the git history and common guesses such as
  `/docs/quickstart` and `/pricing.md`.
- **Fix:** add a 301 to the closest real page, and repeat monthly. Redirect every
  old URL after a migration. If no page fits, keep the helpful 404 from fix 4
  instead of redirecting to the homepage. A URL that agents invent repeatedly may
  be a page worth writing.

## 17. Fix or redirect stale docs

Agents treat the page they fetch as current.

- **Check:** search for deprecated features, old package names and versions, and
  status labels that differ between the docs and the marketing site. Compare code
  samples with the current API.
- **Fix:** update the page, or redirect it with a 301. Remove deprecated features
  from active docs. Keep versioned docs that customers still need, clearly labeled
  with a link to the current version.

## 18. Connect a log drain

Agents do not run analytics scripts, so standard analytics miss most of their
traffic.

- **Check:** ask whether server or CDN logs are kept with the user agent, path, and
  status code.
- **Fix:** connect the CDN or host's log drain to a tool that classifies AI user
  agents. Separate human-triggered fetches, AI search bots, and training crawlers.
  Watch for 403s and 404s. [Gauge](https://www.withgauge.com/) offers this as AI
  Traffic; any tool that classifies these agents works.
- **User decides:** where logs go. They can contain personal data.

## 19. Pair the CLI with a lean signpost skill

A skill is listed in the agent's starting context, so it makes an installed CLI
discoverable. Long how-to skills go stale in users' local copies.

- **Check:** a skill exists, is short, and sends the agent to the CLI for details.
- **Fix:** write an action-oriented trigger description, three sentences on what the
  product does, and one step: install the CLI if it is missing, then run
  `<cli> instructions`. Let an early command such as `init` install the skill, and
  tell the user when it does. Test that agents find and use it.

## 20. Test changes on coding agents before shipping

Setup success and product choice can both be measured before a change is live.

- **Check:** ask whether the team runs coding agents against its docs or product
  before release.
- **Fix:** save one eval for the most important setup task. Run it before and after
  the change with the same task, criteria, and models, and compare. The
  [gauge-agents](https://github.com/gauge-sh/gauge-skills/tree/main/gauge-agents)
  skill covers this, including checks on pull requests.

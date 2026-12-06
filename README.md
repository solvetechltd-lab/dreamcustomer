# Dream Customer Finder

Dream Customer Finder is an open source, Claude-powered tool that builds a complete dream customer profile in four guided steps: a psychographic avatar, a congregation map of where customers gather online, hooks and lead magnets, and a traffic plan, plus a Week 1 action checklist you can export as a PDF.

## Features

- **Psychographic avatar.** Capture the offer, demographics, desires, pains, and the exact language the customer uses. Hint chips fill in common phrases.
- **Congregation mapping.** Pick where those customers already gather (groups, video, podcasts, newsletters, communities, and more) and name the specific places.
- **Hooks and lead magnets.** Draft an interrupt hook, a lead magnet, and the opening lines of an ad or post. Claude can propose three hooks from what you have entered.
- **Traffic plan.** Choose paid, earned, and owned traffic, name the squeeze page, and record the current list size against a 90-day target.
- **Suggestions on every step.** Each step can ask Claude to fill gaps before you continue.
- **Blueprint.** Generating the profile asks Claude for an avatar, a congregation list, fear / curiosity / desire hooks, a traffic plan, a Week 1 action checklist, a 7-day content calendar, and short objection replies. The avatar, congregations, hooks, traffic figures, calendar, and objections are written onto the page. **Copy Action Plan** copies the Week 1 response. Every block has a copy button.
- **PDF export.** **Save as PDF** calls the browser print dialog. The print stylesheet hides navigation and the assistant buttons.

## How it works

`index.html` is a static page. Suggestions and the blueprint are `POST` requests to `/api/claude` on the same origin. The body is an [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages) payload: `model`, `max_tokens`, and `messages`.

`api/claude.js` is a Vercel Function. It requires `ANTHROPIC_API_KEY`, then forwards that body to `https://api.anthropic.com/v1/messages` with the key in the `x-api-key` header and `anthropic-version: 2023-06-01`. The Anthropic status code and JSON are returned to the browser. The key stays in the function environment.

```
index.html  -- POST /api/claude -->  api/claude.js  -- x-api-key -->  api.anthropic.com
```

`vercel.json` enables clean URLs and turns off trailing slashes. Routing for the API comes from the file path: Vercel serves `index.html` at `/` and deploys every supported file in `api/` as a function, so `api/claude.js` is `/api/claude`.

Anyone who can reach a deployment can `POST` to `/api/claude` and spend the Anthropic key. The function allows cross-origin requests and does no rate limiting. See the roadmap.

## Project layout

```
.
├── api/
│   └── claude.js      Vercel Function. Proxies POST /api/claude to Anthropic.
├── index.html         Four-step page. Calls /api/claude and prints to PDF.
├── vercel.json        Clean URLs, no trailing slash.
├── package.json       Project metadata. Requires Node.js 18 or newer.
├── .env.example       Local template for ANTHROPIC_API_KEY.
├── .gitignore         Ignores .env, .vercel, and node_modules.
├── LICENSE            MIT
└── README.md
```

## Quick start

You need Node.js 18 or newer, the [Vercel CLI](https://vercel.com/docs/cli), and an Anthropic API key from the [Claude Console](https://platform.claude.com/docs/en/get-api-key).

### Run locally

From the repository root (the directory that contains `index.html` and `api/`):

```bash
npm i -g vercel
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY to your key.
vercel dev
```

`vercel dev` serves the page and the function on one origin, by default at <http://localhost:3000>. Use that URL so the page can call `/api/claude`.

`.env` is listed in `.gitignore`. Keep real keys out of git.

### Deploy to Vercel

Run the CLI from the repository root and accept the default project settings:

```bash
vercel
vercel env add ANTHROPIC_API_KEY
# Apply the variable to Production, Preview, and Development.
vercel --prod
```

To deploy from GitHub, import this repository in the Vercel dashboard (**Add New → Project**), add `ANTHROPIC_API_KEY` for Production, Preview, and Development, and deploy. Redeploy after you add or change the variable so the function receives it.

To deploy a zip, archive the repository root — the folder that contains `index.html`, `api/`, `vercel.json`, and `package.json` — and upload it from the Vercel dashboard. Add the environment variable, then redeploy.

For a custom domain, open the Vercel project, go to **Settings → Domains**, and add the domain. Vercel provisions TLS.

## Configuration

| Variable | Required | Where it is read |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | Yes | `api/claude.js`, from the environment on each request |

A missing key makes `POST /api/claude` return HTTP 500 and a JSON error that names the variable.

### Model

The page sends `claude-sonnet-4-20250514`. That string is the `model` field in both `fetch('/api/claude', ...)` calls in `index.html`. The proxy forwards the body unchanged, so a different model is a change to those two fields.

Use an id from the [Claude models overview](https://platform.claude.com/docs/en/models/overview). The current Sonnet id is `claude-sonnet-5-5`. Other current ids on that page include `claude-opus-5-5` and `claude-haiku-5-5`.

`api/claude.js` sets `maxDuration` to 60 seconds so blueprint requests can outlast the platform default. Vercel still applies the duration cap for the account's plan.

## Roadmap

- Rate limit `/api/claude` per IP with Vercel KV
- Capture an email through a Mailchimp or ConvertKit webhook when a blueprint is generated
- Save inputs in Vercel Postgres for follow-up
- Add Vercel Analytics
- Offer a paid tier with Stripe Checkout

## Contributing

Issues and pull requests are welcome.

1. Fork the repository and branch from `main`.
2. Run `vercel dev` and walk the four steps through blueprint generation.
3. Keep `ANTHROPIC_API_KEY` in the environment. The browser should keep calling `/api/claude`.
4. Open a pull request that says what changed and how you checked it.

The project is one HTML file and one serverless function. Prefer changes that keep that shape.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 SolveTech Solutions.

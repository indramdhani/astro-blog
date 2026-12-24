---
title: "How I Ship Small Sites on a Free-Tier Stack"
publishDate: "2026-12-24"
description: "Cloudflare, Vercel, Supabase, GitHub and Claude Code: which one hosts what on semesta.dev, how an idea becomes a deploy, and the gotchas."
tags:
  - "cloudflare"
  - "vercel"
  - "supabase"
  - "claude-code"
  - "side-projects"
draft: false
---

The portfolio on [semesta.dev](https://semesta.dev) lists four small products: [Mainan](https://mainan.semesta.dev/), a set of learning games for kids; [Coding Game](https://kode.semesta.dev/), browser coding games for kids; [Direktori Wisata Keluarga](https://jalan2.semesta.dev/), a directory of family outings around Yogyakarta; and [Rak Buku](https://rakbuku.semesta.dev/), a home library with lending. All four are hobby projects, so the running cost has to stay close to zero. These are my notes on the stack behind them, how a change gets from an idea to production, and what bit me along the way.

## Short Answer

- **No server, so Cloudflare.** Three of the four sites are plain static files, served as Cloudflare Workers static assets.
- **Sign-in and a database, so Vercel and Supabase.** Rak Buku is the only one with accounts, so it runs on Vercel with Supabase for auth, Postgres and storage.
- **GitHub holds the code, Claude Code writes most of it.** Every change lands through a pull request that I review and merge.
- **The platform builds, not GitHub Actions.** Each host builds from `main` on its own, which saved me when my Actions minutes ran out.
- **Free tiers have edges.** Supabase pauses idle projects, and private repositories have a monthly Actions budget.

## Who Hosts What

| Site                      | Built with                                 | Hosted on                              | Data                                     |
| ------------------------- | ------------------------------------------ | -------------------------------------- | ---------------------------------------- |
| Mainan                    | Next.js 16, static export                  | Cloudflare Worker `mainan`             | Scores in the browser                    |
| Coding Game               | Vite and TypeScript                        | Cloudflare Worker `coding-game`        | Progress in the browser                  |
| Direktori Wisata Keluarga | Vite and React, Leaflet with OpenStreetMap | Cloudflare Worker `campsite-directory` | One JSON file in the repo                |
| Rak Buku                  | Next.js App Router                         | Vercel                                 | Supabase (auth, Postgres, cover storage) |
| This blog                 | Astro                                      | Vercel                                 | Markdown in the repo                     |
| semesta.dev itself        | React and Vite                             | AWS Amplify                            | One JSON file in the repo                |

The rule I ended up with is simple: if a site has no server code, it goes to Cloudflare. If it needs people to sign in or a real database, it goes to Vercel with Supabase. The domain `semesta.dev` is a zone on Cloudflare, so every site is a subdomain of it.

## Why Cloudflare for the Static Sites

- **Static files cost nothing at this size.** Static asset requests on Workers are free and unlimited, and there is no server to keep running.
- **Workers, not Pages.** Cloudflare's docs say new projects should use Workers static assets; Pages still works, but new features go to Workers. So each site is its own Worker with no script, only an assets folder.
- **The domain is one line.** Because the zone is in the same account, a custom domain is a route in `wrangler.jsonc`, and Cloudflare creates the DNS record and certificate on deploy:

```jsonc
{
	"name": "coding-game",
	"compatibility_date": "2026-12-01",
	"assets": { "directory": "./dist" },
	"routes": [{ "pattern": "kode.semesta.dev", "custom_domain": true }]
}
```

- **Room to grow.** If a directory site ever needs an API, a cron job or D1, it can sit next to the static files in the same Worker without moving hosts.

Mainan did not start here. It ran on AWS Amplify, which bills every build, every deploy and the data it serves. The site has no backend: every route is prerendered and the scores live in the browser. Moving it to a static export on Cloudflare brought the cost down to about zero. One Worker per site also matters: the account already had a Worker for another repository, and reusing it would have overwritten that site.

## Why Vercel and Supabase for Rak Buku

Rak Buku needs accounts (email and password, magic link, Google), private libraries and a public page per owner. That is a lot to build by hand and very little to configure in Supabase: sign-in, Postgres with row-level security, and storage for covers. Next.js on Vercel gives me API routes for the ISBN lookup, plus preview deployments that Vercel keeps behind its own login, so only production is public.

The DNS is still at Cloudflare. The subdomain is a CNAME to the Vercel project with the Cloudflare proxy turned off ("DNS only"), so Vercel handles the certificate.

## From Idea to Production

1. **Write the plan into the repo.** Each project starts from my llm-wiki-template: a small wiki in `documents/wiki/` with a plan, a task list and numbered decision records, plus a `CLAUDE.md` that tells Claude Code how the project works. Some projects started as "12-hour apps": the goal was a first version in about twelve hours, so the plan says just as clearly what is out of scope.
2. **Claude Code works on a branch.** It reads the wiki, makes the change, runs the tests and the build, and updates the wiki when something is decided. Each decision record says who decided it, for example "Decided by: indramdhani; proposed by Claude Code", so I can still tell later which calls were mine.
3. **A pull request, every time.** Nothing is pushed to `main` directly. I read the diff, try the preview where there is one, and merge.
4. **The host deploys `main`.** Cloudflare Workers Builds and Vercel both watch the repository and deploy on every merge. There is no deploy step on my machine.

I write code in Zed on Ubuntu when I want to, but most changes now start as a sentence to Claude Code and end as a pull request I review.

## What It Costs

The four portfolio sites and this blog run on free or hobby plans: Cloudflare Workers, Vercel Hobby, Supabase Free and GitHub Free. The semesta.dev page itself is still on AWS Amplify.

The free plans are generous, but each has one limit that shapes the setup, and I learned all of them the hard way.

## Gotchas

### GitHub Actions minutes run out

Private repositories get a monthly budget of Actions minutes. Mine ran out in early December, and Mainan's deploy ran in Actions, so `main` stopped deploying. Browser tests and builds on every pull request add up fast.

The fix was to let Cloudflare build instead. Workers Builds runs the build command and `npx wrangler deploy` from the Cloudflare dashboard on every push to `main`, uses no GitHub minutes and needs no Cloudflare token stored in GitHub. The old workflow stays as a manual fallback. The trade-off is real: the end-to-end tests no longer gate a deploy, so I run them locally before I merge. Coding Game was set up this way from the start.

This blog is a public repository, so its CI still runs for free.

### Supabase pauses idle projects

A Supabase project on the Free plan is paused after about a week with too little database activity. Rak Buku is a personal library, so a quiet week is normal, and Supabase sent two warnings in December.

The fix is a schedule in `vercel.json` that calls a small route once a day:

```json
{
	"schedules": {
		"supabase-keep-alive": {
			"schedule": "0 1 * * *",
			"path": "/api/keep-alive",
			"requestMethod": "GET"
		}
	}
}
```

The route makes one read of a public view as a signed-out client, so it can only ever touch what a visitor could already see. 01:00 UTC is 08:00 in Jakarta; on the Hobby plan the run can start anywhere in a 15-minute window.

### A static export changes how Next.js runs

With `output: "export"`, `next start` no longer works, so Mainan's tests serve the `out/` folder with `wrangler dev`, which reads `_redirects` and `_headers` the same way Cloudflare does. Any value from `NEXT_PUBLIC_` variables is baked in at build time, so the site URL has to be set as a build variable in Cloudflare, not only at runtime.

### A green preview is not a green build

Vercel previews reuse a build cache, and CI installs from scratch. They disagreed on this blog; the full story is in [Green on Vercel, Red in CI](/posts/npm-ci-vs-vercel-install/).

## Five Lessons

1. **Pick the host by what the site needs, not by habit.** No server means static files on a CDN.
2. **Let the platform build.** It decouples deploys from CI minutes and keeps secrets out of the repository.
3. **Keep the plan and the decisions in the repo.** Claude Code reads them every session, and so do I a month later.
4. **Merge only through pull requests.** The agent proposes and tests; I decide.
5. **Read the free tier's fine print once.** Each plan has one limit, idle pauses or build minutes, that decides the design.

## Caveats

- These are hobby sites with little traffic. The free limits would look very different for a busy product.
- Plans and limits change. What I describe here is how they worked for me in December 2026.

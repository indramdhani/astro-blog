---
title: "Green on Vercel, Red in CI: npm install vs npm ci"
publishDate: "2026-12-07"
description: "Five Dependabot PRs passed the Vercel preview but broke npm ci in CI. Why the two disagreed, how to fix the lockfile, and how to stop it happening again."
tags:
  - "npm"
  - "ci"
  - "dependabot"
  - "vercel"
draft: false
---

Dependabot opened five small patch PRs on this blog: postcss, the Astro group, fast-xml-parser, cross-spawn, and minimatch with typescript-eslint. Every Vercel preview came back Ready. In GitHub Actions they failed at the first real step, `npm ci`, and all five carry the same broken lockfile. These are my notes on why the two checks disagreed, and which one was telling the truth.

## Short Answer

- **CI was right.** The lockfile in each PR was out of sync with `package.json`, and `npm ci` refuses to install from a lockfile like that.
- **The preview was lenient, not wrong.** Vercel restored its build cache and updated an existing `node_modules`, so the gap never surfaced.
- **The cause is a version split.** The project root uses prettier 2, a dev tool inside `@astrojs/check` expects prettier 3, and Dependabot's regenerated lockfile dropped the nested prettier 3 copy.
- **Recommendation:** rebuild the lockfile with npm, and make every place that builds the site install the same way.

## What the Error Said

```text
npm error code EUSAGE
npm error `npm ci` can only install packages when your package.json and package-lock.json
npm error or npm-shrinkwrap.json are in sync. Please update your lock file with `npm install`
npm error before continuing.
npm error
npm error Missing: prettier@3.10.2 from lock file
npm error Missing: prettier-plugin-astro@1.1.2 from lock file
npm error Missing: @prettier/parse-srcset@3.1.0 from lock file
npm error Missing: sass-formatter@0.8.0 from lock file
```

None of the four packages were touched by the PRs. That was the first clue that the problem was in the lockfile, not in the upgrades.

## npm ci vs npm install

The [npm docs](https://docs.npmjs.com/cli/v11/commands/npm-ci) are clear about how `npm ci` differs:

| | `npm ci` | `npm install` |
| --- | --- | --- |
| Lockfile out of sync with `package.json` | Exits with an error | Updates the lockfile to fit |
| Existing `node_modules` | Deleted first | Reused and updated |
| Writes `package.json` or the lockfile | Never | Can |

My CI workflow and my old Netlify config both run `npm ci`. The Vercel build log for the postcss PR shows a different path:

```text
Restored build cache from previous deployment
Installing dependencies...
changed 2 packages in 2s
```

"Changed 2 packages" is an install on top of the cached `node_modules` from the last production build, where the nested prettier 3 was still sitting. A clean install from the PR's lockfile alone would not have found it.

## Why the Lockfile Lost Four Entries

- **The root is on prettier 2.** `package.json` pins `prettier` at `^2.8.8` and `prettier-plugin-astro` at `0.8.0`.
- **`@astrojs/check` wants prettier 3.** It depends on `@astrojs/language-server`, which lists `prettier ^3.0.0` and `prettier-plugin-astro >=0.11.0` as peers.
- **npm keeps both.** The lockfile on `main` has a second copy under `node_modules/@astrojs/check/node_modules/`: prettier 3, prettier-plugin-astro 1.1.2 and `sass-formatter`, plus `@prettier/parse-srcset` at the top level.
- **Dependabot's lockfile dropped them.** The postcss PR changed one line in `package.json` and rewrote the lockfile (71 lines out, 9 in), dropping exactly those four entries.

I did not dig into why Dependabot's resolver left them out. What matters is that a lockfile npm would write and the lockfile Dependabot wrote were different.

## The Fix

Rebuild the lockfile with npm itself, pinned to the versions Dependabot chose (here for the postcss and Astro group PRs), without downloading or running anything:

```bash
npm install --package-lock-only --ignore-scripts \
  postcss@8.5.34 astro@7.4.13 @astrojs/markdown-remark@7.3.10 \
  @astrojs/mdx@8.1.6 @astrojs/sitemap@3.7.6
npm ci --dry-run
```

`--package-lock-only` only rewrites `package-lock.json`. `npm ci --dry-run` is a cheap check that the result is in sync. Rather than merge Dependabot's PRs one by one, I merged one PR with all five updates and a rebuilt lockfile. CI went green, and Dependabot closed its five PRs on its own.

## Five Lessons

1. **Treat `npm ci` as the source of truth.** It is the only install that proves the lockfile is complete.
2. **Make the preview install the same way.** Vercel lets you set `installCommand` in `vercel.json`; `npm ci` there would have turned every preview red too.
3. **Remove the version split.** Moving prettier and prettier-plugin-astro to versions the language server accepts should remove the need for a nested copy.
4. **Pin the Node version everywhere.** `"engines": { "node": ">=22.23.4" }` made Vercel build on Node 26 while CI and Netlify used Node 22. Same code, three environments.
5. **A green preview is not a green build.** The preview answers "does it build on Vercel today, with Vercel's cache". CI answers "does it install from scratch".

## Caveats

- This is one repository and one week of Dependabot PRs. Other package managers (pnpm, Yarn) have their own frozen-lockfile flags and their own failure modes.
- The Vercel log tells me what happened in one build; I did not test how Vercel behaves without a build cache.

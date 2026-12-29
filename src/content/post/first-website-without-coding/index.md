---
title: "Your First Website Without Coding: A Beginner's Guide"
publishDate: "2026-12-24"
description: "A plain-English walk-through for people who don't code: how GitHub, Claude Code and Cloudflare work together to put a simple website online for free."
tags:
  - "beginner"
  - "tutorial"
  - "claude-code"
  - "cloudflare"
  - "github"
draft: false
---

I build small websites like [Mainan](https://mainan.semesta.dev/) and [Direktori Wisata Keluarga](https://jalan2.semesta.dev/) mostly by describing what I want and letting an AI assistant write the code. People often ask whether they could do the same without knowing how to code. For a simple site, the answer is yes. This guide explains, in plain words, which tools you need, how they fit together, and the steps from an idea to a site anyone can open.

If you want the more technical version, I wrote [How I Ship Small Sites on a Free-Tier Stack](/posts/free-tier-stack-for-small-sites/).

## The Short Version

- **You describe, the assistant builds.** Claude Code writes the website for you from what you tell it.
- **GitHub keeps your files safe.** It stores every version of your site, so nothing is ever lost.
- **Cloudflare puts it on the internet.** For a simple site, this costs nothing.
- **You stay in charge.** Nothing changes on your site until you look at it and say yes.

## Meet the Helpers

Think of building a website like opening a small shop. Each tool plays one role.

| Tool            | Its job, in shop terms                                                   | Do you pay?                                   |
| --------------- | ------------------------------------------------------------------------ | --------------------------------------------- |
| **Claude Code** | The builder who makes the shelves and signs, following your instructions | Needs a Claude plan that includes Claude Code |
| **GitHub**      | The storeroom with a record of every change, so you can always go back   | Free for this                                 |
| **Cloudflare**  | The shop front on the street, where visitors walk in                     | Free for a simple site                        |
| **Supabase**    | A guest book that remembers each visitor, for sites with accounts        | Free to start                                 |
| **Vercel**      | Another shop front, handy when the site has a back office                | Free to start                                 |

For your first site you only need the first three. Supabase and Vercel come in later, and only if your site has to remember things about people, like logins or saved lists.

## A Few Words You Will See

You don't need to learn coding, but these words come up often. Each one has a simple meaning.

- **Repository (or "repo"):** a project folder on GitHub that holds all the files of one website.
- **Change request (GitHub calls it a "pull request"):** a suggested change waiting for your approval. Think of it as "here is what I'd like to change, please check".
- **Merge:** pressing the button that says "yes, use this change".
- **Deploy:** putting the latest version of the site on the internet.
- **Domain:** the address people type, like `semesta.dev`.
- **Connector:** a link that lets Claude use one of your other apps, like Cloudflare, on your behalf.
- **Preview:** a private test copy of your site where you can try a change before it goes live.

## Step 1: Write Down Your Idea

Before you open any tool, write five or six sentences. This is the most important step, because the assistant can only build what you describe.

- **Who is it for?** For example: "parents in Yogyakarta looking for weekend outings with kids".
- **What can people do on it?** "See a list of places, filter by price and area, and tap to message the place."
- **What is it not?** "No accounts, no booking, no payments." Saying what you leave out keeps the first version small.
- **What should it look like?** A sentence is enough: "simple, friendly, green colours, works well on phones".

Start small. My own rule is that a first version should be something you could finish in a day.

## Step 2: Create Your Accounts

Sign up for these three, using the same email for all of them so you don't get lost:

1. **GitHub** at github.com.
2. **Cloudflare** at cloudflare.com.
3. **Claude** at claude.ai, on a plan that includes Claude Code. Check Claude's plans page for what each one includes.

Turn on two-step sign-in (a code on your phone when you log in) for each account. It takes a minute and protects your work.

## Step 3: Make an Empty Project Folder on GitHub

1. Sign in to GitHub and press **New** to create a repository.
2. Give it a short name with no spaces, like `family-outings`.
3. Choose **Private** for now, so only you can see the files.
4. Tick the box to add a README file, so the folder isn't empty.
5. Press **Create repository**.

That's it. You now have a safe home for your website's files.

## Step 4: Ask Claude Code to Build It

1. Open Claude Code on the web at claude.ai/code.
2. Connect your GitHub account when it asks, and pick the repository you just made.
3. Paste your idea from Step 1, plus a few extra lines like these:

```text
I don't know how to code, so please explain what you do in plain words.

Build this as a simple website with no server and no accounts,
so it can be hosted for free on Cloudflare.

First, write a short plan into the project and show it to me.
Then build the first version and open a pull request for me to review.
Don't change anything else without asking me.
```

The line about a plan matters. When the plan lives inside the project, the assistant reads it again every time you come back, so you don't have to repeat yourself. In my projects, every decision also gets written down with who made it.

Claude Code will ask you questions. Answer them like you would answer a builder: plainly, and it's fine to say "I don't know, what do you suggest?".

## Step 5: Check the Work, Then Say Yes

When the first version is ready, Claude Code opens a pull request on GitHub. Nothing is live yet.

1. Open the pull request. You'll see a description of what changed.
2. If there's a preview link, open it on your phone and try the site like a visitor would.
3. If something is wrong, tell Claude Code in your own words: "the buttons are too small on my phone" is a perfectly good instruction.
4. When you are happy, press **Merge** on GitHub.

This "suggest, check, approve" loop is the heart of the whole process. You never have to touch the code, but every change passes through your hands.

## Step 6: Put the Site on the Internet with Cloudflare

You do this once. After that, the site updates itself every time you merge a change.

1. In Cloudflare, open **Workers & Pages** and choose **Create**.
2. Choose to import a repository from GitHub, allow Cloudflare to see your GitHub account, and pick your project.
3. Cloudflare asks for a few build settings. Ask Claude Code, "what build settings should I enter in Cloudflare?", and copy what it tells you.
4. Press **Deploy** and wait a minute or two.

Cloudflare gives you a free address ending in `workers.dev`. Open it: your website is live, and anyone with the link can visit it. Screens change from time to time, so if a button has a different name, ask Claude Code to walk you through what you see.

## Step 7 (Optional): Use Your Own Address

A free `workers.dev` address works fine. If you want a name of your own, like `myfamilytrips.com`:

1. Buy the domain. Cloudflare sells domains too, which keeps everything in one place.
2. Ask Claude Code to connect your site to that address. It adds one setting to your project and opens a pull request.
3. Merge it. Cloudflare sets up the address and the padlock (the secure connection) for you.

This is how all my sites live under `semesta.dev`: `mainan.semesta.dev`, `kode.semesta.dev`, `jalan2.semesta.dev`, and so on.

## Step 8: Keep Improving It

From now on, every change follows the same short loop:

1. Tell Claude Code what you want: "add a filter for places that are free".
2. Check the pull request and the preview.
3. Press **Merge**.
4. Cloudflare updates the live site by itself within a few minutes.

## Connect Your Other Apps to Claude

Out of the box, Claude only knows what you type into the chat. A **connector** is like handing Claude a key to one of your other apps, so it can look things up there and, if you allow it, make changes for you. With the right connectors, Claude can check whether your Cloudflare site went live, or why a build failed, without you copying anything across.

Connecting one takes about a minute:

1. On claude.ai, go to **Customize**, then **Connectors**. You can also get there from any chat: press **+** in the message box, choose **Connectors**, then **Manage connectors**.
2. Open the list of available connectors and search for the app, for example "Cloudflare", "Vercel" or "Supabase".
3. Press **Connect** (on some screens it says **Connect to Claude**).
4. A sign-in page for that app opens. Sign in with your account there, read what Claude is asking to see or do, and press the button to allow it.
5. Back in Claude, the app now shows as **Connected** under your connectors.

Then, in a chat:

- **Check it's switched on.** Press **+** in the message box and choose **Connectors**. Each connected app has a switch; it has to be on for Claude to use it in that chat.
- **Just ask.** "Is my site on Cloudflare up to date?" or "Why did my last deploy fail?" works fine.
- **Say yes, or not.** Before Claude uses an app, it may ask your permission. **Allow once** lets it do that one thing; **Always allow** stops it asking next time. If you're unsure, choose Allow once.

You stay in control afterwards too. Each connector has its own page under **Customize**, then **Connectors**, where you can choose which actions always need your approval, block an action completely, or press **Disconnect** to take the key back. Disconnecting doesn't delete your account with that app.

Two tips from my own setup:

- **Start with "look, don't touch".** When I connect Cloudflare, Vercel or Supabase, I mostly ask Claude to read and explain, and I make changes through a pull request I can review.
- **Connect only what you use.** Fewer connectors means fewer keys handed out, and Claude picks the right tool more easily.

GitHub works a little differently for Claude Code: you connect it the first time you open Claude Code and pick a repository, as in Step 4, so there's nothing extra to do here.

## When Your Site Needs to Remember Things

Everything above works for sites that show the same information to everyone: a directory, a portfolio, a set of games. Some ideas need more. My book library, [Rak Buku](https://rakbuku.semesta.dev/), lets each person sign in and keep their own list of books. For that, the site needs a place to store each person's data safely.

That's where **Supabase** (the guest book that remembers people) and **Vercel** (a shop front with a back office) come in. It's a bigger step, so I'd suggest getting one simple site online first. When you're ready, tell Claude Code exactly that: "this site needs accounts; please use Supabase and Vercel and explain each step to me".

One thing to know: on the free plan, Supabase puts a project to sleep if nobody uses it for about a week. For a personal project, ask Claude Code to add a small daily "wake up" visit so it never falls asleep. I do this for Rak Buku.

## Safety Tips

- **Never paste passwords into the chat or into your website's files.** If a step needs a secret key, Claude Code will tell you where to enter it yourself, in the tool's own settings page.
- **Keep the project private** until you're comfortable with what's in it.
- **Read before you merge.** You don't need to understand the code, but read the description and try the preview.
- **Start free, stay free.** Every tool here has a free option that is plenty for a small site. If something asks for payment, stop and check why before you agree.

## Things That Tripped Me Up

- **GitHub's free automatic checks have a monthly limit for private projects.** Mine ran out in December. It didn't matter much, because Cloudflare builds the site on its own, but it's good to know.
- **A sleeping database looks like a broken site.** If a Supabase site suddenly shows errors after a quiet week, check whether the project was paused.
- **Big ideas stall.** Every time I tried to build everything at once, it took longer and broke more. Small first versions finish.

## Where to Go Next

Pick one small idea and get it online this week, even if it's just a page about your hobby. Once you've done the loop of describe, check and merge a few times, you'll find you can build much more than you expected, without ever learning to code.

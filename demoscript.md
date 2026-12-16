<!-- ACT 1 — PRODUCT (~1:20). Stay in the app. No code yet. -->

I love birthdays — a small excuse to show people you care — but most of my friends are spread across the world through open source and conferences. E-commerce is great when you already know what you want; but the messy part is remembering what they care about and turning that into a gift that actually feels personal.

So I built Kinloop, a Codex-powered gift concierge. Let me walk you through the product first, and then I'll show you how I built it!

We start by signing in and importing relationship context — for this demo, a synthetic JSON file with Gmail-style threads between me and five friends. Once that lands, Kinloop summarizes what it found. On the dashboard Elara's birthday is coming up soon with clues from our emails about what she might like.

<!-- show: sign-in → synthetic import -->

From here I'll click Find gift. In the backend, the Codex SDK takes her clues and budget, pulls product candidates from the Shopify MCP, and comes back with a few recommendations. This one looks good, so I'll approve it — it lands in Approved, queued for purchase when I'm ready.

If I'm not ready yet, I can set a reminder instead, and when the deadline hits, an OpenClaw agent pings me on Discord so I don't let the birthday slip.

<!-- ACT 2 — HOW I BUILT IT (~3:10). Switch to editor / journals / code. -->

OK, now for the build!

Kinloop was meant to show two of the many sides of Codex. First, how quickly you can get from an idea to an application you can click through. And second - and this is the part I am most excited about - how the Codex SDK lets you embed an agent inside your product flow.

I started with a simple idea - how can I take lots of context from emails, text messages, and notes about people that I care about - and build an app that helps me find and send them birthday presents. I shared this with Codex and used the /goal command to plan out the first pass of the product! 

<!-- show: docs/execution-journal/2026-05-26-codex-goal-initial-scaffold.md -->

That goal pass produced a Next app with Supabase auth, the SDK route behind Find gift, tests, and the flow you just watched. Codex even proposed the name Kinloop.

From here, the build got very messy very fast! I was really ambitious about integrations and my CLI sessions got very chaotic - so I decided to try treating Codex CLI like an agent harness instead. AGENTS.md kept every session on the same scope and rules, and a custom execution-journal skill let Codex document the big pivots as we went. The journals became my product narrative!

<!-- show: AGENTS.md -->

I also used Codex Cloud to explore a couple of different UI directions for the product — it ran overnight while I slept, and the PRs were ready by morning. I didn't merge either branch, but comparing them helped me clarify what Kinloop should feel like and steered me toward the version I actually shipped.

<!-- show: docs/execution-journal/2026-05-26-codex-cloud-lane-review.md (optional — skip if tight) -->

Once the Shopify Catalog MCP was connected, I started to see a lot of issues. Instead of content about the gifts, we’d get service fees, duplicate products, and raw catalog search. So the SDK path in gift-source uses Codex to fix that: a first pass filters Shopify candidates against the clues and avoid list, a second pass shapes exactly three structured gift options with title, why, and fit score that the UI will render.

<!-- show: lib/codex/gift-source.js → runCodexStructured, productCurationSchema, giftOptionsSchema -->

All of the data on the dashboard comes from this synthetic fixture — I was trying to model what a Gmail export could look like, with lots of threads and messages. The Codex SDK kicks in when you click Find gift: the UI POSTs to gift-source, which spins up a read-only Codex thread, sends in Elara's brief plus whatever Shopify returned, and asks for schema-constrained JSON back so Kinloop can validate the response before anything hits the approval screen.

<!-- show: app/api/codex/gift-source/route.js → lib/codex/gift-source.js → runCodexStructured -->
<!-- optional: lib/source-people.js, data/kinloop/synthetic-source-sample.json -->

That is the pattern I find works well for agentic apps - Codex does the reasoning, but the app still owns the parts users have to trust — sign-in, validation, approval, and persistence.

When I approve a gift here, Kinloop writes that to Supabase as a decision record: the person, the options, the approval, any reminder I set.

<!-- show: Supabase schema visualizer -->

And because the build kept shifting because of my parallel Codex subagents and with me changing the product direction by trying different integrations — I leaned hard on browser smoke tests. They replay this whole path end to end, and honestly it saved me because I could catch regressions before they got too far.

<!-- optional: tests/browser/core-flow.spec.mjs or terminal — npm run check -->

The one fight I picked with Codex was OpenClaw for reminders. Codex thought it was overkill. What I really wanted was OpenClaw giving you call to confirm the gift approval - but given time, I had to settle for a Discord ping. Maybe in the next release!


<!-- optional show: app/api/openclaw/reminder/route.js -->

So that's Kinloop — and how I built it with Codex. There's so much more I'd love to explore and add - like real email and text import, an agent to do the checkout, trying out Codex on mobile, and better catalog matching. But that's for next time! Thanks for watching! Bye!

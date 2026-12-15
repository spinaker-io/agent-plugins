# Spinaker

Spinaker helps agencies and in-house teams manage LinkedIn Ads at scale, across many Campaigns, Ad Sets and Ads. This plugin connects Claude to your Spinaker Subscription, so you can ask Claude to build Campaigns, Ad Sets and Ads in bulk, create audiences, change budgets and bidding across many Ad Sets at once, and apply your team's Targeting presets and naming conventions, as well as read how everything performs.

Nothing reaches LinkedIn until a person deliberately publishes it in Spinaker. That holds for everything Claude does.

Claude works inside your Subscription: in its staging area and in the settings your team shares, which Spinaker keeps to make LinkedIn Ads work much easier. Changes there take effect straight away, and can replace or remove work others have staged.

## Getting started

**Add Spinaker to Claude** from [its page in the Claude directory](https://claude.ai/customize/plugins/id/ef31c49b-06a4-4857-a60a-31ffefbb19f5%40anthropic-plugin-directory). It works in Claude on the web and desktop and in Claude Code, and updates automatically.

Using Claude Code with an API key? Install from our repository instead:

```
/plugin install spinaker --marketplace spinaker-io/agent-plugins
```

Installed this way, the plugin doesn't update automatically.

You need a Spinaker Subscription with a LinkedIn Ad Account connected, or you can try it out using one of our demo Ad Accounts. The first time Claude connects, you sign in to Spinaker in your browser, choose which Subscriptions Claude may work in, and choose its access: **Read and stage changes** or **Read only**. You can revoke that access from Spinaker at any time.

With Read and stage changes, ask for real work, for example:

- "Look at our existing Campaigns, Ad Sets and Ads and set up naming conventions that match how we already name things. We'll use them from now on."
- "Create Targeting presets for the audience segments we reuse across Ad Sets."
- "Create an Ad Set for each region in our Q1 webinar Campaign, using the relevant Targeting presets, each with a €50 daily budget, starting in a week and running for 21 days."
- "Raise the daily budget by 20% on every Ad Set with a cost per lead under €40 that usually spends its full daily budget."
- "Use these images to create two new Ads in each Ad Set of the launch Campaign, and show me the ad previews here when you're done."

## What's included

- A connection to the Spinaker server at `https://app.spinaker.io/mcp`.
- The Spinaker skill, which teaches Claude how to plan work in Spinaker and stage it for review.

## Links

- Website: https://spinaker.io
- Documentation: https://spinaker.io/claude
- Privacy policy: https://spinaker.io/privacy.html
- Terms of service: https://spinaker.io/terms.html
- Support: support@spinaker.io

## License

Licensed under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

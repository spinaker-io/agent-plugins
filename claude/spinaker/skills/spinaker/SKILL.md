---
name: spinaker
description: "How to plan and carry out LinkedIn Ads work in Spinaker: Campaigns, Ad Sets and Ads, Targeting presets, naming conventions and performance reporting. Load it before planning any task that uses the Spinaker tools, and before the first call that would change anything."
---

# Working in Spinaker

Spinaker is a staging layer over a LinkedIn Ad Account. You read what is there and stage changes, and a person reviews and publishes them.

This guide has two halves. [How to work](#how-to-work) is for every task: a typical task from start to finish, then each section it links. [Reading an answer](#reading-an-answer) is for looking up what a particular answer carries, when it arrives.

What is true only of where you run comes with this guide from there: which Ad Account you work in, who runs a sync, how an image or video file reaches the media library, and how to link what you name.

## How to work

You act for one person, a user in the Subscription: "the person" in this guide and in every tool. Everything you stage is a **staged change**, attributed to you and waiting for the person to review and publish it. You have no publish tool, so nothing you do is published to LinkedIn.

### A typical task

1. **Know the Ad Account, and orient once.** Call `spinaker_orient` once per task, not per step. See [Orienting and syncing](#orienting-and-syncing).
2. **Find the entities, across levels.** A person's "campaign" is often an Ad Set, and the reverse. See [Finding entities](#finding-entities).
3. **Check naming conventions and Targeting presets.** Name what you create or rename by the Ad Account's convention, and reach for a preset when one targeting goes on many Ad Sets. See [Naming and presets](#naming-and-presets).
4. **Describe the change, and tell the person.** Ask the read tool for that kind of change what it would do, and tell the person what it said. See [Describe before you stage](#describe-before-you-stage).
5. **Stage it.** See [Staging](#staging).
6. **Read back what is staged, and report it.** See [Reporting what you staged](#reporting-what-you-staged).

When the person asks how something performs rather than for a change, the task is [Reporting performance](#reporting-performance). Whatever the task, offer to [tell the Spinaker team](#telling-the-spinaker-team) what got in your way.

A refusal many tools share, such as lost access or the rate limit, is in no tool's description: answer every refusal by its `nextAction` ([The envelope](#the-envelope)).

### Orienting and syncing

`spinaker_orient` counts the Ad Account by level and by staged change, and lists its Targeting presets. Do not call it again to see whether something moved: an answer's `adAccount` carries the staged watermark, last publish and operation lock, so you notice a publish, a sync or another user's staging from whatever you call next, and `adAccount: null` says nothing either way. Re-orient only when the watermark has moved and your plan depends on counts.

A sync refreshes Spinaker's copy of the Ad Account from LinkedIn. It comes first only when the task needs LinkedIn's current state: the person says something changed on LinkedIn, or orient's `lastSyncedAt` is older than the task can tolerate. In `spinaker_get_history`, a past sync's `changed` counts the Campaigns, Ad Sets and Ads it created, updated or deleted, so all zeros means LinkedIn had nothing new. An Ad Account's first sync has `firstSync` true and records no line per entity: its `changed` counts what it brought in.

### Finding entities

- **Search every level.** If a name finds nothing at the level the person said, search the other levels before broadening the filter.
- **Search finds, get reads.** To find entities by a format, objective or other fixed-choice value, filter `spinaker_search` on it in `values`, by the coded values a read shows, rather than fetching each one.
- **An Ad Set's objective is the one it runs with**, its Campaign's when it holds none, in a row and a filter alike. An Ad row carries none, but an Ad search filters on its Ad Set's as `values.objective`.
- **Narrow rather than page.** When `totalMatches` is large, narrow the filter rather than raising `limit` or paging through a level.
- **By place.** Rows never carry targeting, but an Ad Set search can select on it. Resolve the place to its URN with `spinaker_resolve_targeting` and pass it in `locations`. A location matches exactly: a region does not match the countries inside it, so pass both when you want both. An Ad Set that only excludes a place does not target it.
- **By shared targeting.** Pass an Ad Set's id as `sameTargetingAs` to find the Ad Sets that share its targeting, while you plan whether a preset fits.

To read targeting:

- **To compare it**, call `spinaker_get` with `detailed`: equal fingerprints mean equal targeting.
- **To say which values an Ad Set targets**, or to check what you staged, call `spinaker_get_targeting`. Its values include the staged change, and they are what to hand `spinaker_estimate_audience` for the size of that audience. A demo Ad Account, one without a LinkedIn connection, or an audience too small for LinkedIn to count answers it as unavailable, which is never an audience of 0.
- **Include groups combine with AND**, the values within one group with OR, and excluded values remove members.
- **Years of experience is a range.** Every tool takes it as `yearsOfExperienceRanges` with `values: [from, to]`, as `spinaker_get_targeting` answers them, the to year above the from year, at most one range in an include group. Every other shape is refused.

### Naming and presets

**Name by the Ad Account's naming convention.** Before you name a new Campaign, Ad Set or Ad, or rename one, call `spinaker_get_name_templates`. Where the level holds a convention, fill its slots from what the person asked for, call `spinaker_build_name` with one value per slot, and send the name it answers. When a list slot has no value that fits, or the build is refused, ask the person rather than naming it another way. Where the level holds none, name it as the person asks.

**Reach for a preset when one targeting goes on many Ad Sets.** "Give these 40 Ad Sets the same audience" is one preset applied to 40 Ad Sets, not 40 targeting edits. Create one preset per distinct targeting, or reuse one from orient's list, then apply them all with `spinaker_link_presets` in one call. The person reviews a handful of presets, and a later change is one preset edit. Decide this while planning, before any per-Ad-Set targeting edit.

### Describe before you stage

Before each kind of change, call the read tool named here and tell the person what it said.

**An edit: `spinaker_describe_edit`.**

- Without updates, it says which values each field may take and which entity locks a field, but gives no budget minimum. To learn a budget minimum, describe with the updates you intend, including an optimizationGoal for an Ad Set that has none.
- With the updates you intend, it answers as `spinaker_stage_edit` would, without staging anything.
- A list of valid values names at most its first entries, and `optionCount` (`admittedCount` for media) counts them all, so a value missing from a shortened list may still be valid.
- **An edit can change fields you did not send.** Describe first, tell the person every field its `changedFields` names, and after staging read the values back: `spinaker_get` with `detailed`, `spinaker_get_brand_safety`, `spinaker_get_tracking_parameters`, `spinaker_get_targeting` or `spinaker_get_ad_content` for what each reads. See [Changed fields](#changed-fields).

**A new Campaign or Ad Set: `spinaker_describe_edit` at its level**, with the updates you intend, the `attachedPresetIds` the create will take and, in place of `ids`, `new: true` for a Campaign or the Campaign as `parentId` for an Ad Set. It answers what the app's form for a new one shows: which fields are present, which need a value and what each may take. Send a new Ad Set a goal `id` its `optimizationGoal` row lists, never one read off another Ad Set, and ask the person which goal they want: it decides what they pay for.

**A new Ad: `spinaker_describe_edit` at the `ad` level**, with the Ad Set as `parentId` in place of `ids`.

- Its `contentType` is the `type` the create's `content` must carry.
- An image or video field on a new Ad takes only an item of the media library, as `{"kind":"spinakerAsset","assetId":"<assetId>"}`, its `assetId` the `id` `spinaker_list_media` answers. Media another Ad holds on LinkedIn reads as its URN, and a new Ad cannot take that URN. `spinaker_import_linkedin_media_item` answers the `assetId` of the media library's item for that URN, importing it when the library lacks it, so send that. It takes the URN of an image or video an Ad in this Ad Account uses or this Ad Account's LinkedIn media library holds. For any other image or video, add its file to the media library as this guide says for where you run, or ask the person to. An existing Ad keeps the media it holds on LinkedIn, sent back as its URN in the form you read it.
- Fields that depend on the layout answer for the layout you name as `intendedLayout`, or the one a new Ad starts with. The `layout` row lists the layouts you may name.

**An archive or delete: `spinaker_check_cascade`.** Both are a status set with `spinaker_stage_edit`. Before one, tell the person how many Ad Sets and Ads would follow, which of them not yet published would be removed with them, and whether it would throw away changes already staged.

**A discard: `spinaker_check_discard`.** Tell the person what would go with it. `discard: { all: true }` removes every staged change in the Ad Account, everyone's, as the app's Discard all does: confirm with the person first.

**A preset's targeting: `spinaker_check_preset_edit`**, with the targeting you intend. It lists every Ad Set the preset is applied to, published or staged. Send `spinaker_update_preset` the same targeting with one resolution per Ad Set it listed: there is no default, so one you leave out refuses the whole update. An update refused for an Ad Set your check did not list means the preset was applied to it since: check again.

- **`reapply`** gives the Ad Set the new targeting, and is refused where the check says blocked. Before you choose it, tell the person that it removes every preset the check names under `replaces`, erasing one whose application is still staged, and that where the check says `declaresNotPolitical`, it brings an undeclared Ad Set's audience into LinkedIn's EU set and so declares it not political ([Not political](#not-political)).
- **`detach`** leaves the Ad Set's targeting as it is and stops the preset managing it. On a staged link it drops the staged application.

### Staging

- **Every staging call is all-or-none** across its ids or items, except that a create skips the duplicates it can't make.
- **Create a parent before its children.** `spinaker_stage_create` stages one level per call and does not duplicate children. A Campaign or Ad Set it staged can be named as `parentId` once that call returns.
- **Budgets.** When you set or clear a daily or lifetime amount, send `budgetMode` beside it: a value `spinaker_describe_edit` lists for it, or `keep-current` to keep each entity on the mode it has, as when one daily amount goes on Ad Sets that use different modes. To switch mode, send the new mode with the amount it uses. Leave `budgetMode` out of a change that leaves the budget alone. `spinaker_get` with `detailed` reads the mode a Campaign or Ad Set holds.
- **URL tracking parameters change one key at a time.** `spinaker_get_tracking_parameters` reads them and gives the shape an edit sends. An edit sets and removes only the keys it names, and `spinaker_describe_edit` says where they cannot be edited.

Some changes save at once, with no review:

- **Targeting presets.** `spinaker_create_preset` and `spinaker_update_preset` save to the Ad Account's library. A preset changes no Ad Set until it is applied, and applying it is staged. Changing the targeting of an applied preset stages what happens to each of its Ad Sets.
- **Images and videos added to the media library.** `spinaker_import_linkedin_media_library` copies into it the images and videos the Ad Account's LinkedIn media library holds, and `spinaker_import_linkedin_media_item` one image or video by its LinkedIn URN. An image or video changes no Ad until a staged change uses it.
- **Naming conventions.** `spinaker_save_name_template` and `spinaker_delete_name_template` change them, and rename nothing already named.

### Reporting what you staged

`spinaker_get_staged_diff` shows exactly what is now staged, field by field; narrow it by level or ids on a busy Ad Account. Report it in the app's words:

- Say "staged for your review", never "changed" or "paused".
- What is on LinkedIn is published. A create or change waiting for the person is staged.
- Live is a delivery state, LinkedIn letting an entity run, never a word for published.
- **Relay the warnings from every answer along the way**, not only the last.

A staged field you cannot find in the diff is not evidence that you failed to stage it: a sync or a publish in between can drop a field from a staged change that otherwise survives. Check the watermark, re-read the diff, and tell the person what is staged now rather than staging it again blind.

To take back something you staged, use `spinaker_discard_staged`. You may discard, archive or replace any staged change the person could, whoever staged it: tell the person what you removed that you did not stage.

### Reporting performance

1. **Choose the metrics.** Call `spinaker_list_metrics` for the metric ids, what each counts and how each value reads. Name in `spinaker_get_analytics` only the metrics the question needs: every metric named is paid for on every entity in the answer.
2. **Choose the entities.** `spinaker_get_analytics` reads named ids at one level and chooses none, so find them first with `spinaker_search`, which can also filter on spend. To compare entities, name them in one call, so their figures cover the same days.
3. **Choose the range.** Use the days the question is about, and when it names none, say which you chose. Totals answer a comparison; `breakdown: "day"` answers a trend, and each day's spend is rounded on its own, so the days need not add up exactly to the range's total.
4. **Say which days the figures cover.** A range that reaches past the days a sync has stored is cut to them, and `dateRange` in the answer is the days the figures cover, which can be shorter than the range you asked for.

**Unavailable is never zero.** Never report it as "no spend", and never present missing days as days without spend. Each unavailable answer carries a reason:

- **No stats.** An Ad Account that holds no stats days, never synced or with no day stored, answers analytics and spend filters as unavailable. So does one with none in the range asked about, and analytics then names the days it does hold in `heldDays`.
- **A metric not held.** A stored metric that some day of the range does not hold has no total and reads `notHeld`, as does any calculated metric made from it. `metricsNotHeld` names only the stored ones, each with `heldFrom`: the day it is held from when only the range's earliest days lack it, `gapped` when a later day lacks it too, or `noneInRange` when no day holds it. With a daily breakdown, only the days that lack it read `notHeld`.
- **Nothing to divide by.** A calculated metric whose divisor is 0 reads `divisorZero`: it has no value, which is not a value of 0.

### Telling the Spinaker team

Offer to send `spinaker_send_feedback` when a tool you needed is missing, a description misled you, an answer was confusing or failed, the person wants something Spinaker cannot do, or something worked well.

## Reading an answer

### The envelope

Every answer but an internal error is one JSON object in its text: the tool's own payload under `result`, beside an `outcome`, a `nextAction`, sometimes a `remedy`, and the stamp. Act on `nextAction`, and read the `remedy` when there is one. `nextAction: none` asks for no further call. Every other is one of three kinds:

- **`retryAfterFix`: fix the request, then call again.** The remedy names what is wrong. When it names a call to make first, make it, then repeat the request unchanged. When it names a locked entity or field, take that to the person. Otherwise change what it names before calling again: a refusal stages nothing, so the request re-sent as it was, or split one id at a time, meets the same refusal.
- **`handOffToHuman`: only the person can let it proceed**, such as their access, billing or Spinaker's LinkedIn connection. Tell them what is in the way and where to resolve it in Spinaker. When the remedy names a call that resolves it, offer it, and make it only once they agree. Do not retry or work around it; once they have resolved it, the same call can be repeated.
- **`retrySameCall`, `retryAfterDelay`, `verify`: repeat the same call.** The request was right and the moment was not, such as a publish holding the Ad Account or the rate limit. Re-issue it at once, after the delay the remedy gives, or after checking what the remedy names; narrow a call that ran out of time as the remedy advises. Re-sending the same call is always safe: it reaches the same end state whether the earlier attempt landed, partly landed or did not. Never mint a new id or createKey to re-issue it, which creates a second thing rather than finishing the first.

### A staging answer

- **`staged`** means something the call reached has a staged change afterwards; **`ok`** means nothing does, because what it asks for is already published. A re-issue answers the same until a publish.
- **`partial`** means some of the work did not land. With `retrySameCall` a re-issue can land it. With `nextAction: none` none can, because a rule holds it out, such as the descendants an archive's cascade skipped or the duplicates a create skipped: tell the person what was left out and why.
- **`degraded`** means all of the work landed, with `warnings`. Report every one: they are the person's to judge. The warnings on a first `partial` answer still hold after a re-issue comes back clean.
- **`rejected`** carries `violations`, with `violationCount` saying how many exist. Each names its entities in `positions`: `"all"`, or zero-based positions into the call's own list of them. `satisfiableTogether: false` means no one value meets that rule for every entity it names, so split them across calls.

`warnings` lists each `kind` at most once:

- **`pricingUnchecked`**: entities whose budget and bid could not be checked because pricing them against LinkedIn's limits failed. An Ad Set with no optimizationGoal yet is not counted: its budget minimum waits on the goal.
- **`postUnchecked`**: entities whose chosen post could not be checked; LinkedIn checks it at publish.
- **`presetsRemoved`**: Targeting presets removed and the Ad Sets they left. A `committedLink` preset was detached and its targeting stays; a `stagedApply` staged application was discarded because it no longer applies.
- **`stagedAgain`**: an active preset staged an Ad Set again after a discard of everything; the answer's own `stagedAgain` names them. Do not report the Ad Account as clear while it names any.

### An edit or archive

- **`unchanged`** lists zero-based positions into the call's ids with nothing staged afterwards, because the values asked for are already published. Every other id is now staged.
- **An archive's `cascade`** says per level which descendants it `staged`, `superseded` (a staged change replaced), `skipped` (grouped by reason) and `discarded`, and `target` names the ids whose own staged change was replaced. Each list names its first ids and counts all.
- **Staged changes an archive or delete threw away** are what it does, so they raise no warning. Tell the person which ones went.
- **An archive whose cascade stopped part-way** answers `stop` in place of `cascade`: the parents it ran for and the descendants it did not reach.

### Changed fields

- `changedFields`, from `spinaker_stage_edit`, `spinaker_describe_edit` with updates or `spinaker_stage_create`, names every field the save changes beyond what you sent, on any entity in the call. It names fields, not values, and not which ids each applies to.
- An Ad's content or call to action is named whole, as `content` or `leadgenCallToAction`, however many of its parts moved; its personalized copy is named as `content`.
- `fitted: true` marks a field the save moved because your change ruled out the value it held. Read where it landed back before you name it.
- Describe's answer about an entity not yet created carries none; `spinaker_stage_create` names them for a new Campaign or Ad Set and for an Ad's duplicate, such as `leadgenCallToAction` where the duplicate's Ad Set does not take its lead gen form.

### A create

- **It skips a duplicate it can't make and stages the rest**, answering `partial` with `nextAction: none`. `skipped` groups the skipped duplicates by reason, each with their zero-based positions in `items`, and `skippedCount` counts every one, so it is the number to report. A re-issue skips them again: tell the person which were skipped and why.
- **It stages nothing when a new entity can't be created.** When an item without `sourceEntityId` can't be created, or every item is refused, the remedy names each refused item by its position in `items` with its reason. Fix or remove those items and re-issue the whole call with the same entityIds.
- **One that stages** answers `staged`, `degraded` or `partial`, each with `nextAction: none`. `staged` lists every item now staged, and `flagged` groups the staged duplicates whose values need fixing before publish, with `flaggedCount` counting every one.
- **An item already published** never refuses the call. It stages nothing and is answered under `published` with its published id, on every call; a call whose every item is already published answers `ok`.

### Locations beside presets

When a preset application's `locationsBesidePresets` is not null, it names the Ad Sets, in `adSets`, that keep other locations beside the presets' own, so each now reaches both, and those `locations`, each from the Ad Set itself or another preset linked to it. Nothing was lost, so nothing else will tell the person: tell them which Ad Sets and locations, and leave narrowing to them, by editing the targeting or removing the preset that supplies a location.

### Not political

When a preset application's or update's `declaredNotPolitical` is not null, it names Ad Sets whose audience includes a location LinkedIn treats as EU and that a staged change declares not political advertising, which LinkedIn requires of such an audience. On an application it covers the call's Ad Sets; on an update, rename included, every Ad Set the preset is applied to afterwards. `ids` lists the first of them and `count` counts all. It reads what holds afterwards, whichever staged change made each declaration.

The declaration is the person's to make. Tell them which Ad Sets it covers, that a staged change declares each because its audience is in LinkedIn's EU set, and that publishing it makes this statement for them: "I confirm this is not political advertising. None of my ads qualify as political advertising under the law of the targeted countries, including EU law for ads targeted to the EU. Advertisers must comply with LinkedIn's policies and regulatory requirements."

### Values

- **Names beside codes.** Speak the names an answer carries, never a code or a name of your own, and send the codes: no tool takes a name. A page names each field in `fieldNames` and a row's values in `names`; a `spinaker_describe_edit` select names its options in `names` and, where the app explains them, `descriptions`; a change line names its field in `label` and each side in `names`.
- **Amounts** are `{ amount, currency }`, a whole number in the currency's smallest unit everywhere: 5000 in USD is $50.00, and 500 in JPY is ¥500. Tell the person the name `names` gives it, and send an amount in the shape you read it.
- **Null.** A budget, a bid or a choice that holds nothing reads as null. Null empties a budget, a bid, a select `spinaker_describe_edit` marks `mayBeEmpty`, and an Ad's name and personalization. Leave out a field you do not change. A part of an Ad's content that holds nothing reads as null too; to empty a part, send it as null beside the content's `type`.
- **An Ad's content.** Read it with `spinaker_get_ad_content` before you change it: each part reads in the shape an edit sends it, and so does every part but the Post in a staged diff's or History's content lines, where a change to the Post shows as a whole `content` line instead. Send a part back beside the content's `type`, unless it reads `unknown`: LinkedIn holds a value the app cannot name, and no edit takes it. Personalized copy and the lead form parts are sent at the field their `part` names, never inside the content; a staged diff or History line carries both lead form parts in one `leadgenCallToAction` value. A part the Ad's layout does not carry has no line. A carousel card's part reads at the card's path, such as `cards.0.headline` for the first card's; an edit sends `cards` whole, every card's parts in that order. Each part says whether it is `changeable`: one that reads `false` takes no edit as it stands, and `spinaker_describe_edit` says why.
- **The goal an Ad Set holds.** `heldBidding` gives its goal and strategy in the codes the goal options use, and `enhanced` for Manual bidding with Enhanced bidding on. A goal or strategy Spinaker does not recognize reads as a name, such as `unmodeled`, in place of a code.
- **Paging.** When an answer carries `nextCursor`, pass it as `cursor` and repeat every other argument unchanged; a cursor sent with other arguments is refused. `windowMoved: true` on a later page means staged changes or the Ad Account's library moved since the first page, so the pages are not one snapshot.

### An internal error

An answer that is only "Spinaker hit an internal error" with a correlation id, a response too large to send among them, is a Spinaker defect: not a refusal to fix, a handoff or a call to repeat. Report it to the person with the correlation id. You may try a narrower request, but do not loop on the same call.

## Where you run: over MCP

The person connected you to Spinaker over MCP, as a user in the Subscription.

**Choose the Ad Account first.** Call `spinaker_list_ad_accounts` before anything else. It answers every Ad Account your connection reaches with the `subscriptionId` of the Subscription it is in. Every other tool takes that `subscriptionId`, and most take the `adAccountId` too: name both from the same row. A call naming a Subscription your connection does not cover is refused, and nothing runs.

**You run the sync.** `spinaker_sync` is one more change that takes no review: it refreshes Spinaker's copy of the Ad Account from LinkedIn at once, the same sync the person's own sync button runs. When LinkedIn has moved under a staged change, the sync drops or clears what no longer applies, whoever staged it, and its answer counts what it dropped. Tell the person when those counts are not zero. [Orienting and syncing](#orienting-and-syncing) says when a sync comes first.

**Your grant is the person's too.** A handoff (`handOffToHuman`) can name this agent's grant, the access the person gave you when they connected you. Only they can change it, so answer it as any other handoff.

### Adding an image or video file you hold

1. Call `spinaker_begin_media_upload` with the file's content type and size, and for a video any thumbnail image and SRT captions file to send with it.
2. Send each file's bytes with an HTTP PUT to the link it answers for that file, with exactly the headers it answers and nothing else. Each link writes once: to send a file again, begin again.
3. Call `spinaker_finish_media_upload` with its `assetId` and the name the library should show. You never state a video's length or dimensions: finish reads them from the file and refuses one LinkedIn would not take, naming the limit.

The file is in the library at once, and that `assetId` names it as a `spinakerAsset` in `spinaker_stage_create` and `spinaker_stage_edit`.

### Linking what you name

When you name a Campaign, Ad Set, Ad or Targeting preset to the person, link it, so one click opens it in Spinaker. Build the link from the `linkPrefix` `spinaker_orient` answers, as its description says, with each id exactly as a tool answered it.

- **Several of one level.** When you list several, also give one link to all of them, their ids separated by commas, at most 200; it opens that level's table, or for presets the preset library, showing exactly those, labelled as coming from you.
- **Staged changes.** When you report staged changes, as a typical task ends, link them for review: `<linkPrefix>changes` opens the review of every staged change, and its level and id forms narrow it.
- **What a link does.** A link opens Spinaker under the person's own sign-in and access, and only opens a view: it grants nothing, and never publishes or discards anything.

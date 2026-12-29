# Agent Skills

Free skills for AI coding agents, built for Claude Code. They are for people making Roblox games or automated video channels, and for new Claude Code users.

**[Roblox (11)](#roblox)** · **[Video creation (2)](#video-creation)** · **[Claude basics (4)](#claude-basics)**

## Roblox

### [Roblox Analytics Instrumentation](https://github.com/Relisheddd/roblox-analytics-instrumentation)

**Problem:** players leave or the shop earns nothing, and you can't see why.

**What it does:** reads your game, proposes a tracking plan, adds Roblox AnalyticsService calls after you approve it, and checks the code for common mistakes.

**Status:** tested with mock services and a sample project, not yet inside live Roblox. MIT licensed.

**Install:**

```bash
git clone https://github.com/Relisheddd/roblox-analytics-instrumentation ~/.claude/skills/roblox-analytics-instrumentation
```

### [Roblox Asset Doctor: Fix Silent Sounds and Animations](https://github.com/Relisheddd/roblox-asset-doctor)

Finds why sounds, animations and other assets fail in your Roblox game and walks you through the fix.

- Reads your scripts and scans them for badly written asset IDs.
- Asks for the exact error and where it happens when the code is not enough.
- Checks timing problems such as playing an animation before the character is ready.
- Walks you through permission and moderation checks in Studio and the Dashboard.
- Reports what was fixed and what you still need to test.

**Status:** not tested in live Roblox. The scanner cannot verify IDs, permissions or playback, and does not read IDs set only in Studio or in model files.

**Install:**

```bash
git clone https://github.com/Relisheddd/roblox-asset-doctor ~/.claude/skills/roblox-asset-doctor
```

### [Roblox Original Asset Maker (Beta)](https://github.com/Relisheddd/roblox-original-asset-brief)

Turns ideas and permitted references into original Roblox models, starting with a brief you approve.

**Status:** not yet tried in Claude Code or Roblox Studio. Simple static props only. MIT licensed.

**Install:**

```bash
git clone https://github.com/Relisheddd/roblox-original-asset-brief ~/.claude/skills/roblox-original-asset-brief
```

### [Roblox Shop Price Checker: Stop Stale Robux Prices (Beta)](https://github.com/Relisheddd/roblox-shop-price-check)

Helps find hard-coded or stale Robux prices in your shop and writes local tests for them.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Save Failure Tests: Catch Data-Wipe Bugs (Beta)](https://github.com/Relisheddd/roblox-save-failure-tests)

Replays failed and out-of-order saves locally to catch data-loss bugs.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Receipt Retry Tests: Stop Double Grants (Beta)](https://github.com/Relisheddd/roblox-receipt-retry-tests)

Tests repeated and failed developer product receipts so buyers are granted once.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Currency Tests: Catch Broken Purchases (Beta)](https://github.com/Relisheddd/roblox-currency-transaction-tests)

Tests shop and currency code for partial charges, negative balances and duplicate rewards.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Client Request Timeout: Stop Hanging Calls (Beta)](https://github.com/Relisheddd/roblox-client-request-timeout)

Replaces a server wait on a client with a request that times out cleanly.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Live Event Config Checker (Beta)](https://github.com/Relisheddd/roblox-live-event-config)

Checks timed event settings for bad dates and overlaps before players see them.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Round Loop State Machine (Beta)](https://github.com/Relisheddd/roblox-round-state-machine)

Turns tangled lobby, countdown and match code into testable states.

**Status:** mock-tested only, not run in Roblox Studio. MIT licensed.

### [Roblox Network Ownership Guard (Beta)](https://github.com/Relisheddd/roblox-network-ownership-guard)

Plain-Luau helper for testing server-observed ownership and movement samples against your own rules.

**Status:** offline tests only, not run in Roblox Studio; movement limits are assumed. MIT licensed.

## Video creation

### [YouTube Upload Bot: Stop Double Posts (Beta)](https://github.com/Relisheddd/youtube-no-double-posts)

Lets your upload bot re-run after a crash without posting the same video twice.

- Records every upload in a small local ledger before sending it.
- Resumes an interrupted upload instead of starting over.
- Stops and asks you when it cannot tell whether a video was posted.
- Records videos your old bot already posted so they are not sent again.
- Checks that a finished upload can be found on your channel.

**Status:** it has never uploaded to a real channel. Do one private upload and run verify before unattended use. Contacts Google's YouTube and sign-in servers. Reads your OAuth client and token files. Windows is not supported.

**Install:**

```bash
git clone https://github.com/Relisheddd/youtube-no-double-posts ~/.claude/skills/youtube-no-double-posts
```

### [AI Video Pipeline: Don't Pay Twice After a Crash](https://github.com/Relisheddd/video-pipeline-resume-guard)

Saves your paid AI jobs so a crash or re-run does not buy the same clip or voiceover again.

- Lists every paid call in your video script.
- Saves each job before and after it is sent.
- Checks on saved jobs instead of buying them again.
- Stops new jobs that would pass your spending cap.
- Records jobs you already paid for.

**Status:** not tested with a live provider. Provider billing and retry notes are unverified. The cap uses your estimates and is not a provider-side limit.

**Install:**

```bash
git clone https://github.com/Relisheddd/video-pipeline-resume-guard ~/.claude/skills/video-pipeline-resume-guard
```

## Claude basics

### [Claude Code Starter Pack (Beta)](https://github.com/Relisheddd/claude-code-starter-pack)

**Problem:** you're new to Claude Code and keep hitting limits or redoing work.

**What it does:** five small skills to check usage, ask clearly, pick a model and keep chats lean.

**Status:** savings not measured; not yet tried as installed skills in a live session. MIT licensed.

**Install:** follow the [README](https://github.com/Relisheddd/claude-code-starter-pack#install).

### [Undo Safety Net (Beta)](https://github.com/Relisheddd/undo-safety-net)

Claude Code skill: make restore points and review recovery options before discarding work.

**Status:** not yet tried in live Claude Code. MIT licensed.

### [Beginner Error Helper (Beta)](https://github.com/Relisheddd/beginner-error-helper)

Claude Code skill: explains a coding error in plain English and asks before making one fix.

**Status:** not yet tried in live Claude Code. MIT licensed.

### [Permission Prompt Explainer (Beta)](https://github.com/Relisheddd/permission-prompt-explainer)

Claude Code skill: explains what a permission prompt appears to do before you decide.

**Status:** not yet tried in live Claude Code. MIT licensed.

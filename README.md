![Foundation](assets/foundation/social/foundation-og-1200x630.png)

Foundation is a Claude Code plugin marketplace. It lists Cadence, burnrate, Headroom and Seldon, so you add one marketplace and install any of them from it.

## What's in it

- **[Cadence](https://github.com/crenshawdev/cadence)** brings engineering practices to software you'll keep running after the session ends. It works from a written spec, plans before it writes code, commits once per task, has a subagent review the work in a fresh context, and verifies the result against acceptance checks set before the build.
- **[burnrate](https://github.com/crenshawdev/burnrate)** builds a local dashboard of your own Claude Code token usage from your transcripts, and answers quick usage questions in chat.
- **[Headroom](https://github.com/crenshawdev/headroom)** reminds you to `/clear` with a toast when your session's context fills past a point you choose, and can clear for you at the safe points Cadence marks. The toast stays out of the transcript, so a reminder costs no tokens.
- **[Seldon](https://github.com/crenshawdev/seldon)** does the design work before Cadence builds. It interviews you about what you want to build, then writes a brief, a PRD, an architecture spine and a set of epics into `.planning/seldon/`, so Cadence starts from fixed boundaries and small phases.

Each plugin lives in its own repository and carries its own version. Foundation only points at them, so a new release of a plugin needs no change here.

## Install

```
claude plugin marketplace add crenshawdev/foundation
claude plugin install cadence@foundation
claude plugin install burnrate@foundation
claude plugin install headroom@foundation
claude plugin install seldon@foundation
```

To pick up a new release later:

```
claude plugin marketplace update foundation
claude plugin update cadence@foundation
```

## If you already have one of these installed

Each plugin also has its own marketplace, and installs from there (`cadence@cadence`, `burnrate@burnrate`) keep working and keep getting updates. You don't have to switch.

If you do switch, remove the old install first:

```
claude plugin uninstall cadence@cadence
claude plugin install cadence@foundation
```

Don't leave both enabled. When two enabled plugins share a name, Claude Code leaves out the hooks of one of them.

The commands don't change either way. The prefix on a command comes from the plugin's name, so `/cadence:cad-progress` is the same from both marketplaces.

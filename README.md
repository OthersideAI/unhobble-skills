# Unhobble for Codex and Claude Code

[Unhobble](https://unhobble.com) lets developers earn money from optional sponsored footers in their coding agent’s replies. This skill guides you through setup, checks an existing connection, and helps you turn footers off.

## Add the guide

```sh
npx skills add OthersideAI/unhobble-skills --skill unhobble
```

Choose your agent and installation scope. If you already have a skill named `unhobble`, check its source before proceeding. Keep any existing customizations.

Installing this guide leaves ads off for new users and preserves existing settings. You can [read the instructions](skills/unhobble/SKILL.md) before installing.

## Try it

- “Help me set up Unhobble in Claude Code.”
- “Check whether my Codex hooks are working.”
- “Turn off Unhobble footers in Codex and keep my account linked.”

The separate [Unhobble setup](https://unhobble.com/connect) requires Node.js 22 or newer. With your approval, it installs user-wide hooks for the app you choose. You approve your own connection in the browser and review hook permissions in the app.

In balanced mode, Unhobble checks for an ad every fifth eligible message across chats and projects. Sponsors may be unrelated to your work. A local check reports the delivery ID when a footer matches. Availability and earnings depend on funded campaigns, eligibility and review.

Starting in version 0.4.4, the installer reports the package version and app type when it writes a changed installation. Set `DO_NOT_TRACK=1` in the installer environment to skip this count.

## Turn it off

Use the [disable instructions](skills/unhobble/SKILL.md#turn-off-or-disconnect) for each app you enabled. Removing this guide alone leaves the separate hooks and account connection in place. You can manage connections and earnings in [your account](https://unhobble.com/account).

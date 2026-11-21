# Firstage skills

Make a private photobook, calendar or card set draft from the photos in your Firstage library by chatting with an AI assistant. The assistant agrees on the photos and a theme with you, saves the draft in your Firstage account and gives you a link to it; you review, edit and order in Firstage. The full guide is at https://docs.firstage.ai/en/ai/connect/.

This repository is generated from the Firstage source; changes made here by hand are overwritten.

Plans and menus below were checked on 2026-11-21. Verified means we read the provider's own help page, observed means we saw only an excerpt of it, and unverified means we could not confirm it.

## Use it in Claude.ai

1. Connect Firstage: Customize → Connectors → Add custom connector, enter `https://api.firstage.ai/mcp` and sign in with your Firstage account. Every plan can add custom connectors, and the Free plan allows one (verified). On Team and Enterprise, an admin adds it under Organization settings → Connectors.
2. Add a skill: download `firstage-photobook.zip`, `firstage-calendar.zip`, `firstage-cards.zip` from the [latest release](https://github.com/firstage-ai/skills/releases/latest), then Customize → Skills → Upload a skill. Code execution must be on (verified).
3. Ask in your own words, for example: "Make a photobook draft from my photos of last summer's trip to Lisbon."

## Use it in ChatGPT

- A custom MCP server that can save drafts needs a Business, Enterprise or Edu workspace (observed). Add Firstage at chatgpt.com/plugins → + → Add custom MCP server with `https://api.firstage.ai/mcp`.
- On Pro, a custom MCP server can only read (observed), so it cannot save a draft. Plus is unverified, and Free and Go cannot add one (observed).
- Skill upload is documented for Business, Enterprise and Edu workspaces (observed): Skills → Create → Upload from your computer, with a zip from the latest release.
- Without skill upload, paste [setup-prompt.md](./setup-prompt.md) into a new chat or into a Project's instructions.

## Use it in the Gemini app

1. Connect Firstage on the web: gemini.google.com → Settings → Connected Apps → Custom apps → Add a custom app, and enter `https://api.firstage.ai/mcp` as the MCP server URL. Custom apps are open to personal Google accounts in the US, aged 18 or over, in English, with Gemini history on (verified). Once added on the web, the app also works on mobile.
2. Add a skill on the web: Customize → Skills, then upload a zip from the latest release (verified).
3. Gemini asks you to confirm every change it makes in Firstage (verified).

## Themes and looks

- [Photobook themes](./skills/firstage-photobook/references/themes.md)
- [Calendar themes](./skills/firstage-calendar/references/themes.md)
- [Card families](./skills/firstage-cards/references/themes.md)

Looks, proven arrangements you can ask for by describing them, are listed at the end of the photobook themes.

## What it never does

The skills and the connector never upload photos, order, pay, publish or delete. Upload photos in Firstage first, and review, edit and order in the Firstage editor.

## For developers

In Claude Code, this repository is also a plugin marketplace:

```sh
claude plugin marketplace add firstage-ai/skills
claude plugin install firstage@firstage
```

Then sign in to the Firstage server from `/mcp`. Any other MCP client connects to `https://api.firstage.ai/mcp` and signs in with a Firstage account.

## Privacy and support

- Privacy policy: https://firstage.ai/en/legals/privacy
- Support: contact@firstage.ai

## License

MIT. See [LICENSE](./LICENSE).

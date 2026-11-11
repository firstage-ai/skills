# Firstage for Claude Code

Make and edit private Firstage photobook drafts from the photos in your Firstage library. This repository is generated from the Firstage source; changes made here by hand are overwritten.

## What it does

- Connects Claude Code to the Firstage MCP server (https://api.firstage.ai/mcp); you sign in with your Firstage account.
- Adds the firstage-photobook skill: Claude chooses photos from your Firstage library, composes a photobook and saves it as a private draft, or proposes changes to a saved photobook and applies them after you approve.

## What it does not do

- It does not upload photos: upload them in Firstage first.
- It does not order, take payment, publish or delete. You review, edit and order a book in the Firstage editor.

## Install

```sh
claude plugin marketplace add firstage-ai/skills
claude plugin install firstage@firstage
```

Then sign in to the Firstage server from `/mcp` in Claude Code.

## Privacy and support

- Privacy policy: https://firstage.ai/en/legals/privacy
- Support: contact@firstage.ai

## License

MIT. See [LICENSE](./LICENSE).

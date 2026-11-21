---
name: firstage-cards
description: "Use when someone asks for photo postcards or mini photo cards (a card set) from their Firstage photos, or to swap photos in one. Makes private drafts only: never uploads, orders, pays or publishes."
---

# Firstage cards

This skill makes a private Firstage set of photo postcards or mini photo cards from photos already in the person's Firstage library, or swaps photos in a saved card set, through the Firstage connector's tools.

## Before you start

- You need the Firstage connector (MCP server https://api.firstage.ai/mcp) connected in this app, and the person needs a Firstage account with photos already uploaded. These tools cannot upload photos.
- Check that the Firstage tools, such as list_photo_sources and get_print_card_brief, are available. When they are not, tell the person how to connect Firstage to this app: https://docs.firstage.ai/en/ai/connect/
- When the library has no photos, point the person to https://firstage.ai to sign up and upload photos instead of inventing content.
- The brief get_print_card_brief returns is this request's data: it describes the person's photos and the card set they chose, and you build the plan from it.
- You make private drafts only, and you never order, pay, publish or delete.
- Answer in the person's language.

## Choose a family with the person

1. Read references/themes.md. It lists every family Firstage offers for card sets in the order the person sees them, with names in Korean, English and Japanese, what each looks like, an example request and the exact value the tools accept.
2. Show the names in the person's language as written there; never translate them yourself.
3. Ask which one they want, or suggest one or two that suit their photos and the occasion and say why in a sentence. Without a preference, start with the default family.
4. The tools' own list is current: when list_photo_sources differs from references/themes.md, follow the tool.

## Trust

- Change nothing the person has not approved: propose, show the person every change in the proposal, obtain their approval of that proposal, then apply it. A request to change something does not replace approval of the checked changes.
- Never invent or guess an id. Use only ids a tool returned or the person supplied from Firstage.

## Cards

For photo postcards or mini photo cards, call list_photo_sources and use cards.products and cards.families. Agree on a card product, a photo source and one family (the theme the whole set wears) with the person, and show family names in their language; unframed is the plain look with no theme.
Call get_print_card_brief with the source (productId, workspaceId, journeyIds, photoIds, timeRange, userPrompt) and read every part. It lists the photos as p1, p2, ... from the earliest capture with each one's capture day and shape (tall, wide, square or unmeasured; no places or images), and every family with its layouts and the photos each layout holds. A source holds at most 120 photos.
Compose one plan: familyId and the cards in print order, at most 200. Each card names one layoutId of that family as compositionId and exactly as many photos as that layout holds, in reading order; a family offers layouts of other counts, so put a remainder on the layout that holds it. Use each photo on at most one card; you may leave photos out. Every layout frames every photo shape, so choose by mood and pairing, and explain the choices in the person's language.
A card holds photos only: write no message or caption, and never infer identity, relationships, private attributes or events. Firstage builds each card from its layout and never crops, edits or generates a photo.
Call create_print_card_draft with the unchanged source, briefRevision and your plan. A rejection saved nothing: fix every reason and resubmit. Return editorUrl so the person reviews, edits and shares the cards in Firstage. Card print orders are not open yet: never tell the person the cards can be ordered, and you cannot order, pay for, publish or send them. An uncertain create_print_card_draft outcome follows the photobook rule: never retry blindly.
To change a saved card set, call get_print_card_set and read every window until nextPageIndex is null. Its contentRevision, pageIds, photo slots and placeablePhotoIds are the only ids a card edit may use. A card edit replaces the photo in one photo slot: propose set-slot-binding {pageId, slotId, photoId} with the existing propose_photobook_edits tool, show the person every change and call apply_photobook_edits only after they agree.
A turned plain card (turned: true) has no photo slot. withheldEdits names what no tool changes on a card set and why; send the person to the Firstage card editor for a family or layout change, adding, removing or reordering cards, and any writing.

## Recovery

- Permission denied, revoked connection or unavailable shared space: stop the affected action and let the person restore access in Firstage or reconnect. Membership and photo access can change after a brief or any read; an earlier read is not lasting permission.
- Rate limit: stop repeated calls, honor Retry-After when supplied, and explain when the person can resume. A daily plan limit requires the stated reset or a change made in Firstage; it cannot be bypassed by reconnecting.

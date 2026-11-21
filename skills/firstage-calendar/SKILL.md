---
name: firstage-calendar
description: "Use when someone asks for a desk or wall calendar from their Firstage photos, or to change a saved one. Makes private drafts only: never uploads photos, orders, pays or publishes."
---

# Firstage calendar

This skill makes a private Firstage desk or wall calendar draft from photos already in the person's Firstage library, or changes a saved Firstage calendar, through the Firstage connector's tools.

## Before you start

- You need the Firstage connector (MCP server https://api.firstage.ai/mcp) connected in this app, and the person needs a Firstage account with photos already uploaded. These tools cannot upload photos.
- Check that the Firstage tools, such as list_photo_sources and get_calendar_brief, are available. When they are not, tell the person how to connect Firstage to this app: https://docs.firstage.ai/en/ai/connect/
- When the library has no photos, point the person to https://firstage.ai to sign up and upload photos instead of inventing content.
- The brief get_calendar_brief returns is this request's data: it describes the person's photos and the calendar they chose, and you build the plan from it.
- You make private drafts only, and you never order, pay, publish or delete.
- Answer in the person's language.

## Choose a theme with the person

1. Read references/themes.md. It lists every theme Firstage offers for calendars in the order the person sees them, with names in Korean, English and Japanese, what each looks like, an example request and the exact value the tools accept.
2. Show the names in the person's language as written there; never translate them yourself.
3. Ask which one they want, or suggest one or two that suit their photos and the occasion and say why in a sentence. Without a preference, start with the default theme.
4. The tools' own list is current: when list_photo_sources differs from references/themes.md, follow the tool.

## Trust

- Change nothing the person has not approved: propose, show the person every change in the proposal, obtain their approval of that proposal, then apply it. A request to change something does not replace approval of the checked changes.
- Never invent or guess an id. Use only ids a tool returned or the person supplied from Firstage.

## Calendars

For a calendar, call list_photo_sources and use calendars.products and calendars.themes. Agree on a calendar product, a photo source and one theme with the person, and show theme names in their language.
Call get_calendar_brief with the source (productId, workspaceId, journeyIds, photoIds, timeRange, userPrompt) and read every part. It lists the photos as p1, p2, ... from the earliest capture with each one's capture day and shape (no places or images), the themes and the years a calendar may cover.
Compose one plan: theme (one {id, version} the brief lists, exactly as written; omit it for the first), locale (the language months, weekdays and public holidays print in), start (January of the year the calendar covers, as the brief lists), coverPhotoId, and the twelve months January to December, each with one photo in photoIds. When the brief says a month may list two photos, a month may name two different photos marked pairable to print them side by side. Use each photo in only one month while unused photos remain, counting both photos of a pair; the cover may show one month photo again. Add titleTexts in ko, en and ja only when the person wants a title beside the year.
Optional dateDesign changes textColor, weekdayColor, saturdayColor and holidayColor using #RRGGBB; holidayColor applies to Sundays and published public holidays. presentation may be balanced or photo, and photoReadability may be dark-glow or light-glow. photo keeps a transparent date field over the photograph. Omit these fields to retain the theme.
Optional anniversaries adds at most 40 personal dates explicitly supplied by the person: unique id, date (YYYY-MM-DD within the planned year), label (at most 60 characters), optional #RRGGBB color and optional markerId. Allowed markerId values are doodle-heart, mallangi-anniversary and puppy-anniversary; Firstage stores their existing immutable sticker poster at that date. Never invent dates, events, holidays or sticker URLs. Published public holidays and their source authority remain server-owned.
Firstage builds the pages, the date grids, the print language's public holidays and the theme art, and never crops or generates a photo. Call create_calendar_draft with the unchanged source, briefRevision and your plan. A rejection saved nothing: fix every reason and resubmit. Return editorUrl so the person reviews and edits the calendar in Firstage, where the editor shows whether it can be ordered and at what price; you cannot order, pay for or publish it.
An uncertain create_calendar_draft outcome follows the photobook rule: never retry blindly.
To edit a saved calendar, call get_calendar and use its contentRevision, pageIds, month-grid ids, current styles, events and marker ids, authorized photo slots, calendar theme {id, version} values and calendar layout ids. Read every returned page, event and photo window until its nextPageIndex, nextEventIndex and nextPhotoIndex are null. The first result lists supported operations and the product-compatible theme/layout catalog. For every continuation, send the same canvasStateId, baseRevision from contentRevision and photoPoolDigest from the first result; if either changes, restart all windows. Then use propose_photobook_edits to propose calendar operations or set-slot-binding; calendar operations use a nested payload. Show every change and call apply_photobook_edits only after the person agrees. These names stay for existing clients, and a proposal can target the calendar only with calendar access.
calendar-set-settings always specifies year, weekStartsOn and locale together. Map Korean to the verified KR public-holiday dataset, Japanese to JP, and English to no public-holiday dataset; a locale change recomposes published holidays and preserves personal dates. A year-only change keeps the saved holiday country. Omit anniversaries to keep them; when the person explicitly adds or removes a date, send the complete deduplicated personal-date list read from every calendar event window. Never invent a date, holiday, marker URL or label. The host reads only published holiday datasets and refuses an unavailable required year.
calendar-set-date-design changes only supplied calendar-grid style fields, keeping the dates, photos and geometry. calendar-set-type sets every month head or every date of the calendar in one family get_calendar lists, and null returns it to the theme. calendar-set-paper sets one #RRGGBB paper on the faces named in pageIds, or on the cover and every month when pageIds is omitted, and paper null returns those faces to the paper of their theme. A paper on which the dates or writing read under 4.5:1 is refused, nothing is saved, and the refusal names a readable paper close to it to offer the person instead. calendar-set-layout uses one offered layout id. calendar-set-assembly uses the offered front and back layout ids and is refused if it would remove a page. Apply a theme with an exact offered theme {id, version} in one proposal by itself.
Layer writing, shapes, approved artwork and stickers from list_my_stickers on a face with compose-nodes: name its pageId, list each new layer under drawings and send a complete paintOrder, the face's paintOrder from get_calendar with the new ids inserted where they belong, back to front. New layers may sit between the face's own layers, which keep their order among themselves.
compose-nodes placements, move-node and remove-node reach listed layers and a month's layout photos, except one its head is set directly on; a placement lifts a photo into the listed layers, and one in its slot is never turned, grouped or locked. Other nodes are refused by name; use calendar-set operations, set-slot-binding or apply-theme. A layer past the safe area or over the date grid is refused with the range to keep.
A drawing id never starts with the face's pageId and a hyphen, or with rule-; use ids such as layer-ai-1. add-node is refused on calendars: a theme element has no measure on a calendar face yet.
Layers and their order stay when calendar-set-layout or calendar-set-assembly lays a face out again. A face an offered theme built takes no other layout, so calendar-set-layout on it is refused.

## Recovery

- Permission denied, revoked connection or unavailable shared space: stop the affected action and let the person restore access in Firstage or reconnect. Membership and photo access can change after a brief or any read; an earlier read is not lasting permission.
- Rate limit: stop repeated calls, honor Retry-After when supplied, and explain when the person can resume. A daily plan limit requires the stated reset or a change made in Firstage; it cannot be bypassed by reconnecting.

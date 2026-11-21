# Magazine page

A magazine article page: five photos on white paper under a bold slab-serif title, place names ruled in blue, Japanese body text and captions, and handwritten notes whose arrows point at the photos.

It holds:

- a photobook page
- a photobook spread, beside one photo that fills the facing page

Names:

- ko: 잡지 지면
- en: Magazine page
- ja: 雑誌風の誌面

What it expresses:

- ko: 흰 종이에 사진 다섯 장과 굵은 슬랩 세리프 제목을 얹은 잡지 기사 지면으로, 장소 이름 밑에는 파란 줄이 그어지고 일본어 본문과 캡션 사이에서 손글씨 메모가 화살표로 사진을 가리켜요.
- en: A magazine article page: five photos on white paper under a bold slab-serif title, place names ruled in blue, Japanese body text and captions, and handwritten notes whose arrows point at the photos.
- ja: 白い紙に写真五枚と太いスラブセリフの題を置いた雑誌記事の誌面で、地名の下には青い線が引かれ、日本語の本文とキャプションのあいだから手書きのメモが矢印で写真を指します。

Example requests:

- ko: 주말 시장 사진 다섯 장으로 일본 잡지 기사처럼 한 페이지 만들어 줘. 제목은 크게, 장소 이름 밑에는 파란 줄, 메모에는 화살표.
- en: Make one page from my five market photos like a Japanese magazine article: a big title, a blue rule under each place name, and arrows from handwritten notes.
- ja: 市場の写真5枚で、日本の雑誌記事みたいな1ページを作って。大きなタイトル、場所名の下に青い線、手書きメモに矢印をつけて。

## Build it

1. `list_photo_sources`: Agree with the person on the photos for one page, such as a morning at a market or a walk through a town, and on five of them: a tall street scene, an upright stall or close view, one to cut round, a wide scene and a small detail such as a shop window.
2. `get_photobook_brief`: For a new book, read the whole brief for those photos before planning. Skip this step for a saved book.
3. `create_photobook_draft`: For a new book, make the private draft from those photos. Skip this step for a saved book.
4. `get_photobook`: Read the draft or the saved book and agree with the person on one page that holds at least five photo frames, and on the five photos for it from its bound photos or unplacedPhotoIds.
5. `get_design_manifest`: Read the page's safe area and the bundled fonts. The arrangement area is upright, 1487 wide to 1920 tall; scale the whole arrangement below to fit inside the safe area, keeping its proportions.
6. `propose_photobook_edits`: Send one proposal in this order: set-background with white paper (#FFFFFF); set-slot-binding for each chosen photo not yet on the page; one compose-nodes that places the five photo nodes into the frames below with photoFit cover, the circle with its clip; remove-node for every photo frame left empty; a second compose-nodes with shape drawings, each with tier foreground so the person can click, move and turn it like a shape they add: a short black rule (#1A1A1A) under each section number, a blue rule (#2E6690) under each line of each place name, a dotted black rule across the page between the two sections, two thin curved arrows and one short straight arrow (#4A4A4A) from the handwritten notes toward the photos, a rounded dark grey card (#5F5B53) with white dotted edges and a white rule over the lower left of the first photo, and a white speech bubble over its upper right; a third compose-nodes with the text drawings and a complete paintOrder that keeps the photos at the back, the shapes over them and every text on top. Set the words in black (#1A1A1A) unless named otherwise: a short bold kicker, a large title in Alfa Slab One and a two-line lede, all set right across the top, the kicker and lede in Noto Sans KR, with a small credit in Poppins; for each section a number over a small label in Poppins, the place name in two lines of Alfa Slab One over its reading in grey (#4A4A4A), and a bold body paragraph in Noto Sans KR; three notes in Yomogi (#4A4A4A), each beside its arrow, and the bubble's words in Yomogi; a caption in Noto Sans KR under the upright photo and under the wide one; and the card's title, name and notes in white Noto Sans KR. Then send set-text-style on the two section labels and the card's words so each line takes its own size and weight. Write the words with the person, in Japanese or the language they ask for, and never invent places or events. On a spread, set the arrangement on the right face, fill the left face edge to edge with one photo (a compose-nodes placement at x 0, y 0, width 50, height 100 of the spread) and set both faces to white paper.
7. Show the person every change in the proposal with its page and its value before and after, offer the returned editorUrl, and wait for their approval of that proposal.
8. `apply_photobook_edits`: Apply only the approved proposalId, then read the book again with get_photobook and give the person editorUrl.

## Frames

Boxes are in percent of the arrangement area, from its top-left corner. Send each clip geometry as the placement's clip { geometry }, in the photo's own 0 to 100 box; a tool named instead means the placement sends the clip that tool returned, unchanged; none means the placement sends no clip and the photo keeps its rectangle.

| Frame | Shape | x | y | Width | Height | Clip geometry |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | tall rectangle | 0 | 12.08 | 42.84 | 48.18 | none |
| 2 | upright rectangle | 64.36 | 23.54 | 35.64 | 33.75 | none |
| 3 | circle | 37.12 | 38.28 | 26.9 | 20.83 | `{"kind":"ellipse"}` |
| 4 | wide rectangle | 30.4 | 62.6 | 69.6 | 31.41 | none |
| 5 | small upright rectangle | 8.07 | 83.96 | 16.14 | 16.04 | none |

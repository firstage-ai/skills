# Vertical-text magazine spread

A magazine spread on warm white paper: two square photos side by side under a small header and a thin rule, an English paragraph and a vertical Japanese one beneath each, and a vertical title down the middle. The following page sets four photos over an article in three columns.

It holds:

- a photobook page
- a photobook spread, beside one photo that fills the facing page

Names:

- ko: 세로쓰기 잡지 펼침면
- en: Vertical-text magazine spread
- ja: 縦書きの見開き誌面

What it expresses:

- ko: 따뜻한 흰 종이 위 잡지 펼침면으로, 나란히 놓인 정사각형 사진 두 장 위로 작은 머리글과 가는 선이, 아래로 영어 글과 세로쓰기 일본어 글이 놓이고 가운데에는 세로 제목이 서요. 다음 페이지에서는 사진 네 장 아래로 기사가 세 단으로 이어져요.
- en: A magazine spread on warm white paper: two square photos side by side under a small header and a thin rule, an English paragraph and a vertical Japanese one beneath each, and a vertical title down the middle. The following page sets four photos over an article in three columns.
- ja: 温かみのある白い紙の見開きで、並んだ正方形の写真二枚の上に小さな見出しと細い線が通り、下には英語の文章と縦書きの日本語の文章が添えられ、中央には縦書きの題が立ちます。続くページでは写真四枚の下に記事が三段組みで流れます。

Example requests:

- ko: 교토 사진으로 일본 잡지 같은 펼침면을 만들어 줘. 가운데에는 제목을 세로로 크게, 사진 아래에는 일본어 글을 세로쓰기로 넣어 줘. 다음 페이지는 사진 네 장 아래에 글을 세 단으로 나눠 줘.
- en: Make a spread from my Kyoto photos like a Japanese magazine: a big vertical title down the middle and Japanese text running vertically under the photos. Then a page with four photos and an article in three columns below them.
- ja: 京都の写真で、日本の雑誌みたいな見開きを作って。真ん中に大きく縦書きのタイトル、写真の下には日本語の文章を縦書きで。次のページは写真4枚の下に記事を3段組みで入れて。

## Build it

1. `get_photobook`: Read the saved book and agree with the person on where the look goes. It has two arrangements: the opening, two square photos with their writing and a vertical title, which goes across a spread whose layout holds at least two photo frames, with its middle on the gutter; and the column page, four photos over an article in three columns, which goes on a page that holds at least four photo frames, or on the right face of a spread that holds at least five, beside one photo that fills the left face. Never put the opening on a single page: its writing would print too small to read. Agree on the photos from its bound photos or unplacedPhotoIds: two for the opening, each cropped to a square, four for the column page and, on a spread, one more for the facing page. Agree on the words too, short enough to fit at the sizes below, which print every word large enough to read on both square books: a header of at most 20 characters in capitals, such as the name of the trip, and the page numbers; under each opening photo an English paragraph of at most 30 words and a paragraph to set vertically of at most 60 characters, in Japanese or Korean, with any Latin letters in it in capitals; a title in two parts of at most 3 characters each, such as two places, with the small word that joins them, such as と, and the same title as one English line in capitals of at most 18 characters; and for the column page an article of at most 75 words in two paragraphs. In vertical text kana, kanji and Hangul stand upright and Latin letters turn sideways. Write the words with the person, shorten the words rather than the type, and never invent places, dates or events.
2. `get_design_manifest`: Read the page's safe area, its size in mm and the bundled fonts, Jost, Spectral and Shippori Mincho among them. The opening's arrangement area is landscape, 1200 wide to 909 tall: scale it to fit inside both faces' safe areas taken together, keeping its proportions and its middle on the gutter. The column page's arrangement area is upright, 1200 wide to 1812 tall: scale it to fit inside the page's safe area, or on a spread inside the right face's. Each type size below is in percent of the scaled arrangement's width and prints at least 7 pt on both square books, 21 cm and 19.8 cm, the English paragraphs and the article larger still so their lowercase reads as clearly as the Japanese; keep these sizes on either book.
3. `propose_photobook_edits`: Send one proposal for the opening and another for the column page, each in this order: set-background with warm white paper (#F5F1ED); set-slot-binding for each chosen photo not yet on the page; one compose-nodes that places the photo nodes into the frames below with photoFit cover, together with every photo frame left empty, each at the box of that arrangement's last photo; remove-node for each frame left empty; a second compose-nodes with each thin rule as a shape drawing with tier foreground, fill #1F1D1B and geometry { kind: 'rect' }, so the person can click and move it like a shape they add; and a third compose-nodes with the text drawings, in #1F1D1B with fontStyle normal and aligned left unless named otherwise, and a complete paintOrder that keeps the photos at the back, the rules over them and every text on top. Give each drawing a new unique nodeId. Write each block that is set vertically or in columns with its first paragraph only, because written whole before it flows it would grow past its box. Then send set-text-style on each of those blocks with its fontFamily, fontWeight 400, fontStyle normal, its tracking and lineHeight, textCase none, align left, and its writingMode, columnCount and columnGap; and last, set-node-props with props { text } giving each of those blocks whose text has more than one paragraph its whole text. By box x, y, width, height in percent of the opening: the rules at 3.57, 5.85, 43.66, 0.09 and 52.5, 5.85, 43.75, 0.09; the page numbers and the headers in "'Jost', 'Noto Sans KR', sans-serif", about 1.2% of the arrangement width tall with lineHeight 1.2 and tracking 0.18, the left page number at 3.57, 2.9, 6, 2.3, the left header aligned right at 25.23, 2.9, 22, 2.3, the right header at 52.5, 2.9, 22, 2.3 and the right page number aligned right at 90.25, 2.9, 6, 2.3; the English paragraphs in "'Spectral', 'Noto Serif KR', serif", about 1.44% tall with lineHeight 1.44, at 3.39, 73.4, 17.6, 22 under the left photo and at 62, 73.4, 17, 22 under the right; and in "'Shippori Mincho', 'Noto Serif KR', serif", each set vertical with columnCount 1 and columnGap 2: the vertical paragraphs, about 1.2% tall with lineHeight 1.95 and tracking 0, at 22.6, 73.4, 16.4, 19.2 and 80.74, 73.4, 16.4, 19.2, each Japanese paragraph opening with a full-width space; the English title line, about 1.2% tall with lineHeight 1.5 and tracking 0.04, at 40.4, 73.4, 1.8, 23.4; the title's first part at 56.65, 75.24, 2.77, 16.51 and its second part at 44.51, 75.24, 2.77, 16.51, since vertical lines read from right to left, each about 2.77% tall with lineHeight 1 and tracking 0.45; and the joining word between them, about 1.96% tall with lineHeight 1 and tracking 0, at 51.61, 81.01, 1.96, 2.83. In percent of the column page: the rule at 7.28, 5.99, 86.92, 0.09; the page number at 6.95, 3, 12, 2.3 and the header aligned right at 54.21, 3, 40, 2.3, both in "'Jost', 'Noto Sans KR', sans-serif", about 2.4% tall with lineHeight 1.2 and tracking 0.18; and the article in "'Spectral', 'Noto Serif KR', serif", about 2.87% tall with lineHeight 1.43 and tracking 0, at 7.28, 73.6, 86.92, 23, set horizontal with columnCount 3 and columnGap 2. On a spread, place everything in percent of the whole spread and set both faces to the paper; for the column page, start with set-slot-binding for the facing photo and a compose-nodes that fills the left face edge to edge with it (a placement at x 0, y 0, width 50, height 100 of the spread), then set both faces to the paper and set the column page on the right face.
4. Show the person every change in the proposal with its page and its value before and after, offer the returned editorUrl, and wait for their approval of that proposal.
5. `apply_photobook_edits`: Apply only the approved proposalId, then read the book again with get_photobook and give the person editorUrl. Tell them in their language that each block keeps its direction and columns as settings they can change in the Firstage editor: select the block, open Properties and, under Layout, set Writing direction to Horizontal or Vertical, and Columns and Column gap (in Korean 속성, 배치, 글 방향, 가로쓰기, 세로쓰기, 단, 단 간격; in Japanese プロパティ, 配置, 文字の向き, 横書き, 縦書き, 段組み, 段間). Each thin rule is an ordinary shape they can select, move or delete.

## Frames

Boxes are in percent of the arrangement area, from its top-left corner. Send each clip geometry as the placement's clip { geometry }, in the photo's own 0 to 100 box; a tool named instead means the placement sends the clip that tool returned, unchanged; none means the placement sends no clip and the photo keeps its rectangle.

| Frame | Shape | x | y | Width | Height | Clip geometry |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | square, left of the opening | 2.5 | 11.56 | 44.64 | 59.2 | none |
| 2 | square, right of the opening | 52.5 | 11.56 | 44.64 | 59.2 | none |
| 3 | square, top left of the column page | 5.3 | 11.62 | 44.37 | 29.61 | none |
| 4 | square, top right of the column page | 49.83 | 11.62 | 44.37 | 29.61 | none |
| 5 | square, bottom left of the column page | 5.3 | 41.34 | 44.37 | 29.61 | none |
| 6 | square, bottom right of the column page | 49.83 | 41.34 | 44.37 | 29.61 | none |

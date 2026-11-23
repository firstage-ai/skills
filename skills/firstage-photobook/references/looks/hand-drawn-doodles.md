# Hand-drawn doodles

A loose white pen line circles the person in a photo that fills the page, a square inset sits in a frame scribbled three times round, and hand lettering in white, cream and yellow runs among a hand-drawn music player, notes and stars.

It holds:

- a photobook page
- a photobook spread, beside one photo that fills the facing page

Names:

- ko: 손그림 낙서
- en: Hand-drawn doodles
- ja: 手描きの落書き

What it expresses:

- ko: 페이지를 채운 사진 속 사람을 흰 펜 선이 느슨하게 감싸고 세 번 덧그린 틀 안에는 정사각형 사진이 들어가며, 손으로 그린 음악 플레이어와 음표, 별 사이로 흰색과 크림색, 노란색 손글씨가 놓여요.
- en: A loose white pen line circles the person in a photo that fills the page, a square inset sits in a frame scribbled three times round, and hand lettering in white, cream and yellow runs among a hand-drawn music player, notes and stars.
- ja: ページいっぱいの写真の人物を白いペンの線がゆるく囲み、ぐるぐると三重に描いた枠には正方形の写真が入り、手描きの音楽プレーヤーや音符、星のあいだに白やクリーム色、黄色の手書き文字が並びます。

Example requests:

- ko: 이 페이지를 손그림 낙서로 꾸며 줘. 사진 속 나를 흰 펜 선으로 둘러 주고 음표랑 별도 그려 줘. 아래에는 손글씨로 '맑은 날'이라고 써 줘.
- en: Doodle over this page for me: a white pen line around me in the photo, a few music notes and stars, and "Sunny day" in handwriting at the bottom.
- ja: このページを手描きの落書き風にして。写真の私を白いペンの線で囲んで、音符や星も描いて。下には手書きで「Sunny day」と入れて。

## Build it

1. `get_photobook`: Read the saved book and agree with the person on one page that holds at least two photo frames, or a spread that holds at least three, and on its photos from its bound photos or unplacedPhotoIds: one to fill the page with a person or thing standing clear against open ground, water or sky, which the pen line goes around; another moment from the same day for the square inset; and on a spread a third for the facing page. Agree on the words too: a small word and a two-line phrase for the left side, a song or title with the time played and its length for the hand-drawn player, and a short two-line phrase for the foot. Write the words with the person and never invent places, dates or events.
2. `get_photo_previews`: When this connection lists get_photo_previews, call it with canvasStateId and the attachmentId of the photo that fills the page, and trace the outline of the person or thing the line goes around, in percent of the photo as the first frame shows it once photoFit cover trims it to 3 wide by 4 tall. When the connection does not list it or the preview is skipped, ask the person where in the photo they stand, such as the right half from the middle down, and loop the line round that area; if they would rather not say, leave the line out.
3. `get_design_manifest`: Read the page's safe area and the bundled fonts, Gaegu and Yomogi among them. The arrangement area is upright, 1200 wide to 1600 tall; scale the whole arrangement below to fit inside the safe area, keeping its proportions, so the inset, the player, every word and every doodle away from the person stay inside it. The first frame alone grows, keeping its 3 wide by 4 tall shape, to the smallest box that covers the whole face through the bleed (x 0 to 100 of a page, 50 to 100 of a spread), its foot on the face's foot and its middle on the face's middle across. Read the boxes of the line around the person, the three motion lines, the stars at 86, 32.5 and 88.5, 37.6 and the flagged eighth note in percent of that grown frame instead of the arrangement, so they stay beside the person, and turn them into percent of the arrangement before drawing them.
4. `propose_photobook_edits`: Send one proposal in this order: set-slot-binding for each chosen photo not yet on the page; one compose-nodes that places the two photo nodes into the frames below with photoFit cover, together with every other node on the page the look does not use, such as the layout's caption or a photo frame left empty, each at the first frame's box; remove-node for each of those other nodes; a second compose-nodes with the line around the person, unless it was left out; a third with the doodles; and a fourth with the words. Send no paintOrder: shape drawings with tier foreground go over the photos and text drawings on top. Draw every pen line as a shape drawing with tier foreground, its ink as fill and geometry { kind: 'path', d }, where d is the line's filled outline in the drawing's own 0 to 100 box: one closed ring for each line, out along one side of its middle line and back along the other with round ends, every ring wound the same way so lines that cross stay filled, and a dot as a small circle one line width across. A line is 0.9% of the arrangement width wide, which in a drawing's own box is 90 ÷ the box width across and 67.5 ÷ the box height down, both in percent of the arrangement; keep the middle line half a line width inside the box so the outline stays within 0 to 100, and let it waver a little, as a hand does. Write coordinates with at most two decimals. A shape holds at most 16000 characters and 2000 commands; split a longer line into two shapes. The line around the person is one closed white (#FFFFFF) loop about 2.3% of the arrangement width outside their outline, its box the loop's own bounds. The doodles are each their own shape, in white (#FFFFFF) unless named otherwise, by box x, y, width, height: a rough rectangle scribbled three times round the inset, each loop a little off the last, at 4.8, 10, 42.2, 31.9; a music player, a rough rectangle with a progress line across at 56% of its height, a dot on that line at 64% of its width and below it two left-pointing triangles, two short upright bars and two right-pointing triangles, at 60.4, 11.2, 32, 17.4; five short rays fanning out above the player at 51.2, 4.8, 8, 6; two beamed eighth notes at 86.5, 4.2, 6, 4.5; one flagged eighth note at 85, 44.5, 6.5, 7.9; four-pointed stars at 86, 32.5, 4.5, 3.4, at 88.5, 37.6, 3, 2.25, at 14, 61.2, 4.5, 3.4 and at 20.5, 62.6, 3, 2.25; three nested curved motion lines at 76.5, 36.2, 5, 5.4; and two exclamation marks in yellow (#F2C230) at 21.5, 86, 5.5, 9. The words are text drawings in Gaegu, or in Yomogi for kana and kanji, aligned left unless named otherwise: the small word in yellow (#F2C230) with fontStyle bold, about 5.5% of the arrangement width tall, in the box 6, 44.2, 24, 4.8; the two-line phrase in cream (#F6ECD2), bold, about 7.3% tall with lineHeight 1, in 5, 49.4, 25, 11.2; the song or title in white (#FFFFFF), bold, about 3.8% tall, in 64.5, 12.6, 26, 4 inside the player; the time played and the length in white, about 2.3% tall, in 63.6, 18.1, 8, 2.4 and, aligned right, in 81.5, 18.1, 8, 2.4; and the phrase at the foot in white, bold, about 9.8% tall with lineHeight 0.95, in 3.5, 79.5, 30, 17. Keep every doodle and word off the person; when the photo puts one over them, move it into open ground or sky nearby. On a spread, start with set-slot-binding for the facing photo and a compose-nodes that fills the left face edge to edge with it (a placement at x 0, y 0, width 50, height 100 of the spread), then set the arrangement on the right face.
5. Show the person every change in the proposal with its page and its value before and after, offer the returned editorUrl, and wait for their approval of that proposal.
6. `apply_photobook_edits`: Apply only the approved proposalId, then read the book again with get_photobook and give the person editorUrl. Tell them each pen line and doodle is an ordinary shape they can select, move, recolor or delete in the editor, and do not suggest that they draw new lines on a phone.

## Frames

Boxes are in percent of the arrangement area, from its top-left corner. Send each clip geometry as the placement's clip { geometry }, in the photo's own 0 to 100 box; a tool named instead means the placement sends the clip that tool returned, unchanged; none means the placement sends no clip and the photo keeps its rectangle.

| Frame | Shape | x | y | Width | Height | Clip geometry |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | upright rectangle grown to cover the face | 0 | 0 | 100 | 100 | none |
| 2 | square | 7.3 | 12 | 37.2 | 27.9 | none |

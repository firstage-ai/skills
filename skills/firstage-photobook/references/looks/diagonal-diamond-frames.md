# Diagonal and diamond frames

Five photos cut into diamonds and slanted shapes interlock on white paper, with a two-line serif title and two quiet lines beneath them.

It holds:

- a photobook page
- a photobook spread, beside one photo that fills the facing page

Names:

- ko: 사선과 마름모 사진 틀
- en: Diagonal and diamond frames
- ja: 斜めとひし形の写真枠

What it expresses:

- ko: 흰 종이 위에 마름모와 비스듬한 모양으로 자른 사진 다섯 장이 맞물리고 그 아래로 세리프 제목 두 줄과 작은 글 두 줄이 이어져요.
- en: Five photos cut into diamonds and slanted shapes interlock on white paper, with a two-line serif title and two quiet lines beneath them.
- ja: 白い紙に、ひし形と斜めの形に切った写真五枚がかみ合い、その下にセリフ体の題が二行と小さな文が二行入ります。

Example requests:

- ko: 이 포토북의 마지막 페이지를 사선과 마름모 사진 틀로 꾸며 줘. 사진은 다섯 장 골라 줘.
- en: Redo the last page of this photobook with diagonal and diamond frames, and pick five of my photos for it.
- ja: このフォトブックの最後のページを斜めとひし形の写真枠にして。写真は五枚選んで。

## Build it

1. `get_photobook`: Read the saved book and agree with the person on one page that holds at least five photo frames, and on five photos for it from its bound photos or unplacedPhotoIds.
2. `list_theme_elements`: Read that page's safe area. The arrangement area is nearly square, 1200 wide to 1205 tall. Scale it, keeping its proportions, so its top sits on the page's top edge (y 0, through the bleed), the foot of the two short lines' box (98.17% of its height) sits on the safe area's bottom and its right side on the page's right edge: the photos then run off the top and the outer edge while the title stays on the safe area. On a spread the right edge is the right face's; on a left-hand page, whose right edge is the binding, fit the whole arrangement inside the safe area instead. Each type size below is in percent of the scaled arrangement's width; on both square books, 21 cm and 19.8 cm, the two short lines print large enough that their lowercase reads as clearly as body text, so keep the size and shorten the words: each title line at most 15 characters and each short line at most 40, a Hangul, kana or kanji character counting as two.
3. `propose_photobook_edits`: Send one proposal in this order: set-background with white paper (#FFFFFF); set-slot-binding for each chosen photo not yet on the page; one compose-nodes that places the five photo nodes into the frames below, each with photoFit cover and clip { geometry: { kind: 'path', d } }; remove-node for every photo frame left empty; then a second compose-nodes with two text drawings at the lower left, a two-line title in GFS Didot (#4A4A4A, in capitals for Latin letters), about 3.58% of the arrangement width tall with lineHeight 1.03, in the box x 3.28, y 85.9, width 40, height 8, and two short lines in EB Garamond (#666666), about 2.12% of the arrangement width tall with lineHeight 1.15, in the box x 3.48, y 93.27, width 45, height 4.9. Write the words with the person and never invent places or events. On a spread, set the arrangement on the right face, fill the left face edge to edge with one photo (a compose-nodes placement at x 0, y 0, width 50, height 100 of the spread) and set both faces to white paper.
4. Show the person every change in the proposal with its page and its value before and after, offer the returned editorUrl, and wait for their approval of that proposal.
5. `apply_photobook_edits`: Apply only the approved proposalId, then read the book again with get_photobook and give the person editorUrl.

## Frames

Boxes are in percent of the arrangement area, from its top-left corner. Send each clip geometry as the placement's clip { geometry }, in the photo's own 0 to 100 box; a tool named instead means the placement sends the clip that tool returned, unchanged; none means the placement sends no clip and the photo keeps its rectangle.

| Frame | Shape | x | y | Width | Height | Clip geometry |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | pentagon pointing down | 19.26 | 0 | 46.31 | 37.35 | `{"kind":"path","d":"M0 38.25L30.97 0L69.03 0L100 38.25L50 100Z"}` |
| 2 | pentagon pointing left | 44.06 | 0.41 | 55.94 | 77.14 | `{"kind":"path","d":"M0 50L69.23 0L100 22.22L100 77.78L69.23 100Z"}` |
| 3 | diamond | 0.31 | 13.06 | 28.89 | 28.78 | `{"kind":"path","d":"M0 50L50 0L100 50L50 100Z"}` |
| 4 | diamond | 0.72 | 29.39 | 60.04 | 59.8 | `{"kind":"path","d":"M0 50L50 0L100 50L50 100Z"}` |
| 5 | diamond | 44.47 | 61.02 | 36.78 | 36.63 | `{"kind":"path","d":"M0 50L50 0L100 50L50 100Z"}` |

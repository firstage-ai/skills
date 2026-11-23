# Photo-filled letters

One big word filled with a photo that carries on whole below the letters, with a small spaced-out word above it and a few quiet lines over the photo.

It holds:

- a photobook page
- a photobook spread, beside one photo that fills the facing page

Names:

- ko: 사진이 채워진 글자
- en: Photo-filled letters
- ja: 写真で満たした文字

What it expresses:

- ko: 큰 단어 하나가 사진으로 채워지고 글자 아래로 그 사진이 통째로 이어지며, 위에는 자간을 넓힌 작은 단어가, 사진 위에는 조용한 글 몇 줄이 놓여요.
- en: One big word filled with a photo that carries on whole below the letters, with a small spaced-out word above it and a few quiet lines over the photo.
- ja: 大きな一語が写真で満たされ、文字の下にもその写真がそのまま続き、上には字間を広げた小さな語が、写真の上には静かな文が数行入ります。

Example requests:

- ko: 이 페이지 사진을 '바다'라는 글자 모양으로 잘라서 글자 아래로 사진이 이어지게 해 줘. 위에는 작은 글씨로 '여름 끝에'도 넣어 줘.
- en: Cut this page's photo into the word "WAVES" and let the photo carry on below the letters, with a small spaced-out CHASING above.
- ja: このページの写真を「WAVES」の文字の形に切って、文字の下にも写真が続くようにして。上に小さくCHASINGも入れて。

## Build it

1. `get_photobook`: Read the saved book and agree with the person on one page that holds a photo frame, on the photo for the letters from its bound photos or unplacedPhotoIds (sea, sky, sand or leaves read best through letters), and on their words: the word to cut, a small word for above it, one line for just under the letters, a short note and a date. The note is one line of at most 46 characters, a Hangul, kana or kanji character counting as two, and the date at most 10 figures, spaces and dots, such as 08 17 25. The word is one line of at most 24 characters in Latin letters, Hangul, kana or kanji, the scripts the letter faces draw. Write the words with the person and never invent places, dates or events.
2. `list_theme_elements`: Read that page's safe area. The arrangement area is upright, 1200 wide to 1608 tall; keeping its proportions, scale it to the face's whole width through the bleed (x 0 to 100 of a page, 50 to 100 of a spread) and set its top so the small word's box (y 30.9) starts on the safe area's top edge. The photo then reaches both side edges and runs off the face's foot, as the reference runs off its page, and the word's first and last letters may lose a sliver at the trim. Every text stays inside the safe area: the small word and the line under the letters take the safe area's x and width, and when the date's box would end below the safe area, the note and the date rise together until the date ends on its bottom edge.
3. `get_letter_clip`: When this connection lists get_letter_clip, cut the word: call it with text the word, continuesBelow true and aspect 1.147, the frame below's width over its height on the 1200 by 1608 arrangement, in face gasoek-one for Latin letters and Hangul or dela-gothic-one for kana and kanji. On missing-glyphs call again with a face in facesDrawingAll; on too-long or too-complex ask the person for a shorter word; on busy wait retryAfterSeconds and call once more. Keep clip and lettersBottomPct for the proposal. When the connection does not list get_letter_clip, or the call still fails, skip this step: the photo goes in uncut and the person cuts it in the editor after applying, as the last step says.
4. `propose_photobook_edits`: Send one proposal in this order: set-background with cool off-white paper (#EAEBE6); set-slot-binding for the chosen photo if it is not yet on the page; one compose-nodes that places the photo node into the frame below with photoFit cover and clip set to the clip get_letter_clip returned, unchanged, or with no clip when the word was not cut; remove-node for every photo frame left empty; a second compose-nodes with the small word as one text drawing in EB Garamond (#1D1D1B), in capitals with a space between letters for Latin letters, about 2.8% of the arrangement width tall, in the box y 30.9, height 2.6 across the safe area's width, then set-node-props with align justify-all on it so it spans the box; a third compose-nodes with three text drawings in EB Garamond and a complete paintOrder that keeps the photo at the back and every text on top: the line in capitals centred under the letters, about 2.6% of the width tall, in the box across the safe area's width, height 2.6, with y = 34.93 + 65.07 × lettersBottomPct ÷ 100 + 1.6, just under the letters' lowest ink, and left out when that y passes 85; when the word was not cut, set that y to about 36.8 + 71.6 ÷ n for a word of n capitals or Hangul syllables, leave the line out for a single character, which fills the whole photo, and tell the person they can drag it once the letters are cut; the note in italics centred in the box x 20, y 88, width 60, height 2.2; and the date in the box x 44.48, y 97.9, width 10.89, height 1.6, the note about 2.37% of the width tall with lineHeight 1.1 and the date, in figures, about 2.02% of the width tall with lineHeight 1, raised together as the safe area asks; then set-node-props with align justify-all on the date. Set each text over the photo in white (#FFFFFF) where the photo behind it is dark and in #1D1D1B where it is light, so every line reads. On a spread, set the arrangement on the right face, fill the left face edge to edge with one photo (a compose-nodes placement at x 0, y 0, width 50, height 100 of the spread) and set both faces to the same paper.
5. Show the person every change in the proposal with its page and its value before and after, offer the returned editorUrl, and wait for their approval of that proposal.
6. `apply_photobook_edits`: Apply only the approved proposalId, then read the book again with get_photobook and give the person editorUrl.
7. Only when the photo went in uncut, because this connection does not list get_letter_clip or its call failed, the person cuts it to their word in the Firstage editor. Tell them in their language to open editorUrl, select the photo, open Properties, then Shape, then Letters (in Korean 속성, 도형, 글자; in Japanese プロパティ, 形, 文字), type the word in Letters to cut, tick Keep the photo going below the letters, which starts unticked, and press Clip to these letters. The preview shows the cut before it applies; when it says the letters are too many or too detailed, a shorter word fits. A Japanese word is set in Dela Gothic One by choosing it under Font in the same panel.

## Frames

Boxes are in percent of the arrangement area, from its top-left corner. Send each clip geometry as the placement's clip { geometry }, in the photo's own 0 to 100 box; a tool named instead means the placement sends the clip that tool returned, unchanged; none means the placement sends no clip and the photo keeps its rectangle.

| Frame | Shape | x | y | Width | Height | Clip geometry |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | the word's letters with the photo whole below them | 0 | 34.93 | 100 | 65.07 | the clip `get_letter_clip` returns |

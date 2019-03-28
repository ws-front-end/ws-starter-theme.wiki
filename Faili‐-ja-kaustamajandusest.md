**Faili-/kaustamajandusest:**

Tööfailid (SASS, JS, pildid) asuvad kaustas _assets/src_,
Gulp'i poolt genereeritud failid (need, mis reaalselt veebilehele lähevad) kaustas _assets/dist_.

**SASSi failid** asuvad kaustas: _assets/src/sass_. 

**Javascript'i failid** asuvad kaustas: _assets/src/js_.

**Pildifailid:** _assets/src/img_. Gulp pakib väiksemaks ja salvestab _dist_ kausta.

**SVG:** _assets/src/img/svg_. Gulp pakib väiksemaks ja salvestab _dist_ kausta.

**Fontidega** Fondid tuleb sisse kutsuda fonts.scss failist (_src/sass/base/_fonts.scss).

**Klasside nimed** Klassidele anname nimesi inglise keeles ja kasutades ([BEM](https://en.bem.info/methodology/)) loogikat. 
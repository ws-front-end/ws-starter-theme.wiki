**Faili-/kaustamajandusest:**

Tööfailid (SASS, JS, pildid) asuvad kaustas _assets/src_,
Gulp'i poolt genereeritud failid (need, mis reaalselt veebilehele lähevad) kaustas _assets/dist_.

**SASSi failid** asuvad seal: _assets/src/sass_. Allolev struktuur on üpris subjektiivne – ilmselt on mõistlik jätta vabadus vabalt muuta/tõlgendada. Peaasi, et oleks mingigi loogika, millest teistel (ja ka endal) oleks võimalik aru saada.

- _base_ – üldised CSS-reeglid, mis peaksid laienema kõigile vastavatele elementidele (näiteks _ul_, _table_, _h2_ jms);
- _components_ – konkreetsed, eraldiseisvad, taaskasutatavad tükid (või moodulid või komponendid). Nii klasside kui ka failide nimetamisel on soovitatav järgida **BEM-metoodikat** ([rohkem infot](https://en.bem.info/methodology/)), aga sundida ei saa;
- _layout_ – raamistik, milles eelmises punktis mainitud komponendid istuvad. Näiteks: kontaktlehe üldine paigutus on _layout_, aga kontaktivorm on juba komponent;

(Kõige lihtsamas variandis võib eelmised kaks kausta asendada nt ühe _custom_ kaustaga ja seal toimetada nii, nagu tarvis.)
- _vendor_ – _third party_ (nt mingi _plugin_'iga kaasa tulnud) stiililehed.

Üksikud failid:

- _animations.scss_ – animatsioonid;
- _mixins.scss_ – imporditavad CSSi blokid (kasutamiseks: _@include mixin-name_);
- _normalize.scss_ – CSSi _reset_, põhineb sellel: [link](https://necolas.github.io/normalize.css/);
- _utilities.scss_ – üldkasutatavad klassid/reeglid, mis tegelevad ainult väga konkreetsete stiiliküsimustega (nt _grid_ ja igasugused _"align-middle"_-laadsed asjad);
- _variables.scss_ – projektis läbivalt kasutatud muutujad (näiteks _breakpoint_'id, värvid, fondid);
- _main.scss_ – koondab/impordib kõik teised SASSi failid kokku. Töö käigus (failide lisandudes) tuleb seda jooksvalt täiendada. Gulp genereerib selle põhjal _dist_ kausta main.css ja main.min.css failid.

**Javascript'i failid** asuvad seal: _assets/src/js_. Alamkaustad:

- _custom_ (me endi kirjutatud skriptid)
- _vendor_ (_third party_ skriptid).

**Pildifailid:** _assets/src/img_. Gulp pakib väiksemaks ja salvestab _dist_ kausta. Hetkel on see protsess mõnevõrra tüütu – uute piltide salvestamisel _src_ kausta tuleb Gulp peatada ja uuesti käivitada.

**Fontidega** Gulp hetkel midagi ei tee, nii et need võib panna otse _dist_ kausta (_assets/dist/fonts_).
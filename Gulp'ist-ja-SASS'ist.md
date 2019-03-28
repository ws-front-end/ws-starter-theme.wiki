**WS Starter Theme kasutab Gulp'i** ([link](https://gulpjs.com/)) – _a toolkit for automating painful or time-consuming tasks_.

Gulp kompileerib SASSi üheks CSS-failiks, pakib (_minify_'b) CSSi ja JSi kokku, paneb sinu eest CSSi reeglitele brauserite _prefix_'id ette (kus vaja), _refresh_'ib muudatuste korral automaatselt veebilehte, liidab erinevatest SASSi failidest _media query_'id üheks, pakib pilte väiksemaks jne.

Gulp'i seaded asuvad failis _gulpfile.js_ – hetkel põhineb see WP Gulp'il ([link](https://github.com/ahmadawais/WPGulp/), kust leiab ka juhised, kuidas Gulp enda arvutisse installida).

**SASS** – sisuliselt CSS (ka täiesti tavaliselt kirjutatud CSS toimib SASS'i failis), aga rohkemate võimalustega – näiteks lubab muutujaid kasutada ([lisainfot](http://sass-lang.com/guide/)).

**SASS struktuur**
* `/abstracts` - Kõik muutujad mida saab kutsuda korduvalt välja ning lihtsasti vajadusel muuta
* `/base` - Stiil mida kasutatakse kõikidel lehtedel, fondid, kõikidel lehtedel kasutatavad tekstid ja reset (reseti võimalusel mitte muuta)
* `/components` - Korduvad väiksed elemendid nt buttonid
* `/layout` - Kõik sectionid mida lehele kuvatakse
* `/pages` - Kui lehed erinevad teistest muudatused teha siia
* `/vendors` - Kõik lehe lisad (nt. fancybox)
* `main.scss` - Kutsuda selles failis sisse kui luuakse uus fail, saab muuta ka failide tähtsuse järjekorda
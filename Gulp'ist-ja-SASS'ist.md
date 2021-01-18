**WS Starter Theme kasutab Gulp'i** ([link](https://gulpjs.com/)) – _a toolkit for automating painful or time-consuming tasks_.

Gulp kompileerib SASSi üheks CSS-failiks, pakib (_minify_'b) CSSi ja JSi kokku, paneb sinu eest CSSi reeglitele brauserite _prefix_'id ette (kus vaja), _refresh_'ib muudatuste korral automaatselt veebilehte, liidab erinevatest SASSi failidest _media query_'id üheks, pakib pilte väiksemaks jne.

Gulp'i seaded asuvad failis _gulpfile.babel.js_ – hetkel põhineb see WP Gulp'il ([link](https://github.com/ahmadawais/WPGulp/), kust leiab ka juhised, kuidas Gulp enda arvutisse installida).

**SASS** – sisuliselt CSS (ka täiesti tavaliselt kirjutatud CSS toimib SASS'i failis), aga rohkemate võimalustega – näiteks lubab muutujaid kasutada ([lisainfot](http://sass-lang.com/guide/))

**NPM'i** ja **Node.js** installimiseks leiad juhendi ([siit](https://www.npmjs.com/get-npm)).

Kui **NPM** installitud ava **Powershell** teema kaustas(samas kaustas asub _package.json_ ja _gulpfile.babel.js_).

Seejärel käivita käsk `npm i` - see installib kõik vajalikud Javascript _library'd_ ning _buildimise_ tööriistad

Kui see lõpetab, siis saad arenduse ajaks käima panna Gulpi kasutades käsku `npm start`.

Ja kui on tarvis teha uus _Build_, siis selle saad teha kasutades käsku `npm run build`.
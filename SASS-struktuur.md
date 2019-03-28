**SASS struktuur**

Allolev struktuur on loodud selliselt, et kõik teaksid kus midagi asub ja kõikidel projektidel oleks see samasugune. 

* `/abstracts` - Kõik muutujad mida saab kutsuda korduvalt välja ning lihtsasti vajadusel muuta (nt breakpoint'id, värvid, animatsioonid)
* `/base` - Stiil mida kasutatakse kõikidel lehtedel, fondid, kõikidel lehtedel kasutatavad tekstid ja reset (reseti võimalusel mitte muuta)
* `/components` - Konkreetsed, eraldiseisvad, taaskasutatavad tükid (nt buttonid)
* `/layout` - Raamistik, milles eelmises punktis mainitud komponendid istuvad. (nt kontakti vorm)
* `/pages` - Kui lehed erinevad teistest muudatused teha siia (nt sisulehe taustavärv erinev avalehe taustavärvist)
* `/vendors` - Kõik lehe lisad (nt. fancybox)
* `main.scss` - koondab/impordib kõik teised SASSi failid kokku. Töö käigus (failide lisandudes) tuleb seda jooksvalt täiendada. Gulp genereerib selle põhjal _dist_ kausta main.css ja main.min.css failid.
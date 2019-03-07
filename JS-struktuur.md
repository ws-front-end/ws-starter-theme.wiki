Sisend failiks on _app.js_. 

### Failide lisamine ja importimine.
Uue faili lisamisel components kausta tuleb ka sellele lisada import _app.js_ faili, muidu faili ei kompileerita. Faili importimiseks kasutada järgnevat süntaksit: `import './components/example'`

Arvestada tuleb, et faile importitakse skoobis ühe korra. Ning kui soovid kasutada ühte funktsiooni mitmes failis, siis tuleks see panna _helpers.js_ faili, ning seejärel importida sisse soovitud failides. Näiteks _helpers.js_ failis on defineeritud ja eksporditud funktsioon `postData`, mida imporditakse sisse _example.js_ failis järgnevalt: `import { postData } from './helpers'`.

### Klassid
Kõikides JS failides kasutatakse ES6 [klassi](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) süntaksit. 

Igal klassil mis kasutab eventListenere on need kõik pandud ühte funktsiooni kokku, ning seda kutsutakse välja klassi konstruktorist. 
```
class Main {
  constructor() {
    this.eventListeners()
  }

  eventListeners() {
    // https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener
    if (document.getElementById('#example') !== null) {
      document.getElementById('#example').addEventListener('click', this.clickEvent)
    }

    document.querySelectorAll('.multipleExample').forEach(e => {
      e.addEventListener('click', this.clickEvent)
    })
  }

  clickEvent(e) {
    const $this = e.currentTarget
    console.log($this)
  }
}
```
Arvestada tuleb sellega, et kasutades Vanilla JS süntaksit, ei viita this mitte sellele elemendile vaid, hoopiski klassile. 

### AJAX päringud
Kuna soov on liikuda üle rohkem [JS Promise-ite](https://codeburst.io/a-simple-guide-to-es6-promises-d71bacd2e13a) kasutamisele, siis on soovituslik ka kasutad AJAX päringute jaoks brauseritesse sisseehitatud [Fetch API-t](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch). Selleks on loodud juba eelnevalt näitena toodud 
_postData_ funktsioon. 

Funktsiooni struktuur on järgnev: postData(URL: String, DATA: Object = {action: 'some_action'}): Promise[JSON]
Allolevas näites on välja toodud, kuidas teha  postData funktsiooniga päringuid admin keskonda. Hetkel veel süsteem formData-t ei toeta, kuid ümber selle saab loopides formData objekti, ning sellest luues korrektne objekt.

Kui päring toimib korrektselt, ning erroreid ei ole, siis jätkub koodi execution .then funktsiooni sees. res.success jaoks vaata PHP dokumentatsiooni lehele. 
```
fetchExample() {
  const inputData = {
    action: 'example_action',
    variable: 5,
    array: [1, 2.22, 'example'],
    object: {
      int: 1,
      string: 'example',
      float: 2.22,
    },
  }
  postData(php_object.ajax_url, inputData)
    // JSON-string from `response.json()` call
    .then(res => {
      if (res.success) {
        // Do something with the data
        console.log(res.data)
      } else {
        // PHP Side found an error with the input data
        console.log(res)
      }
    })
    .catch(error => console.error(error))
}
```

### jQuery
Soovituslik on kasutada Vanilla JS süntaksit, aga kui on tõesti vajadust kasutada Jqueryt, siis selle importimiseks kasutada järgnevat süntaksit: 
```
/* eslint import/no-unresolved: [2, {ignore: ["jquery"]}] */
import $ from 'jquery'
```
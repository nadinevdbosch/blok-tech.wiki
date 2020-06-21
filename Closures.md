Closure houdt in dat innerfunctions wel toegang hebben tot de variabele in de outerfuncties. Dus binnen een functie kan je een variabele aanroepen die buiten de functie staat. 
Zie het onderstaande voorbeeld. 
* Wanneer je in function1 de variabele test3 probeert op te vragen, krijg je een error. Dit komt omdat de variabele in de innerfunction wordt gedeclareerd en een outerfunction heeft geen toegang tot de variabelen in hun innerfunctions. 
* In function2 wordt de variabele test2 opgevraagd. Dit geeft de waarde van deze variabele terug, namelijk "test2". Dit gaat wel goed omdat de variabele is gedeclareerd in een outerfunction van function2. 
* In function3 wordt een variabele aangeroepen die in de global scope is gedeclareerd, waar je altijd toegang tot hebt.

```
// global scope
var test1 = "test1"

function function1() {
  //local scope
  var test2 = "test2"
  console.log(test3) // reference error. Deze functie heeft geen toegang tot de variabelen van de innerfunctions

    function function2() {
      //local scope
      var test = "test3"
      console.log(test2) //"test2" Deze functie heeft wel toegang tot de variabelen van de outerfunction

      function function3() {
        //local scope
        var test = "test4"
        console.log(test1) //"test1" de variabele test1 staat in de global scope. Hier heb je altijd toegang tot.
      }
    }
}
```

## Bronnen
* Closure in JavaScript. (2020, 19 juni). Geraadpleegd op 20 juni 2020, van https://www.geeksforgeeks.org/closure-in-javascript/

* Closures. (2020, 31 mei). Geraadpleegd op 18 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

* Closures - Part 5 of Functional Programming in JavaScript. (2015, 3 augustus). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=CQqwU2Ixu-U

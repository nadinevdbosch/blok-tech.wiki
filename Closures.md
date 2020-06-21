Closure houdt in dat innerfunctions wel toegang hebben tot de variabele in de outerfuncties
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

## 'This' keyword
Context is eigenlijk de waarde van het ‘this’ keyword. Het ‘this’ keyword verwijst naar het object dat een soort van de ‘eigenaar’ is van de code die wordt uitgevoerd of de functie waar naar wordt gekeken.

## Window object
Het window in de webbrowser is een globaal object. Wanneer je dus in de global context (dus buiten alle functies) console.log(this) uit zou voeren, krijg je het window object terug (zie onderstaande afbeelding).
Het this keyword kan dus verschillende waarden hebben. Het ligt er maar net aan waar het wordt gebruikt.

![global object](https://github.com/nadinevdbosch/blok-tech/blob/master/images/global-object.png)

## 'This' binnen een object
Wanneer je this gebruikt binnen een object, dan zal this verwijzen naar het gehele object. (zie onderstaande code)
```
const example = {
    functionOne() {
        return this 
    }
    functionTwo() {
        return 'hello'
    }
}
example.functionOne() 

// Geeft het hele object 'example' terug
```

## Classes
In javascript kunnen we ook gebruik maken van classes. Een class is een blok code die een object definieert met specifieke eigenschappen en/of functies voor dat object. In de onderstaande code zie je een voorbeeld van een class.

```
class car {
    constructor(brand, model, color) {
        this.brand = make;
        this.model = model;
        this.color = color;
    }

    getName() {
        return "onze " this.brand + " " + this.model + " is " this.color ;
    }
}

let car = new car("Nissan", "Qashqai", "White");
```

Hier verwijst het woordje this naar het specifieke exemplaar van de class 'car'


